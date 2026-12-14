# Design

## Context

- Backend theo cấu trúc D2 của `add-auth`: `AppState` giữ `config`, `clock`, `db`, `mailer`, `background_tasks` (`TaskTracker`); argon2 chạy trong `spawn_blocking` ở `features/auth/security/password_hash.rs` (`hash_password`, `verify_password`, kể cả hash giả cho email không tồn tại theo D7 của `add-auth`).
- Luồng request là `Browser → Nginx → Next.js (server) → backend`, nên backend chỉ thấy IP của server Next.js.
- `forgot_password` và `resend_verification` hiện tra user, phát token, ghi DB và render email trong lúc request đang chờ; chỉ việc gửi email là chạy nền (D8 của `add-auth`).

## Goals / Non-Goals

**Goals:**
- Argon2 không bao giờ dùng quá một số core cố định, dù nhận bao nhiêu request.
- Thời gian phản hồi của quên mật khẩu và gửi lại xác thực chỉ gồm việc đọc body và kiểm tra định dạng email.

**Non-Goals:**
- Rate limit theo IP hay theo người dùng (xem Risks).
- Hàng đợi bền (queue/worker); task nền vẫn chỉ sống trong process như D8 của `add-auth`.

## Decisions

### D1. `CpuLimiter`: semaphore bọc `spawn_blocking`
`infra/cpu_limiter.rs` có `CpuLimiter { semaphore: Arc<Semaphore>, max_wait: Duration }` (`Clone`), đặt trong `AppState` là `cpu_limiter`. Hàm `run(f)` chờ một permit bằng `tokio::time::timeout(max_wait, semaphore.clone().acquire_owned())`; quá hạn thì trả `CpuBusy`. Có permit thì chuyển permit vào closure của `spawn_blocking` cùng `f`, nên permit chỉ được trả khi argon2 chạy xong, kể cả khi request đã bị hủy (client ngắt kết nối hoặc timeout 30 giây). Nhờ đó số permit luôn đúng bằng số phép băm đang thật sự chạy.
- `hash_password` và `verify_password` nhận `&CpuLimiter` và gọi `run` thay cho `spawn_blocking`, nên mọi nơi băm mật khẩu (đăng ký, đăng nhập, hash giả, đặt lại, đổi mật khẩu sau này) đều bị giới hạn mà không phải nhớ. Hash giả cũng đi qua limiter để email không tồn tại có cùng thời gian chờ.
- Số permit là `min(std::thread::available_parallelism(), MAX_CPU_SLOTS)` lúc `app::run` khởi động, với `MAX_CPU_SLOTS = 5` trong `app/constants.rs` (trên Linux `available_parallelism` tính cả giới hạn CPU của container). Không vượt số core để máy nhỏ luôn còn CPU cho request khác; trần 5 giữ argon2 ở mức vừa phải trên máy lớn. Test dùng 5 permit, đủ cho test gửi nhiều request băm cùng lúc nhất (5 lần đăng ký đồng thời). `max_wait` là `CPU_WAIT_TIMEOUT = 5 giây` trong `app/constants.rs`, nhỏ hơn nhiều so với timeout 30 giây của request.
- `CpuLimiter::new(Arc<Semaphore>, Duration)` nhận semaphore từ bên ngoài: test tạo semaphore, đưa vào `TestApp`, rồi tự giữ hết permit (`acquire_many_owned`) để dựng trạng thái "mọi lượt băm đang bận" mà không cần chạy argon2 thật. Test đặt `max_wait` vài chục mili giây.
- Đặt ở `infra/` như `clock`: không phải logic nghiệp vụ, phụ thuộc tokio, và dùng lại được cho xử lý ảnh sau này (ngoài phạm vi change này).
- Thay vì: middleware `ConcurrencyLimitLayer` của tower cho cả router `/auth` → giới hạn cả request không băm và đếm request chứ không đếm phép băm; thread pool riêng (rayon) → thêm dependency mà semaphore đã đủ; giới hạn `max_blocking_threads` của tokio → ảnh hưởng mọi việc blocking khác và không cho biết khi nào nên trả `503`.

### D2. Lỗi `server_busy`
`CpuBusy` đổi thành `AuthError::ServerBusy`, rồi `AppError::ServerBusy` trả `503` với `{ "code": "server_busy" }` (dạng D14 của `add-auth`). Mã cố định ở `AppError` như `request_timeout`, vì quá tải không thuộc riêng tính năng nào.
- Đăng nhập: lượt thử đã giữ chỗ trong `login_throttles` (D7 của `add-auth`) được trả lại bằng `release_login_attempt` trước khi trả `503`, để quá tải không khóa nhầm người dùng (USER-AUTH-S50).
- Đăng ký và đặt lại mật khẩu băm trước khi mở transaction, nên `503` xảy ra trước mọi lệnh ghi (USER-AUTH-S51, S52). Đặt lại mật khẩu kiểm tra link trước khi băm (D4).

### D3. Quên mật khẩu và gửi lại xác thực chạy nền sau khi phản hồi
Handler kiểm tra định dạng email, lấy `now` từ `clock`, rồi giao toàn bộ phần còn lại (HMAC, khóa hàng user, cooldown, phát token, render, commit, gửi email) cho một task tạo qua `state.background_tasks.spawn` và trả `202` ngay.
- `now` được lấy trong request và truyền vào task, để cooldown 60 giây tính theo lúc khách gửi yêu cầu và test với `FakeClock` vẫn xác định được.
- Lỗi trong task (DB, template) chỉ ghi log `error`, giống lỗi gửi email ở D8 của `add-auth`; người dùng bấm gửi lại.
- Nhiều task cho cùng một email vẫn tuần tự nhờ `FOR UPDATE` trên hàng user, nên cooldown và việc thu hồi link cũ giữ nguyên (USER-AUTH-R5, R10).
- Test USER-AUTH-S55, S56 dựng pool có số connection nhỏ (`#[sqlx::test]` nhận `PgPoolOptions`), giữ hết connection, gọi API và đòi phản hồi `202` trong vòng 1 giây; sau đó trả connection, chờ task nền và kiểm tra email đã gửi. Test này chứng minh phản hồi không chờ database, một cách xác định thay vì đo thời gian.
- Thay vì: thêm việc giả cho nhánh không có tài khoản để thời gian bằng nhau → phải cân chỉnh theo từng truy vấn và lệch lại mỗi khi code đổi; độ trễ cố định cho mọi phản hồi → chậm cho mọi người mà vẫn lộ khi xử lý thật lâu hơn độ trễ.

### D4. Đặt lại mật khẩu kiểm tra link trước khi băm
`reset_password` lấy `now`, rồi tra link bằng một truy vấn chỉ đọc (cùng điều kiện với `redeem_email_token`: đúng `purpose`, chưa dùng, chưa bị thay, chưa quá 15 phút) và trả `token_invalid`/`token_expired` ngay nếu không đạt. Đạt thì mới băm qua `CpuLimiter`, rồi mở transaction và gọi `redeem_email_token` như cũ; bước này khóa hàng `FOR UPDATE` và kiểm tra lại, nên hai request cùng một link vẫn chỉ một request thành công (USER-AUTH-S58).
- Thay vì: redeem trong transaction rồi mới băm → giữ khóa hàng và connection trong lúc chạy argon2 (lý do D2 băm trước transaction); chỉ dựa vào rate limit ở Nginx → không có trong change này (Risks).

### D5. `LoginAttempt`: lượt thử được trả lại trừ khi sai mật khẩu
`reserve_login_attempt` được bọc trong `LoginAttempt { db, background_tasks, email_hmac, ticket, now, settled }` ở `features/auth/service/login.rs`. Hai lối kết thúc tường minh: `count()` khi mật khẩu sai, email không có tài khoản hoặc mật khẩu đã đổi lúc verify (USER-AUTH-S35); `settle()` khi phiên được tạo (bộ đếm đã về 0 cùng transaction). Mọi lối khác (`?` gặp lỗi DB/hash/`JoinError`, `ServerBusy`, chưa xác thực email, future bị hủy do client ngắt kết nối hoặc timeout 30 giây) làm `LoginAttempt` bị drop khi chưa kết thúc, và `Drop` giao `release_login_attempt` cho `background_tasks.spawn` (USER-AUTH-S59, S60).
- `Drop` không `await` được nên việc trả lại chạy nền; graceful shutdown chờ nó như mọi task nền (D2 của `add-auth`). Test đọc bộ đếm sau `finish_background_tasks`.
- Process chết giữa lúc verify thì lượt vẫn tính là lần sai, như đánh đổi đã ghi ở D7 của `add-auth`.
- Thay vì: thêm `release` vào từng nhánh lỗi → dễ sót nhánh mới và không bắt được future bị hủy.

### D6. Trả lại lượt chỉ gỡ khóa do chính nó đặt
`release_login_attempt` nhận `ticket`: giảm `failed_count` như cũ, nhưng chỉ đặt `locked_until = NULL` khi `ticket >= LOGIN_MAX_FAILURES`, tức chính lượt này đã đặt khóa. Lượt thấp hơn được trả lại không đụng tới khóa mà lượt thứ 5 đã đặt và đã báo cho người dùng (USER-AUTH-S61).
- Đánh đổi: trong trường hợp S61 email bị khóa dù chỉ có 4 lần sai thật; điều này khớp với thông báo khóa người dùng đã nhận.

### D7. Module `email_log` dùng chung cho mọi tính năng gửi email
Bảng `email_log` ghi mọi email được giao cho mailer, thuộc một module mới `features/email_log` để mọi tính năng gửi email (auth hôm nay, lời mời trip của `add-trip-members` sau này) dùng chung. Theo luật ranh giới module, chỉ `email_log` truy vấn bảng này; tính năng khác gọi hàm re-export qua façade của nó. Module không phụ thuộc tính năng nào.

```
email_log  id (PK, uuid), recipient_hmac, kind, created_at
           index (recipient_hmac, kind, created_at DESC)
```

- **Khóa theo người nhận, không theo tài khoản.** `recipient_hmac` là HMAC-SHA256 có khóa của email đã chuẩn hóa (cùng `DATA_HMAC_KEY` và cách tính như `users.email_hmac`), không có khóa ngoại tới `users`. Nhờ vậy bảng dùng được cho email gửi tới người chưa có tài khoản (lời mời trip), không phụ thuộc bảng của auth, và không lưu email dạng rõ nên không có cột cần mã hóa.
- **`kind`** là enum `EmailKind` trong `features/email_log/model/`, lưu dạng text kèm `CHECK`. Change này chỉ thêm `AccountExists`; tính năng sau thêm biến thể của mình (ví dụ `TripInvitation`) cùng migration đổi `CHECK`.
- **API:** `record_email_unless_recent(conn, recipient_hmac, kind, now, cooldown) -> Result<bool, sqlx::Error>`. Hàm này tìm hàng gần nhất cùng `recipient_hmac` và `kind`; nếu không có hàng nào trong `cooldown` thì ghi một hàng và trả `true`, ngược lại không ghi gì và trả `false`. Hàm nhận `&mut PgConnection` để chạy trong transaction của nơi gọi, nên hàng log chỉ được lưu khi việc phát email đó được commit. Mỗi tính năng tự chọn `cooldown` cho loại email của mình.
- **Đồng thời:** nơi gọi chịu trách nhiệm cho các request cùng người nhận chạy lần lượt. Auth đã khóa hàng user (`lock_user_by_email_hmac`) trước khi gọi, nên hai lần đăng ký đồng thời chỉ ghi một hàng. Tính năng không có hàng để khóa thì dùng khóa của chính nó (quyết định trong design của tính năng đó).
- Hàng được ghi khi email được đưa vào task gửi nền, không phải khi SMTP nhận xong (D8 của `add-auth`). Bản ghi không bao giờ bị xóa, như mọi bản ghi kỹ thuật khác.
- Auth dùng trong nhánh email đã xác thực của `register`: `record_email_unless_recent(…, EmailKind::AccountExists, now, EMAIL_TOKEN_COOLDOWN)` trả `true` thì render và gửi email, `false` thì không gửi gì (USER-AUTH-S62, S63).
- Change này chỉ ghi loại `AccountExists`. Email xác thực và đặt lại mật khẩu vẫn tính cooldown theo `email_tokens.created_at`; chuyển chúng sang `email_log` là việc sau (Out of scope).
- Thay vì: cột `users.account_exists_email_sent_at` (cách của Devise, Supabase) → mỗi loại email thêm một cột trên `users` và không dùng được cho người chưa có tài khoản; đặt bảng trong module auth → tính năng khác phải gọi vào auth chỉ để ghi log email; đặt trong `infra/mailer` → `infra` không được chứa bảng nghiệp vụ, và mailer gửi ngoài transaction nên không ghi log cùng transaction với việc phát email được; ghi một hàng `email_tokens` giả → làm sai ý nghĩa bảng; cooldown trong bộ nhớ → sai khi chạy nhiều instance và mất khi restart.

### D8. Từ chối mật khẩu đăng nhập quá dài trước khi chuẩn hóa
Handler đăng nhập kiểm tra độ dài trước khi tạo `Credentials`: chuỗi gốc dài hơn `MAX_LOGIN_PASSWORD_BYTES = 2048` byte thì trả `invalid_credentials` mà không chạy NFC; còn lại thì chuẩn hóa NFC và trả `invalid_credentials` nếu dài hơn 128 ký tự. Cả hai xảy ra trước `reserve_login_attempt`, nên không băm và không đếm (USER-AUTH-S64). 2048 byte đủ cho 128 ký tự tiếng Việt ở dạng tách dấu (tối đa khoảng 5 byte mỗi ký tự) nên không từ chối nhầm mật khẩu đúng.
- Phản hồi nhanh hơn lần sai thường, nhưng chỉ phụ thuộc độ dài chuỗi gửi lên nên không tiết lộ tài khoản.

### D9. `EmailAddress` loại tên miền IP và phần tên trong dấu nháy
`EmailAddress::parse` thêm hai điều kiện trên `lettre::Address`: `domain()` không bắt đầu bằng `[` và `user()` không bắt đầu bằng `"` (USER-AUTH-S65, S66). Mọi endpoint nhận email đều đi qua `parse` nên không phải sửa từng nơi.

## Risks / Trade-offs

- [Kẻ tấn công lấp đầy mọi lượt băm, người dùng thật nhận `503` khi đăng nhập/đăng ký] → Phần còn lại của app vẫn chạy (đó là mục tiêu của change này). Chặn tận gốc cần rate limit theo IP, làm khi chuẩn bị lên production: dùng `limit_req` của Nginx hoặc rate limit của CDN, vì đó là nơi duy nhất thấy IP thật. Server Actions của Next.js POST vào URL của trang, nên giới hạn đặt theo trang (`/{locale}/login`, `/register`, `/forgot-password`, `/reset-password`). Nếu sau này cần giới hạn trong backend, Next.js phải chuyển tiếp IP người dùng qua `X-Forwarded-For` và backend chỉ tin header đó khi request đến từ Next.js.
- [Process bị kill sau khi đã trả `202` nhưng task nền chưa chạy xong] → Không có link nào được phát; người dùng bấm gửi lại. Khi tắt bình thường, graceful shutdown chờ task nền (D2 của `add-auth`).
- [Lỗi database trong task nền không còn hiện ra ở response] → Ghi log `error`; phản hồi vốn đã giống hệt nhau nên client không mất thông tin nào.
- [`available_parallelism` trả số core lớn hơn CPU thật được cấp ở một số nền tảng] → Giới hạn yếu hơn dự kiến nhưng vẫn có trần; thêm biến môi trường khi cần (ngoài phạm vi).
