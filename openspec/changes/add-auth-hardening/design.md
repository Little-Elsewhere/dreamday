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
- Đăng ký và đặt lại mật khẩu băm trước khi mở transaction, nên `503` xảy ra trước mọi lệnh ghi (USER-AUTH-S51, S52).

### D3. Quên mật khẩu và gửi lại xác thực chạy nền sau khi phản hồi
Handler kiểm tra định dạng email, lấy `now` từ `clock`, rồi giao toàn bộ phần còn lại (HMAC, khóa hàng user, cooldown, phát token, render, commit, gửi email) cho một task tạo qua `state.background_tasks.spawn` và trả `202` ngay.
- `now` được lấy trong request và truyền vào task, để cooldown 60 giây tính theo lúc khách gửi yêu cầu và test với `FakeClock` vẫn xác định được.
- Lỗi trong task (DB, template) chỉ ghi log `error`, giống lỗi gửi email ở D8 của `add-auth`; người dùng bấm gửi lại.
- Nhiều task cho cùng một email vẫn tuần tự nhờ `FOR UPDATE` trên hàng user, nên cooldown và việc thu hồi link cũ giữ nguyên (USER-AUTH-R5, R10).
- Test USER-AUTH-S55, S56 dựng pool có số connection nhỏ (`#[sqlx::test]` nhận `PgPoolOptions`), giữ hết connection, gọi API và đòi phản hồi `202` trong vòng 1 giây; sau đó trả connection, chờ task nền và kiểm tra email đã gửi. Test này chứng minh phản hồi không chờ database, một cách xác định thay vì đo thời gian.
- Thay vì: thêm việc giả cho nhánh không có tài khoản để thời gian bằng nhau → phải cân chỉnh theo từng truy vấn và lệch lại mỗi khi code đổi; độ trễ cố định cho mọi phản hồi → chậm cho mọi người mà vẫn lộ khi xử lý thật lâu hơn độ trễ.

## Risks / Trade-offs

- [Kẻ tấn công lấp đầy mọi lượt băm, người dùng thật nhận `503` khi đăng nhập/đăng ký] → Phần còn lại của app vẫn chạy (đó là mục tiêu của change này). Chặn tận gốc cần rate limit theo IP, làm khi chuẩn bị lên production: dùng `limit_req` của Nginx hoặc rate limit của CDN, vì đó là nơi duy nhất thấy IP thật. Server Actions của Next.js POST vào URL của trang, nên giới hạn đặt theo trang (`/{locale}/login`, `/register`, `/forgot-password`, `/reset-password`). Nếu sau này cần giới hạn trong backend, Next.js phải chuyển tiếp IP người dùng qua `X-Forwarded-For` và backend chỉ tin header đó khi request đến từ Next.js.
- [Process bị kill sau khi đã trả `202` nhưng task nền chưa chạy xong] → Không có link nào được phát; người dùng bấm gửi lại. Khi tắt bình thường, graceful shutdown chờ task nền (D2 của `add-auth`).
- [Lỗi database trong task nền không còn hiện ra ở response] → Ghi log `error`; phản hồi vốn đã giống hệt nhau nên client không mất thông tin nào.
- [`available_parallelism` trả số core lớn hơn CPU thật được cấp ở một số nền tảng] → Giới hạn yếu hơn dự kiến nhưng vẫn có trần; thêm biến môi trường khi cần (ngoài phạm vi).
