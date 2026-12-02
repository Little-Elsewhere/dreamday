# Design

## Context

- Đây là change đầu tiên của bản dựng lại: chưa có người dùng, chưa có dữ liệu cần giữ. Code cũ trong `apps/*` chỉ để tham khảo (xem proposal.md - Why).
- Stack local đã có: PostgreSQL, Mailpit (SMTP), RustFS (S3), Nginx với `dreamday.local` → frontend, `api.dreamday.local` → backend, `media.dreamday.local` → RustFS.
- Yêu cầu hành vi nằm trong `specs/user-auth` và `specs/user-profile`; tài liệu này chỉ ghi các quyết định kỹ thuật không suy ra được từ spec.

## Goals / Non-Goals

**Goals:**
- Khung code mới, tối giản, đủ làm nền cho các change sau (trips, membership, …).
- Mọi scenario của change này có test tự động chạy được trên máy local và CI.

- Backend viết bằng Rust và đồng thời là dự án học Rust của người làm: dùng tính năng chuẩn và mới nhất của framework và crate (macro derive, helper của axum, serde, sqlx, thiserror) thay vì tự viết lại thứ chúng đã có; không tự viết `macro_rules!` hay generic khi chưa cần; mỗi khái niệm Rust mới (kể cả việc một macro derive sinh ra code gì) được giải thích lần đầu dùng.

**Non-Goals:**
- Hàng đợi việc nền (queue/worker), cache, rate limit theo IP, quan sát/metrics.
- Tách thư viện dùng chung giữa FE và BE (quy tắc validate được viết ở cả hai phía).
- Sinh tài liệu OpenAPI (frontend gọi backend qua vài endpoint, kiểu dữ liệu viết tay bằng zod).

## Decisions

### D0. Backend chuyển từ FastAPI sang Rust (axum)
Backend viết lại bằng Rust: `axum` (HTTP), `tokio` (async runtime), `sqlx` (PostgreSQL, migration), `serde` (JSON), `thiserror` (kiểu lỗi), `tracing` (log).
- Lý do: người làm muốn học Rust thật sự và chấp nhận chậm trong vài tháng đầu. Thời điểm đổi rẻ nhất vì chưa có code mới; spec không phụ thuộc ngôn ngữ.
- Thay vì: giữ FastAPI → nhanh hơn lúc đầu nhưng không đạt mục tiêu học.

### D1. Dựng lại trong chính hai submodule, gắn tag cho code cũ
Code cũ được gắn tag `legacy` trên remote rồi xóa khỏi nhánh `develop` ở task đầu tiên; bộ khung mới viết từ đầu.
- Thay vì: viết song song trong thư mục mới → hai bộ code cùng tồn tại, dễ nhầm và dễ "bê" code cũ sang. Tag giữ lại được mọi thứ để tham khảo.

### D2. Backend: một crate, tổ chức theo feature
Một crate duy nhất (không workspace), mỗi tính năng một thư mục, phần dùng chung ở `src/shared/`.
```
apps/backend/
├── Cargo.toml
├── migrations/               file SQL (từ task 1.4)
├── src/
│   ├── main.rs               chỉ khởi động: log, Config, AppState, mở cổng
│   ├── lib.rs                khai báo module + build_router(state)
│   ├── health.rs             GET /health
│   ├── shared/
│   │   ├── mod.rs
│   │   ├── config.rs         Config::from_env()
│   │   ├── state.rs          AppState
│   │   ├── error.rs          AppError
│   │   ├── extract.rs        AppJson
│   │   ├── locale.rs         Locale (extractor)
│   │   ├── clock.rs          trait Clock, SystemClock, FakeClock
│   │   ├── crypto.rs         (task 1.6)
│   │   ├── mailer.rs         (task 4.3)
│   │   └── storage.rs        (task 5.3)
│   ├── auth/                 mod.rs, model.rs, dto.rs, db.rs, routes.rs, service/ (nhóm task 4)
│   │                         + password.rs, token.rs, emails.rs
│   └── profile/              mod.rs, model.rs, dto.rs, db.rs, routes.rs, service/ (nhóm task 5)
└── tests/
    └── api/
        ├── main.rs           khai báo module của mọi file test
        ├── helpers.rs        dựng AppState giả cho test
        └── health.rs
```
- **`main.rs` mỏng, logic trong `lib.rs`.** `main.rs` chỉ khởi động; module và hàm `build_router(state)` nằm trong `src/lib.rs` để test trong `tests/` dựng được router với state giả (test tích hợp chỉ import được thư viện, không import được `main.rs`).
- **Thư mục dùng chung tên `shared`, không phải `core`.** Rust có sẵn crate `core`; một module cùng tên ở gốc crate làm `use core::…` thành mơ hồ và gây lỗi khó hiểu cho người mới.
- **Mỗi module tính năng có năm phần bắt buộc.** `mod.rs` khai báo các phần còn lại là module private và chỉ `pub use` những gì module khác được dùng (ví dụ `router`, extractor `CurrentUser`); `model.rs` chứa entity, hàng DB, enum nghiệp vụ và newtype của giá trị đã kiểm tra (D16); `dto.rs` chứa struct request/response của API, trong đó góc nhìn công khai luôn là struct riêng (ví dụ `PublicProfile` tách khỏi hồ sơ có email); `db.rs` chứa mọi truy vấn sqlx vào bảng của module; `service/` là thư mục, mỗi use case một file (`service/register.rs`, `service/login.rs`…) chứa logic nghiệp vụ, gọi hàm trong `db.rs` và không viết SQL, còn `service/mod.rs` chỉ khai báo và re-export; `routes.rs` chứa handler axum (nhận và trả dto) và hàm `router() -> Router<AppState>`. `lib.rs` gộp các router bằng `merge`, nên thêm tính năng chỉ là thêm một thư mục và một dòng trong `build_router`.
- **File theo trách nhiệm cho phần dùng chung giữa các use case.** Logic mà nhiều use case của cùng một tính năng dùng nằm trong file riêng ở cấp tính năng, đặt tên theo việc nó làm: ví dụ `auth/password.rs` (hash và kiểm tra mật khẩu trong `spawn_blocking`), `auth/token.rs` (sinh token, phát token kèm thu hồi token cũ), `auth/emails.rs` (template `askama` và hàm render trả `Email`). Chỉ tạo file khi đã có code để đặt vào. Lý do: một `service.rs` chứa cả kiểm tra, hash, token, SQL và email sẽ dài hàng nghìn dòng khi auth có đủ 10 use case.
- **Truy vấn trong `db.rs` là hàm tự do.** Mỗi truy vấn là một `async fn` nhận `&mut PgConnection` làm tham số đầu, trả `Result<_, sqlx::Error>`; không có struct giữ `PgPool`, không có trait. Vì nhận `&mut PgConnection`, cùng một hàm dùng được với connection mượn từ pool (`state.db.acquire()`) lẫn trong transaction (`&mut tx`). Mọi truy vấn đều nằm trong `db.rs`, kể cả truy vấn chỉ một use case dùng, để service đọc như các bước nghiệp vụ và mọi SQL chạm vào một bảng nằm ở một chỗ (dễ rà cột mã hóa theo D15 và ranh giới module). Tên hàm trong `db.rs` bắt đầu bằng động từ cho biết kiểu trả về: `get_…` khi bản ghi phải có (`fetch_one`, trả `T`), `find_…` khi có thể không có (`fetch_optional`, trả `Option<T>`), `list_…` khi trả nhiều bản ghi (`fetch_all`, trả `Vec<T>`), `count_…` khi đếm (`SELECT count(*)`, trả `i64`), `insert_…`/`update_…`/`revoke_…` cho lệnh ghi, `lock_…` khi đọc kèm `FOR UPDATE` để giữ khóa hàng tới hết transaction (ví dụ `lock_user_by_email_hmac` để hai request đăng ký lại cùng email không cùng phát token). Hàm tự do khác, kể cả hàm trợ giúp trong `tests/`, cũng bắt đầu bằng động từ theo cùng quy ước (ví dụ `count_users`, `get_password_hash`). Method trên struct theo quy ước của Rust (getter không có `get_`, constructor `new`/`from_…`).
- **Transaction do `service.rs` mở.** Khi nhiều lệnh ghi phải cùng thành công (ví dụ tạo user và token xác thực), service mở `state.db.begin()`, truyền `&mut tx` cho các hàm `db.rs` rồi `tx.commit()`. Không gọi `rollback()` tay: `tx` bị drop khi hàm thoát sớm qua `?` thì sqlx tự rollback. Việc có tác dụng ra ngoài (gửi email, upload file) chỉ làm sau khi commit, để không gửi link trỏ tới dữ liệu đã bị rollback.
- **Type đặt theo tính năng, không gom chung cả crate.** Type dùng chung nhiều module nằm trong `src/shared/`. Ngoại lệ: type private, chỉ một hàm dùng và thuộc phần hạ tầng (ví dụ `HealthBody` trong `health.rs`, `ErrorBody` trong `shared/error.rs`) nằm ngay cạnh hàm đó. Lý do: chuyển type sang file khác buộc phải nâng nó lên `pub(crate)`, lộ chi tiết nội bộ mà không được lợi gì.
- **Ranh giới module.** Mỗi module chỉ truy vấn bảng của chính nó, trong `db.rs` của nó; module khác lấy dữ liệu qua hàm công khai trong `service.rs` của module đó, không viết SQL vào bảng của nhau; `src/shared/` không phụ thuộc module tính năng nào. Ranh giới này do compiler kiểm tra: file con của một tính năng là private, nên module khác chỉ gọi được những gì `mod.rs` của nó re-export. Lý do: thêm tính năng là thêm thư mục mới, và sau này tách một module thành crate hay service riêng chỉ là di chuyển file.
- **`AppState`** là struct `Clone` truyền cho handler qua extractor `State` của axum. Task 1.3 có `config: Arc<Config>` và `clock: Arc<dyn Clock>`; các task sau thêm `db: PgPool`, `mailer`, `storage`, khóa mã hóa. Dịch vụ ngoài dùng `Arc<dyn Trait>` thay vì generic (`AppState<C: Clock>`) để chữ ký hàm ngắn và dễ đọc; chi phí gọi động không đáng kể so với I/O.
- **`Config`** đọc biến môi trường một lần trong `Config::from_env()` bằng `std::env::var`, trả `Result`; thiếu hoặc sai giá trị thì `main` in lỗi nêu tên biến và thoát. Không dùng crate config. Task 1.3 chỉ có `APP_PORT` (mặc định `8000`); app lắng nghe ở `0.0.0.0` để chạy được trong Docker.
- **`AppError`** là một `enum` (dùng `thiserror`) implement `IntoResponse`, trả lỗi dạng D14. Handler trả `Result<_, AppError>` và dùng `?`. Lỗi không lường trước (DB, I/O) thành biến thể `Internal`: ghi log chi tiết bằng `tracing`, chỉ trả mã `internal_error` cho client. `Internal` giữ lỗi gốc (`Box<dyn Error + Send + Sync>`) thay vì chuỗi, để log còn đủ chuỗi nguyên nhân; mỗi loại lỗi hạ tầng có một `impl From` để code chỉ cần `?`, không `map_err`. Biến thể được thêm dần theo scenario.
- **`Locale`** trong `src/shared/locale.rs` là extractor (`FromRequestParts`, rejection là `Infallible` vì luôn có giá trị): lấy tag đầu tiên của `Accept-Language`, bắt đầu bằng `vi` thì là `Vi`, còn lại là `En`. Không đọc q-value: header này do server Next.js đặt bằng đúng locale của giao diện (D8), không phải header của trình duyệt.
- **Middleware** gắn trong `build_router`: `TraceLayer` của `tower-http` ghi log mỗi request (method, path, status, thời gian xử lý); `tower::timeout` giới hạn mỗi request 30 giây, lỗi hết giờ được `HandleErrorLayer` đổi thành `AppError::RequestTimeout` (`408`, `code` là `request_timeout`) để vẫn đúng dạng D14. Giới hạn body 2 MB là mặc định của axum (D14, USER-AUTH-S49).
- **Tắt máy êm (graceful shutdown).** `main.rs` chờ `SIGINT`/`SIGTERM` rồi gọi `axum::serve(...).with_graceful_shutdown(...)` để các request đang chạy được trả lời. Việc chạy nền (gửi email) được tạo qua `TaskTracker` của `tokio-util` giữ trong `AppState`; sau khi server dừng, `main` gọi `close()` rồi `wait()` để email đang gửi không bị mất.
- **Bí mật trong `Config`.** `database_url` và `smtp_url` có thể chứa mật khẩu nên có kiểu `SecretString` của crate `secrecy`: `Debug` in `[REDACTED]`, chỉ đọc được bằng `expose_secret()` ở chỗ kết nối. Khóa mã hóa dùng `SecretKey` (D15).
- **Lint.** `Cargo.toml` có mục `[lints]`: `unsafe_code = "forbid"`; clippy `dbg_macro`, `todo`, `unimplemented` là `deny`, cùng với `clippy.toml` cấm `Utc::now()` ngoài `SystemClock`.
- **`AppJson<T>`** trong `src/shared/extract.rs` thay `axum::Json<T>` ở mọi handler nhận body. Nó dùng `#[derive(FromRequest)]` của axum (feature `macros`) với `#[from_request(via(axum::Json), rejection(AppError))]`: axum đọc body bằng `Json<T>`, rồi đổi lỗi bằng `impl From<JsonRejection> for AppError` thành `AppError::InvalidBody`. Lý do: lỗi mặc định của axum là chữ thường, không theo D14, và cùng mã `422` với `validation_failed`.
- **`Clock`** có một hàm `now()` trả `DateTime<Utc>` của `chrono` (bật feature `chrono` của sqlx từ task 1.4). `FakeClock` (chỉnh được giờ) nằm trong `src/shared/clock.rs` chứ không trong `#[cfg(test)]`, vì test trong `tests/` không thấy được code `#[cfg(test)]` của thư viện.
- **`GET /health`** trả `200` với `{ "status": "ok" }` và không chạm DB; chỉ dùng cho healthcheck của Compose.
- **Log** bằng `tracing` + `tracing-subscriber`, khởi tạo trong `main.rs`.
- **Dependency của task 1.3:** `axum`, `tokio`, `serde`, `serde_json`, `thiserror`, `tracing`, `tracing-subscriber`, `chrono`; dev: `tower` (cho `oneshot`), `http-body-util` (đọc body trong test). Crate khác thêm ở task dùng tới nó.
- Truy vấn dùng `sqlx::query!`/`query_as!` để SQL được kiểm tra với schema lúc build; `.sqlx/` (cache truy vấn) được commit để build Docker/CI không cần DB.
- Migration là file SQL trong `migrations/`, chạy bằng `sqlx::migrate!()` khi app khởi động (sqlx tự giữ advisory lock); không cần service migrate riêng.
- Thay vì: ORM (SeaORM, Diesel) → thêm một lớp phải học, che mất SQL; repository dạng struct giữ `PgPool` kèm trait để mock như code cũ → test chạy trên Postgres thật (D3) nên không cần mock, và struct tự giữ pool thì khó cho nhiều truy vấn dùng chung một transaction; SQL viết thẳng trong `service.rs` → SQL lẫn với logic, truy vấn vào một bảng rải khắp các use case; workspace nhiều crate → chưa có vấn đề thời gian build để giải quyết; một `types.rs` chung cho cả crate → type của mọi tính năng trộn vào một chỗ và phá ranh giới module; nhiều service (microservices) → một người làm, chưa có người dùng, nên chi phí vận hành và gọi qua mạng lớn hơn lợi ích.

### D3. Test backend chạy trên PostgreSQL thật
- `#[sqlx::test]` tạo một database riêng cho mỗi test trên Postgres của Compose và chạy sẵn migration; test gọi thẳng `Router` bằng `tower::ServiceExt::oneshot`, không mở cổng HTTP.
- Thời gian, gửi email và lưu file đi qua trait trong `AppState` (`Clock`, `Mailer`, `Storage`); test dùng bản giả (đồng hồ chỉnh được, mailer ghi vào bộ nhớ) để kiểm tra các mốc 60 giây / 15 phút / 30 phút / 30 ngày mà không phải chờ. Test tích hợp storage dùng RustFS thật.
- Tên test chứa ID scenario (ví dụ `user_auth_s23_locks_on_fifth_failure`).
- Mọi test tích hợp nằm trong một crate `tests/api/` (`main.rs` khai báo mỗi file test là một module, `helpers.rs` chứa phần dựng app giả) thay vì mỗi file một crate, để Cargo chỉ biên dịch và link một binary test.
- Test trong `tests/` được biên dịch thành crate riêng nên chỉ thấy item `pub`: chúng chỉ gọi qua HTTP (`build_router`). Logic nội bộ (quy tắc mật khẩu, chuẩn hóa, mã hóa) được test trong `#[cfg(test)] mod tests` ngay trong file, vì module con thấy được item private.
- Frontend: Vitest cho logic thuần (validate mật khẩu, kiểm tra đích quay lại), Playwright cho luồng chính, đọc email qua API của Mailpit.

### D4. Mô hình dữ liệu
```
users           id, email_ciphertext, email_hmac (unique), password_hash,
                display_name_ciphertext, email_verified_at, avatar_key, created_at, updated_at
sessions        id, user_id, token_hash (unique), created_at, last_used_at,
                expires_at, revoked_at
email_tokens    id, user_id, purpose (verify_email | reset_password), token_hash (unique),
                created_at, expires_at, consumed_at, revoked_at
login_throttles email_hmac (PK), failed_count, locked_until, updated_at
```
- `email_ciphertext`, `email_hmac` và `display_name_ciphertext` là `bytea`, tính từ giá trị đã chuẩn hóa theo D15.
- `users` chưa có `deleted_at` vì xóa tài khoản nằm ngoài phạm vi; thêm khi có change xóa tài khoản.
- Một bảng `email_tokens` cho cả hai loại link vì chúng có cùng vòng đời (phát, hết hạn, dùng, bị thay). Phát link mới thì đặt `revoked_at` cho các link còn hiệu lực cùng `purpose`. Cooldown 60 giây kiểm tra bằng `created_at` của link gần nhất cùng `purpose`.
- `login_throttles` khóa theo email, không theo `user_id`, để email không có tài khoản cũng bị đếm và khóa (USER-AUTH-S27).
- Mọi cột thời gian (`created_at`, `updated_at`, `expires_at`, `last_used_at`, `locked_until`, `consumed_at`, `revoked_at`, `email_verified_at`) do app truyền vào từ `state.clock.now()`, kể cả `updated_at` khi `UPDATE`. Migration không dùng `DEFAULT now()` và không có trigger tự cập nhật; cột bắt buộc để `NOT NULL` không có `DEFAULT`, nên quên truyền là lỗi lúc biên dịch của `sqlx::query!`. Truy vấn so sánh thời gian nhận mốc hiện tại làm tham số (`expires_at > $1`), không gọi `now()` trong SQL.
  - Lý do: chỉ có một đồng hồ. Test dùng `FakeClock` để tua tới các mốc 60 giây, 15 phút, 30 ngày (D3); nếu một cột lấy `now()` của Postgres thì nó là giờ thật, lệch với giờ giả, và các phép so như cooldown theo `created_at` (USER-AUTH-S18) hay phiên hết hạn theo `last_used_at` (USER-AUTH-S29) sai. Trên production, đồng hồ server app và server DB cũng có thể lệch nhau.
  - Thay vì: `DEFAULT now()` kèm trigger cập nhật `updated_at` → hai đồng hồ như trên, và Postgres không có sẵn `ON UPDATE` nên mỗi bảng phải gắn trigger PL/pgSQL riêng; kết hợp (DB tự điền cột chỉ để lưu vết, `Clock` cho cột logic có đọc) → phải nhớ cột nào thuộc loại nào, và việc phân loại đổi theo thời gian (ví dụ `created_at` của `email_tokens` vốn để lưu vết nhưng được cooldown đọc). Chi phí của cách đã chọn nhỏ vì mọi truy vấn nằm trong `db.rs` (D2).

### D5. Token: ngẫu nhiên 256 bit, lưu SHA-256
Session token và token trong link email đều có 256 bit ngẫu nhiên; DB chỉ lưu SHA-256 của token.
Token sinh từ 32 byte của `rand` (CSPRNG của hệ điều hành), mã hóa base64url; hash bằng `sha2`.
- Thay vì: argon2/bcrypt cho token → token đã đủ ngẫu nhiên nên hash nhanh là đủ, và tra cứu được bằng index.
- Mật khẩu dùng argon2id (crate `argon2`). Hash và verify argon2 tốn CPU nên chạy trong `tokio::task::spawn_blocking` để không chặn runtime.

### D6. Chuẩn hóa Unicode
Mật khẩu và tên hiển thị được chuẩn hóa NFC (crate `unicode-normalization`) trước khi kiểm tra và lưu/hash. Độ dài tính theo số ký tự (`char`) sau NFC, không theo byte. Phân loại chữ hoa/thường/chữ số dùng `char::is_uppercase`, `is_lowercase`, `is_numeric` của Rust (theo Unicode).
- Lý do: cùng một chữ `ạ` có thể được bàn phím gửi ở dạng dựng sẵn hoặc tổ hợp; không chuẩn hóa thì người dùng gõ đúng mật khẩu vẫn bị báo sai khi đổi thiết bị.

### D7. Chống dò email bằng thời gian phản hồi
- Đăng nhập với email không có tài khoản vẫn chạy verify argon2 với một hash giả, để thời gian phản hồi tương đương email có tài khoản.
- Đăng ký / gửi lại xác thực / quên mật khẩu: gửi email trong một task `tokio::spawn` tách khỏi request, để việc có hay không gửi email không làm chênh thời gian phản hồi.
- Đếm sai đăng nhập dùng `INSERT … ON CONFLICT … DO UPDATE` trên `login_throttles` để nhiều request song song không làm sai bộ đếm. Trạng thái khóa được kiểm tra trước khi verify mật khẩu.

### D8. Gửi email trực tiếp qua SMTP, không có hàng đợi
Trait `Mailer` có hàm `async fn send`, khai báo bằng macro `#[async_trait]` của crate `async-trait` vì hàm async viết thẳng trong trait chưa dùng được với `dyn Mailer`; bản thật `SmtpMailer` dùng `AsyncSmtpTransport<Tokio1Executor>` của `lettre` (feature `tokio1-rustls`), cấu hình bằng `SMTP_URL` (`smtp://`/`smtps://`) và `SMTP_FROM`; bản giả `FakeMailer` ghi lại email cho test. Email được gửi trong một task `tokio` tạo qua `TaskTracker` của `AppState` (D2), tách khỏi request: lỗi gửi chỉ ghi log, request vẫn trả kết quả bình thường. Email là văn bản thuần, mẫu viết bằng `askama` (template được kiểm tra lúc build), mỗi loại một file có nhánh `vi`/`en`; link dùng `APP_URL`. Ngôn ngữ lấy từ header `Accept-Language` mà frontend đặt bằng locale hiện tại của giao diện (USER-AUTH-R15).
- Thay vì: queue + worker → thêm hạ tầng; khi gửi lỗi người dùng đã có nút gửi lại.

### D9. Mở link trong email không tự dùng token
Link email trỏ tới trang frontend (`/{locale}/verify-email?token=…`, `/{locale}/reset-password?token=…`). Trang xác thực hiển thị nút "Xác thực email"; token chỉ bị dùng khi người dùng bấm (POST).
- Lý do: một số dịch vụ email (bộ lọc link an toàn) tự mở link để quét; nếu GET đã dùng token thì link chết trước khi người dùng bấm, đặc biệt nguy hiểm khi link chỉ sống 15 phút.

### D10. Phiên qua BFF
- Next.js gọi `POST /auth/login` phía server, nhận token trong body và tự đặt cookie `dd_session` (`HttpOnly`, `Secure`, `SameSite=Lax`, `Path=/`, `Max-Age` 30 ngày). Mỗi lần Next.js gọi backend thay cho người dùng, nó gửi `Authorization: Bearer <token>`.
- Backend không đặt cookie và không đọc cookie; mọi API cần đăng nhập chỉ nhận header `Authorization`.
- Mỗi request hợp lệ cập nhật `last_used_at` và `expires_at = now + 30 ngày` (một câu `UPDATE`). Next.js làm mới `Max-Age` của cookie trong `proxy.ts` để cookie không hết hạn trước phiên.
- Mutation đi qua Server Actions, vốn đã kiểm tra `Origin`; kết hợp `SameSite=Lax` là đủ chống CSRF, không cần token CSRF riêng.

### D11. Đích quay lại
Tham số `next` được chấp nhận chỉ khi bắt đầu bằng một `/` và không bắt đầu bằng `//` hoặc `/\`; ngược lại bị bỏ qua (USER-AUTH-R14). Khi đăng ký, `next` được gắn vào link xác thực trong email để giữ được đích kể cả khi người dùng mở email trên thiết bị khác, rồi được truyền tiếp sang trang đăng nhập.

### D12. Avatar
- Xử lý ảnh bằng crate `image`: nhận diện định dạng từ nội dung (`with_guessed_format`), chỉ nhận `JPEG`/`PNG`/`WEBP`, đặt `image::Limits` để chặn ảnh "bom giải nén", xoay theo orientation EXIF trước khi bỏ metadata, cắt vuông ở giữa, resize 512×512. Encode WebP **lossy** bằng crate `webp` (bọc libwebp) vì `image` chỉ ghi được WebP lossless (file lớn hơn nhiều). Ảnh encode lại từ pixel nên không mang theo metadata nào.
- Xử lý ảnh tốn CPU nên chạy trong `spawn_blocking`. Body upload bị giới hạn 5 MB bằng `DefaultBodyLimit` của axum.
- S3 dùng `aws-sdk-s3` với `force_path_style` để làm việc với RustFS.
- Lưu ở bucket công khai với key ngẫu nhiên `avatars/<uuid4>.webp`, header `Cache-Control: public, max-age=31536000, immutable`. URL = `MEDIA_PUBLIC_URL` + key.
- Thay/gỡ avatar: ghi key mới vào DB trước, sau đó chuyển file cũ sang bucket riêng tư (`archive/avatars/<user_id>/<key>`) bằng copy rồi xóa khỏi bucket công khai.
- Frontend chưa có công cụ cắt ảnh trong change này; server cắt vuông ở giữa theo USER-PROFILE-R3.
- Upload đi qua Server Action nên cần nâng `serverActions.bodySizeLimit` của Next.js lên 6 MB.

### D13. Avatar mặc định tính ở frontend
Chữ cái đầu và màu nền tính ở frontend từ tên hiển thị và `user.id` (hash id → một màu trong bảng màu cố định). Backend không lưu gì thêm.

### D14. Lỗi API dạng mã, dịch ở frontend
Backend trả lỗi dạng `{ "code": "...", "fields": { "<field>": ["<code>", …] } }`, ví dụ `password_missing_uppercase`. Lỗi dữ liệu trả `422` với `code` là `validation_failed`; mã của trường: `email_invalid`, `display_name_length`, `password_length`, `password_missing_uppercase`, `password_missing_lowercase`, `password_missing_digit`, `password_missing_special` (một trường có thể có nhiều mã). Đăng ký thành công trả `202` với body rỗng, giống hệt khi email đã tồn tại (USER-AUTH-R2). Frontend dịch mã sang tiếng Việt/Anh. Frontend cũng kiểm tra trước bằng zod để báo lỗi ngay khi gõ, nhưng backend luôn là nơi quyết định.
- Body không đọc được (không phải JSON hợp lệ, thiếu trường, sai kiểu, thiếu `Content-Type: application/json`) trả `400` với `code` là `invalid_body`, không có `fields` (USER-AUTH-S48). Body lớn hơn giới hạn (mặc định 2 MB của axum) trả `413` với `code` là `payload_too_large` (USER-AUTH-S49), để client phân biệt được với body sai dạng; upload ảnh (D12) dùng lại mã này. Request chạy quá 30 giây trả `408` với `code` là `request_timeout` (D2). Không tách mã theo nguyên nhân: frontend luôn gửi body đúng dạng sau khi zod kiểm tra, nên lỗi này là lỗi lập trình, không hiển thị cho người dùng; chi tiết từ serde chỉ ghi log ở mức `debug`.
- Mã lỗi của trường là enum `FieldErrorCode` trong `src/shared/error.rs` (serde `rename_all = "snake_case"`), nên compiler bắt mã gõ sai và JSON vẫn là chuỗi. Thêm mã mới phải sửa cùng lúc danh sách trên, enum này, union type `FieldErrorCode` và file dịch ở frontend (mã chính là key dịch của next-intl).
- Mã là chuỗi có nghĩa, không phải số: mã số không che được gì vì frontend phải giữ bảng số → thông báo, và thông tin nhạy cảm đã được che bằng hành vi (USER-AUTH-R2, S21, S27); chuỗi đọc được ngay trong log và test, và không cần bảng ánh xạ riêng có thể lệch giữa FE và BE.

### D15. Mã hóa thông tin cá nhân ở tầng ứng dụng
Cột được mã hóa trong change này: `users.email_ciphertext`, `users.display_name_ciphertext`. Bảng `login_throttles` chỉ lưu `email_hmac`. Tên hiển thị không cần tra cứu hay unique nên không có cột HMAC.
- Mã hóa bằng AES-256-GCM (crate `aes-gcm`), nonce 12 byte ngẫu nhiên cho mỗi lần mã hóa. Giá trị lưu: `key_version (1 byte) ‖ nonce (12 byte) ‖ ciphertext + tag (16 byte)`. Change này chỉ có `key_version = 1`; byte này để sau đổi khóa được mà không phải đổi định dạng.
- Tra cứu và unique dùng `email_hmac = HMAC-SHA256(DATA_HMAC_KEY, email đã chuẩn hóa)` (crate `hmac` + `sha2`).
- Hai khóa riêng `DATA_ENCRYPTION_KEY` và `DATA_HMAC_KEY` (32 byte, base64) đọc từ biến môi trường vào `AppState`; thiếu hoặc sai độ dài thì app không khởi động. Code nằm trong `src/shared/crypto.rs` với ba hàm `encrypt`, `decrypt`, `hmac`.
- Thay vì: `pgcrypto` → khóa phải đi vào câu SQL nên dễ lộ qua log; chỉ mã hóa at-rest → người đọc được DB đang chạy hoặc bản dump vẫn thấy email; mã hóa deterministic thay cho HMAC → lộ việc hai dòng cùng giá trị và ít thư viện Rust hỗ trợ.
- Prod bật thêm mã hóa at-rest của nhà cung cấp DB (không cần code).

### D16. Kiểm tra dữ liệu bằng newtype ("parse, don't validate")
Mỗi giá trị đầu vào có quy tắc là một newtype với field private và hàm `parse(&str) -> Result<Self, Vec<FieldErrorCode>>`: `EmailAddress` (bỏ khoảng trắng, chữ thường, kiểm tra định dạng), `Password` (NFC, quy tắc USER-AUTH-R3), `DisplayName` (bỏ khoảng trắng, NFC, 1–50 ký tự). Phần `Err` là `Vec<FieldErrorCode>` (D14). Vì chỉ `parse` tạo được giá trị, có một `Password` trong tay nghĩa là nó đã hợp lệ và đã chuẩn hóa; service và hàm hash nhận newtype thay vì `String`.
- DTO trong `dto.rs` giữ field `String` đúng hình dạng JSON. Chuyển từ DTO sang kiểu nghiệp vụ bằng `TryFrom` (ví dụ `TryFrom<RegisterRequest> for Registration`): gọi `parse` của mọi field rồi gom lỗi vào `FieldErrors`, để một request báo đủ mọi field sai và mọi quy tắc mật khẩu chưa đạt cùng lúc (USER-AUTH-S7).
- Newtype nằm trong `auth/model.rs` và được dùng lại cho đăng nhập (`EmailAddress`, USER-AUTH-S20), gửi lại xác thực, quên/đặt lại/đổi mật khẩu (`EmailAddress`, `Password`). `DisplayName` chuyển sang `src/shared/` khi `profile` cần nó (task 5.2).
- `Debug` của `Password` được viết tay, chỉ in `Password(..)`, để mật khẩu không lọt vào log mà struct chứa nó (ví dụ `Registration`) vẫn derive được `Debug`.
- Mỗi newtype có unit test ngay trong file (D3); test qua HTTP vẫn giữ nguyên theo scenario.
- Thay vì: `#[serde(try_from = "String")]` trên field → serde dừng ở field lỗi đầu tiên và axum trả lỗi dạng chữ thường thay vì D14; crate `validator`/`garde` → thêm macro derive che mất logic, và kiểm tra xong giá trị vẫn là `String` nên không ngăn được việc quên kiểm tra.

## Risks / Trade-offs

- [Server dừng sau khi trả response nhưng trước khi gửi xong email] → Email bị mất; người dùng bấm gửi lại. Chấp nhận được ở MVP.
- [Kẻ xấu cố tình nhập sai để khóa tài khoản người khác] → Đặt lại mật khẩu qua email mở khóa ngay (USER-AUTH-R11).
- [Link 15 phút hết hạn khi email đến chậm] → Trang báo hết hạn có sẵn nút gửi lại link mới.
- [Rust mới học nên chậm và dễ viết code khó đọc] → Task nhỏ, mỗi PR giải thích khái niệm Rust mới dùng; `cargo clippy -D warnings` và `cargo fmt` trong CI; tránh macro tự viết và generic khi chưa cần.
- [Build Rust trong Docker lâu] → Dùng `cargo-chef` để cache bước build dependency.
- [Crate `webp` cần libwebp (C)] → Dùng feature build tĩnh đi kèm crate; nếu vướng, tạm encode lossless rồi xử lý sau (không ảnh hưởng spec).
- [Mỗi request ghi vào bảng `sessions`] → Chấp nhận ở quy mô hiện tại; nếu thành điểm nghẽn thì chỉ gia hạn khi lần gia hạn trước đã quá một khoảng ngắn.
- [Mất khóa mã hóa] → Mọi email đã lưu không giải mã được nữa. Khóa prod phải được backup riêng (ví dụ password manager của team) và ghi rõ trong `README.md`.
- [Tên hiển thị đã mã hóa nên không tìm kiếm hay sắp xếp theo tên bằng SQL được] → Change này không cần; khi có tính năng cần (ví dụ tìm người dùng theo tên) thì quyết định trong change đó.
- [Kẻ tấn công chiếm được server app] → Có cả DB lẫn khóa nên mã hóa không bảo vệ được; ngoài phạm vi của D15.
- [Chuyển file avatar cũ thất bại sau khi DB đã cập nhật] → File cũ còn ở bucket công khai nhưng không còn được tham chiếu; ghi log để chuyển lại thủ công.

## Migration Plan

Không có dữ liệu cần chuyển. Database local được tạo lại từ đầu bằng migration `sqlx`; migration Alembic cũ đi theo tag `legacy`. Service `backend-migrate` trong Compose được bỏ vì app tự chạy migration khi khởi động (D2).
