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

### D2. Backend: một crate, chia theo tầng và theo feature
Một crate duy nhất (không workspace). Gốc `src/` chia theo tầng; mỗi tính năng là một module trong `features/`; trong mỗi module, mỗi loại item có file hoặc thư mục cố định. Phân tích và các dự án tham khảo: `reports/20261203T042306Z-backend-module-layout.md`.
```
apps/backend/
├── Cargo.toml, clippy.toml, build.rs
├── migrations/                  file SQL
├── templates/email/             mẫu askama
├── src/
│   ├── main.rs                  telemetry, Config::from_env, app::run; không có logic
│   ├── lib.rs                   khai báo module gốc, quyết định public API
│   ├── app.rs + app/            lắp ráp app: constants (REQUEST_TIMEOUT), router, middleware,
│   │                            shutdown, state (AppState), telemetry
│   ├── config.rs + config/      Config::from_env; constants (tên biến env, DEFAULT_PORT), error (ConfigError)
│   ├── http.rs + http/          lớp web dùng chung: error (AppError), validation (FieldErrors),
│   │                            extract/json (AppJson), extract/locale (extractor cho Locale)
│   ├── infra.rs + infra/        adapter ra ngoài, mỗi cái sau một trait: db (+ constants),
│   │                            clock (trait; system, fake), mailer (trait, Email, send_in_background;
│   │                            error, smtp, fake), storage (task 5.3)
│   ├── shared.rs + shared/      kiểu và thuật toán thuần: locale (enum Locale),
│   │                            crypto (key, cipher, hmac, error)
│   └── features.rs + features/
│       ├── health.rs            GET /health
│       └── auth.rs + auth/      constants, error, routes, handlers, dto/, model/, db/,
│                                security/, mail/, service/, extract/   (nhóm task 4; profile/ ở nhóm 5 cùng khuôn)
└── tests/api/                   main.rs, helpers.rs + helpers/ (constants, app, request), health.rs,
                                 database.rs, auth.rs + auth/ (register, verify_email, login, session, logout,
                                 resend_verification, forgot_password, reset_password, schema)
```
- **Kiểu file module mới.** Module có con khai báo ở `x.rs`, con nằm trong `x/`; không dùng `mod.rs` (The Rust Book gọi `x.rs` + `x/` là "the most idiomatic file paths", `mod.rs` là "older style"). Lint `clippy::mod_module_files` giữ quy ước này. File `x.rs` chỉ chứa khai báo `mod`, re-export và (nếu ngắn) item chính của module.
- **`main.rs` mỏng, logic trong thư viện.** `main.rs` chỉ khởi tạo log, đọc `Config` rồi gọi `app::run`, hàm này dựng `AppState`, mở cổng, chờ tín hiệu tắt và chờ task nền. `app::build_router(state)` là `pub` để test trong `tests/` dựng router với state giả (test tích hợp chỉ import được thư viện).
- **Chiều phụ thuộc.** `shared` không dùng module nội bộ nào và không phụ thuộc axum/sqlx; `http`, `infra`, `config` chỉ dùng `shared`; `features` dùng `http`, `infra`, `shared` và `app::AppState`; `app` dùng mọi module. Ngoại lệ có chủ đích: `app` dựng router từ `features` còn handler nhận `State<AppState>` từ `app`. Thư mục dùng chung tên `shared`, không phải `core`, vì Rust có sẵn crate `core`.
- **Mỗi loại item có chỗ cố định** trong module của nó:

  | Loại item | Nơi đặt |
  |---|---|
  | Hằng số nghiệp vụ (giá trị trong spec) và tham số vận hành (timeout, pool size, cổng mặc định, tên biến env) | `constants.rs` của module sở hữu |
  | Hằng số định dạng nội bộ chỉ một file dùng (ví dụ `NONCE_LENGTH`) | `const` private ở đầu file đó, để không phải nâng visibility |
  | Enum lỗi | `error.rs` của module |
  | Kiểu nghiệp vụ (newtype, enum nghiệp vụ, command, D16) | `model/`, mỗi kiểu một file, `parse` và unit test cùng file |
  | Kiểu request/response API, `TryFrom<…Request>` sang model | `dto/request.rs` (request và `TryFrom` của nó) và `dto/response.rs`, mỗi file chứa cả tính năng, theo thứ tự route; body giống hệt nhau dùng chung một struct (ví dụ `EmailRequest`); góc nhìn công khai luôn là struct riêng (ví dụ `PublicProfile`) |
  | Struct hàng DB và truy vấn sqlx | `db/`, mỗi bảng một file, struct ở đầu file |
  | Logic nghiệp vụ | `service/`, mỗi use case một file; phần nhiều use case dùng chung là file `pub(super)` cùng thư mục (ví dụ `service/email_token.rs`) |
  | Handler axum | `handlers.rs`, một file cho cả tính năng, theo thứ tự route; handler chỉ đọc request, gọi `TryFrom` và service, rồi trả status |
  | Extractor của tính năng (`CurrentUser`) | `extract/`, mỗi extractor một file; phần đọc header là hàm thuần có unit test cùng file, phần tra DB gọi qua `service/` |
  | Bảng route | `routes.rs`, chỉ `Router::new().route(…)`, path tương đối |
  | Thuật toán của tính năng (hash mật khẩu trong `spawn_blocking`, sinh token) | `security/`; dùng chung nhiều tính năng thì `shared/crypto/` |
  | Nội dung email (struct template askama, tiêu đề, render) | `mail/`, mỗi email một file |
  | Trait dịch vụ ngoài, bản thật, bản giả | `infra/<dịch vụ>.rs` + `infra/<dịch vụ>/<bản thật>.rs`, `fake.rs`, `error.rs` |

  Cấu trúc này áp dụng đầy đủ ngay từ đầu cho mọi tính năng, kể cả khi file chỉ vài dòng. "Chỉ tạo file khi đã có item" hiểu theo item: không tạo file rỗng hay file cho use case chưa làm (`service/login.rs` chỉ xuất hiện khi làm login). Tên file giống nhau theo use case ở `service/` và `tests/api/<tính năng>/`. `dto` (theo chiều request/response) và `handlers` không tách theo use case vì mỗi item chỉ vài dòng nối HTTP với service: tách mỗi use case một file chỉ thêm khai báo `mod`/`use` mà không giúp đọc hay review. Ngoại lệ: type private chỉ một hàm dùng thuộc phần hạ tầng (`HealthBody`, `ErrorBody`) nằm cạnh hàm đó.
- **Visibility.** Mặc định private; nới ra đúng một bậc khi cần:
  - `pub` chỉ cho public API của crate, tức thứ `main.rs` và `tests/` dùng. `lib.rs` để `app`, `config`, `infra`, `shared` là `pub`; `http` và `features` là private. Mọi kiểu xuất hiện trong item `pub` (field của `AppState`, `Config`, `SecretKey`, `FakeClock`, `FakeMailer`, `Email`) cũng phải `pub` (lint `private_interfaces`).
  - Item dùng giữa các file trong một module là `pub(crate)`. Ranh giới nằm ở khai báo `mod` private trong façade, nên `pub(crate)` trong `features/auth/db/users.rs` vẫn không ra khỏi `auth`.
  - `pub(super)` chỉ dùng ở con trực tiếp của module, khi item chỉ dành cho module cha (`auth/constants.rs`, file trong `service/`). Ở file sâu hơn, `pub(super)` chỉ tới thư mục chứa file đó, và di chuyển file làm đổi phạm vi mà không báo.
  - Field của newtype luôn private, để `parse` là cách duy nhất tạo giá trị (D16). Struct hàng DB và dto dùng field `pub(crate)`.
  - Lint `unreachable_pub` bật ở mức warn (CI chạy `-D warnings`) để `pub` chỉ còn nghĩa là public API; không bật `clippy::redundant_pub_crate` vì hai lint đòi ngược nhau. Để `features`, `http` private giúp `dead_code` báo được item không ai dùng.
- **Façade và ranh giới module.** File `features/<x>.rs` khai báo mọi con là `mod` private và chỉ `pub(crate) use` những gì module khác được dùng (`router`, sau này `CurrentUser`, hàm công khai của service). Façade không có `pub(crate) mod` và không có `pub use …::*`. Mỗi module chỉ truy vấn bảng của chính nó; module khác lấy dữ liệu qua hàm façade re-export, compiler chặn mọi đường khác bằng lỗi `E0603`. Lý do: thêm tính năng là thêm thư mục; sau này tách một module thành crate riêng chỉ là di chuyển file và đổi `pub(crate)` thành `pub`.
- **Re-export theo loại thư mục.** Thư mục chứa kiểu (`model`, `dto`, `extract`) giữ con private và re-export phẳng (`model::Password`, không viết `model::password::Password`). `db` để con là `pub(crate) mod` và gọi theo bảng (`db::users::insert_user_unless_email_exists`). `service` re-export hàm cùng tên với file (`mod register; pub(crate) use register::register;`); hợp lệ vì module và hàm nằm ở hai namespace khác nhau. `mail` và `security` để con là `pub(crate) mod`.
- **Router.** `app/router.rs` quyết định tiền tố: `.nest("/auth", features::auth::router())`; tính năng chỉ khai báo path tương đối (`"/register"`). `build_router` có thứ tự cố định: gom mọi router tính năng → fallback 404 → `middleware::apply` một lần → `.with_state(state)`. Lý do: `.layer()` chỉ bọc route đã thêm trước nó; route thêm sau sẽ thiếu timeout và log mà không có lỗi nào.
- **Truy vấn trong `db/` là hàm tự do.** Mỗi truy vấn là một `async fn` nhận `&mut PgConnection` làm tham số đầu, trả `Result<_, sqlx::Error>`; không có struct giữ `PgPool`, không có trait. Vì nhận `&mut PgConnection`, cùng một hàm dùng được với connection mượn từ pool (`state.db.acquire()`) lẫn trong transaction (`&mut tx`). Mọi truy vấn đều nằm trong `db/`, kể cả truy vấn chỉ một use case dùng, để service đọc như các bước nghiệp vụ và mọi SQL chạm vào một bảng nằm ở một file (dễ rà cột mã hóa theo D15). Tên hàm tự do bắt đầu bằng động từ cho biết kiểu trả về: `get_…` khi bản ghi phải có (`fetch_one`, trả `T`), `find_…` khi có thể không có (`fetch_optional`, trả `Option<T>`), `list_…` (`fetch_all`, trả `Vec<T>`), `count_…` (trả `i64`), `insert_…`/`update_…`/`revoke_…` cho lệnh ghi, `lock_…` khi đọc kèm `FOR UPDATE` để giữ khóa hàng tới hết transaction (ví dụ `lock_user_by_email_hmac`). Hàm trợ giúp trong `tests/` theo cùng quy ước (`count_users`, `get_password_hash`). Method trên struct theo quy ước của Rust (getter không có `get_`, constructor `new`/`from_…`).
- **Transaction do service mở.** Khi nhiều lệnh ghi phải cùng thành công, service mở `state.db.begin()`, truyền `&mut tx` cho các hàm `db/` rồi `tx.commit()`. Không gọi `rollback()` tay: `tx` bị drop khi hàm thoát sớm qua `?` thì sqlx tự rollback. Việc có tác dụng ra ngoài (gửi email, upload file) chỉ làm sau khi commit.
- **`AppState`** (trong `app/state.rs`) là struct `Clone` truyền cho handler qua extractor `State`: `config: Arc<Config>`, `clock: Arc<dyn Clock>`, `db: PgPool`, `mailer: Arc<dyn Mailer>`, `background_tasks: TaskTracker`; các task sau thêm `storage`. Dịch vụ ngoài dùng `Arc<dyn Trait>` thay vì generic để chữ ký hàm ngắn; chi phí gọi động không đáng kể so với I/O.
- **`Config`** đọc biến môi trường một lần trong `Config::from_env()` bằng `std::env::var`, trả `Result`; thiếu hoặc sai giá trị thì `main` in lỗi nêu tên biến và thoát. Tên biến là hằng số trong `config/constants.rs`. Không dùng crate config. App lắng nghe ở `0.0.0.0` để chạy được trong Docker. `database_url` và `smtp_url` có kiểu `SecretString` của `secrecy` (`Debug` in `[REDACTED]`); khóa mã hóa dùng `SecretKey` (D15).
- **`AppError`** (trong `http/error.rs`) là `enum` dùng `thiserror`, implement `IntoResponse`, trả lỗi dạng D14; chỉ có các biến thể HTTP chung (`NotFound`, `BadRequest(code)`, `Unauthorized(code)`, `Forbidden(code)`, `TooManyRequests(code)` cho lỗi `400`/`401`/`403`/`429` mang mã riêng của tính năng như `token_invalid`, `login_locked`, `InvalidBody`, `PayloadTooLarge`, `RequestTimeout`, `Validation`, `Internal`). Lỗi riêng của tính năng là enum trong `error.rs` của tính năng và đổi sang `AppError` ở biên (D14). `Internal` giữ lỗi gốc (`Box<dyn Error + Send + Sync>`) để log còn đủ chuỗi nguyên nhân; chi tiết chỉ ghi log, client chỉ nhận `internal_error`.
- **`AppJson<T>`** (trong `http/extract/json.rs`) thay `axum::Json<T>` ở mọi handler nhận body: `#[derive(FromRequest)]` với `#[from_request(via(axum::Json), rejection(AppError))]`, lỗi đổi bằng `impl From<JsonRejection> for AppError` thành `InvalidBody` hoặc `PayloadTooLarge`. Lý do: lỗi mặc định của axum là chữ thường, không theo D14.
- **`Locale`** là enum thuần trong `shared/locale.rs`; extractor (`FromRequestParts`, rejection là `Infallible`) nằm trong `http/extract/locale.rs`: lấy tag đầu tiên của `Accept-Language`, bắt đầu bằng `vi` thì là `Vi`, còn lại là `En`. Không đọc q-value vì header do server Next.js đặt bằng đúng locale của giao diện (D8).
- **Middleware** (trong `app/middleware.rs`): `TraceLayer` của `tower-http` ghi log mỗi request; `tower::timeout` giới hạn 30 giây, lỗi hết giờ được `HandleErrorLayer` đổi thành `AppError::RequestTimeout` (`408`, `request_timeout`). Giới hạn body 2 MB là mặc định của axum (D14, USER-AUTH-S49).
- **Tắt máy êm.** `app::run` chờ `SIGINT`/`SIGTERM` rồi gọi `axum::serve(...).with_graceful_shutdown(...)`; sau khi server dừng, `app::shutdown::drain` gọi `close()` rồi `wait()` trên `TaskTracker` để email đang gửi không bị mất. Task nền chỉ được tạo qua `TaskTracker` (D8): `tokio::task::spawn` bị cấm bằng `disallowed-methods` trong `clippy.toml`.
- **`Clock`** có một hàm `now()` trả `DateTime<Utc>`. `SystemClock` và `FakeClock` nằm trong `infra/clock/`, không trong `#[cfg(test)]`, vì test trong `tests/` không thấy code `#[cfg(test)]` của thư viện. `clippy.toml` cấm `Utc::now()` ngoài `SystemClock`.
- **`GET /health`** trả `200` với `{ "status": "ok" }` và không chạm DB; chỉ dùng cho healthcheck của Compose.
- **Lint.** `Cargo.toml` có mục `[lints]`: `unsafe_code = "forbid"`, `unreachable_pub = "warn"`; clippy `dbg_macro`, `todo`, `unimplemented` là `deny`, `mod_module_files` là `warn`. `clippy.toml` cấm `chrono::Utc::now` và `tokio::task::spawn`.
- Truy vấn dùng `sqlx::query!`/`query_as!` để SQL được kiểm tra với schema lúc build; `.sqlx/` (cache truy vấn, khóa theo nội dung câu SQL) được commit để build Docker/CI không cần DB.
- Migration là file SQL trong `migrations/`, chạy bằng `sqlx::migrate!()` khi app khởi động (sqlx tự giữ advisory lock); không cần service migrate riêng.
- **Di chuyển code giữa các file** dùng `git mv` trong commit riêng, chỉ sửa `mod`/`use`, không sửa logic, để git nhận ra đổi tên và `git blame` giữ lịch sử.
- Thay vì: ORM (SeaORM, Diesel) → thêm một lớp phải học, che mất SQL; repository dạng struct giữ `PgPool` kèm trait để mock → test chạy trên Postgres thật (D3) nên không cần mock, và struct tự giữ pool thì khó cho nhiều truy vấn dùng chung một transaction; SQL viết thẳng trong service → SQL lẫn với logic; workspace nhiều crate (crates.io, Lemmy) → chưa có vấn đề thời gian build, ranh giới `mod` private đã cho compiler kiểm tra gần tương đương; một `shared/` gom mọi thứ dùng chung → trộn bốn loại code và làm `shared` phụ thuộc ngược vào tính năng; tầng `domain/` chung cả crate (zero2prod) → trộn kiểu của mọi tính năng; bắt đầu bằng file phẳng rồi tách khi lớn → mỗi tính năng có một hình dạng khác nhau và phải refactor lần hai; `prelude` hay `pub use …::*` → che chỗ item thật sự nằm và lộ item mới mà không ai quyết định; nhiều service (microservices) → một người làm, chưa có người dùng.

### D3. Test backend chạy trên PostgreSQL thật
- `#[sqlx::test]` tạo một database riêng cho mỗi test trên Postgres của Compose và chạy sẵn migration; test gọi thẳng `Router` bằng `tower::ServiceExt::oneshot`, không mở cổng HTTP.
- Thời gian, gửi email và lưu file đi qua trait trong `AppState` (`Clock`, `Mailer`, `Storage`); test dùng bản giả (đồng hồ chỉnh được, mailer ghi vào bộ nhớ) để kiểm tra các mốc 60 giây / 15 phút / 30 phút / 30 ngày mà không phải chờ. Test tích hợp storage dùng RustFS thật.
- Tên test chứa ID scenario (ví dụ `user_auth_s23_locks_on_fifth_failure`).
- Mọi test tích hợp nằm trong một crate `tests/api/` thay vì mỗi file một crate, để Cargo chỉ biên dịch và link một binary test. Cấu trúc theo tính năng như `src/`: `main.rs` khai báo module, `helpers.rs` + `helpers/` (`constants.rs` cho URL và khóa giả, `app.rs` dựng `TestApp` với state giả, `request.rs` gửi request và đọc response), `health.rs`, `database.rs`, `auth.rs` + `auth/` (`register.rs`, `verify_email.rs`, `resend_verification.rs`, `login.rs`, `session.rs`, `logout.rs`, `forgot_password.rs`, `reset_password.rs`, `schema.rs`); file test của một use case cùng tên với file trong `service/`.
- Test trong `tests/` được biên dịch thành crate riêng nên chỉ thấy item `pub` đi được từ gốc thư viện: chúng chỉ gọi qua HTTP (`app::build_router`), và các bản giả (`FakeClock`, `FakeMailer`) phải là `pub` (D2). Logic nội bộ (quy tắc mật khẩu, chuẩn hóa, mã hóa) được test trong `#[cfg(test)] mod tests` ngay trong file, vì module con thấy được item private.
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
- Mỗi lần đăng nhập giữ chỗ một lượt thử trước khi verify mật khẩu, bằng một câu `INSERT … ON CONFLICT … DO UPDATE … WHERE` trên `login_throttles`: email đang bị khóa thì không có lượt và bị từ chối ngay; ngược lại bộ đếm tăng 1, và lượt thứ 5 đặt khóa luôn. Lượt được coi là lần sai cho tới khi verify xong: đúng mật khẩu thì đặt bộ đếm về 0 cùng transaction tạo phiên; đúng mật khẩu nhưng chưa xác thực email thì trả lại lượt (trừ 1, gỡ khóa nếu xuống dưới 5). Hết thời gian khóa thì lượt kế tiếp đếm lại từ 1. Connection được trả về pool trước khi verify. Transaction tạo phiên khóa hàng `users` (`FOR UPDATE`) và so `password_hash` với hash vừa verify; khác nhau nghĩa là mật khẩu đã bị đặt lại hoặc đổi trong lúc verify, nên lượt đó là lần sai và không tạo phiên. Nhờ khóa hàng, đặt lại mật khẩu hoặc thấy được phiên vừa tạo để thu hồi, hoặc làm login đọc được hash mới (USER-AUTH-S35).
  - Lý do: kiểm tra khóa rồi mới ghi lần sai sau khi verify cho phép nhiều request song song cùng qua bước kiểm tra, nên đoán được nhiều hơn 5 mật khẩu (lỗi của Keycloak CVE-2024-4629). Postgres khóa hàng trong lúc chạy câu upsert nên các lượt được phát lần lượt, kể cả khi backend chạy nhiều instance.
  - Thay vì: chỉ cho mỗi email một lần đăng nhập đang chạy, giữ trong bộ nhớ (cách Keycloak sửa) → không đúng khi chạy nhiều instance; `SELECT … FOR UPDATE` giữ suốt lúc verify → mỗi request chờ giữ một connection, dồn request vào một email là cạn pool; semaphore cho request xếp hàng → chờ xong vẫn bị khóa, và hàng chờ giữ tài nguyên server.
  - Đánh đổi: request đang verify được tính tạm là lần sai, nên năm lần đăng nhập đúng gửi cùng lúc có thể bị báo khóa cho tới khi một lần thành công; process chết giữa lúc verify thì lượt đó tính là lần sai.

### D8. Gửi email trực tiếp qua SMTP, không có hàng đợi
Trait `Mailer` có hàm `async fn send`, khai báo bằng macro `#[async_trait]` của crate `async-trait` vì hàm async viết thẳng trong trait chưa dùng được với `dyn Mailer`; bản thật `SmtpMailer` dùng `AsyncSmtpTransport<Tokio1Executor>` của `lettre` (feature `tokio1-rustls`), cấu hình bằng `SMTP_URL` (`smtp://`/`smtps://`) và `SMTP_FROM`; bản giả `FakeMailer` ghi lại email cho test. Email được gửi trong một task tạo qua `TaskTracker` của `AppState` bằng `infra::mailer::send_in_background(&TaskTracker, Arc<dyn Mailer>, Email)` (không nhận `AppState`, để `infra` không phụ thuộc `app`), tách khỏi request; `tokio::task::spawn` bị cấm bằng clippy để mọi task nền đều được chờ khi tắt máy (D2): lỗi gửi chỉ ghi log, request vẫn trả kết quả bình thường. Email là văn bản thuần, mẫu viết bằng `askama` (template được kiểm tra lúc build), mỗi loại một file có nhánh `vi`/`en`; link dùng `APP_URL`. Ngôn ngữ lấy từ header `Accept-Language` mà frontend đặt bằng locale hiện tại của giao diện (USER-AUTH-R15).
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
- Xác thực email: `POST /auth/verify-email` với `{ "token": "…" }` trả `204` khi thành công (USER-AUTH-S13). Token đã dùng, đã bị thu hồi vì có link mới hơn, hoặc không tồn tại trả `400` với `code` là `token_invalid` (USER-AUTH-S14, S16); token còn lại nhưng quá 15 phút trả `400` với `code` là `token_expired` (USER-AUTH-S15), để frontend báo hết hạn kèm nút gửi lại. Token đã dùng hoặc bị thu hồi luôn là `token_invalid`, kể cả khi cũng đã quá hạn. Cả hai lỗi không thay đổi tài khoản.
- Gửi lại email xác thực: `POST /auth/resend-verification` với `{ "email": "…" }` luôn trả `202` với body rỗng như đăng ký, dù email không có tài khoản, đã xác thực, hay đang trong 60 giây chờ (USER-AUTH-R5, S17–S19). Email sai định dạng trả `422` với `fields.email` là `email_invalid`; lỗi này chỉ phụ thuộc chuỗi gửi lên nên không tiết lộ tài khoản.
- Đăng nhập: `POST /auth/login` với `{ "email": "…", "password": "…" }` trả `200` với `{ "token": "…" }` khi thành công (USER-AUTH-S20); token là session token theo D5, Next.js đặt nó vào cookie (D10). Email không có tài khoản hoặc sai mật khẩu trả `401` với `code` là `invalid_credentials` (USER-AUTH-S21). Đúng mật khẩu nhưng chưa xác thực email trả `403` với `code` là `email_not_verified` (USER-AUTH-S22) và không tính là lần sai; sai mật khẩu ở tài khoản chưa xác thực vẫn là `invalid_credentials`, để trạng thái xác thực chỉ lộ ra cho người biết mật khẩu. Email đang bị khóa, kể cả ở chính lần sai thứ 5 gây ra khóa, trả `429` với `code` là `login_locked` (USER-AUTH-S23, S24), giống hệt dù email có tài khoản hay không (USER-AUTH-S27). Email sai định dạng trả `422` với `fields.email` là `email_invalid` và không được đếm. Mật khẩu không bị kiểm tra theo quy tắc USER-AUTH-R3, vì quy tắc có thể đổi sau khi tài khoản đã tạo.
- API cần đăng nhập đọc `Authorization: Bearer <token>`. Thiếu header, header sai dạng, token không tồn tại, đã thu hồi hoặc đã hết hạn (`expires_at <= now`) đều trả `401` với `code` là `unauthenticated` và không có dữ liệu nào khác (USER-AUTH-S29, S31, S42). Phiên hợp lệ được gia hạn ở mọi API cần đăng nhập (D10).
- Kiểm tra phiên: `GET /auth/session` trả `204` khi phiên hợp lệ. Next.js gọi nó trong `proxy.ts` để biết cookie còn dùng được và làm mới `Max-Age` (D10, USER-AUTH-S28, S29, S41).
- Đăng xuất: `POST /auth/logout` (không có body) trả `204` và đặt `revoked_at` cho phiên của token gửi lên; các phiên khác của người dùng không đổi (USER-AUTH-S30, S31).
- Quên mật khẩu: `POST /auth/forgot-password` với `{ "email": "…" }` luôn trả `202` với body rỗng như gửi lại xác thực, dù email không có tài khoản hay đang trong 60 giây chờ (USER-AUTH-R10, S32–S34). Tài khoản chưa xác thực email cũng nhận link, vì đặt lại qua email chứng minh luôn quyền sở hữu email (USER-AUTH-S37). Link là `/{locale}/reset-password?token=…` (D9), token có `purpose` là `reset_password`; cooldown và việc thu hồi link cũ chỉ xét token cùng `purpose`, nên email xác thực vừa gửi không chặn email đặt lại. Email sai định dạng trả `422` với `fields.email` là `email_invalid`.
- Đặt lại mật khẩu: `POST /auth/reset-password` với `{ "token": "…", "password": "…" }` trả `204` khi thành công (USER-AUTH-S35). Mật khẩu mới được kiểm tra theo USER-AUTH-R3 trước khi đọc token: sai thì trả `422` với `fields.password` như đăng ký và link vẫn dùng được. Token đã dùng, đã bị thay, không tồn tại hoặc là token xác thực email trả `400` với `code` là `token_invalid`; token còn lại nhưng quá 15 phút trả `400` với `code` là `token_expired` (USER-AUTH-S38), cùng quy tắc với xác thực email. Thành công thì trong một transaction: đổi `password_hash`, đặt `revoked_at` cho mọi phiên còn hiệu lực của tài khoản, đặt bộ đếm `login_throttles` của email về 0 và gỡ khóa, đặt `email_verified_at` nếu chưa có, và đánh dấu token đã dùng (USER-AUTH-S35–S37). Mật khẩu được hash trước khi mở transaction để không giữ khóa hàng trong lúc chạy argon2.
- Đổi mật khẩu: `POST /auth/change-password` (cần đăng nhập) với `{ "current_password": "…", "new_password": "…" }` trả `204` khi thành công: đổi `password_hash`, thu hồi mọi phiên khác của người dùng và giữ phiên hiện tại (USER-AUTH-S39). Mật khẩu hiện tại sai trả `422` với `fields.current_password` là `password_incorrect` (USER-AUTH-S40); mật khẩu mới sai quy tắc USER-AUTH-R3 trả `422` với `fields.new_password` như đăng ký, và hai lỗi có thể cùng lúc. Mật khẩu hiện tại dài hơn giới hạn của USER-AUTH-R21 là `password_incorrect` mà không băm. Verify mật khẩu cũ và băm mật khẩu mới chạy qua `CpuLimiter` trước transaction; transaction khóa hàng `users`, kiểm tra `password_hash` chưa đổi trong lúc verify (đổi rồi thì cũng là `password_incorrect`), rồi cập nhật hash và thu hồi các phiên khác. Lỗi ở trường thay vì `401` vì người dùng đã đăng nhập và lỗi chỉ thuộc về ô mật khẩu hiện tại.
- Hồ sơ: `GET /me` (cần đăng nhập) trả `200` với `{ "id", "email", "display_name", "avatar_url", "created_at" }`; `avatar_url` là `MEDIA_PUBLIC_URL` + `avatar_key` hoặc `null` (USER-PROFILE-S1). `PATCH /me` với `{ "display_name": "…" }` trả `200` với cùng body; tên sai quy tắc trả `422` với `fields.display_name` là `display_name_length` (USER-PROFILE-S3, S4). Không có route nào nhận id của người dùng khác và field thừa trong body bị bỏ qua, nên người dùng chỉ đổi được hồ sơ của mình (USER-PROFILE-S5). Bảng `users` vẫn thuộc `auth`: `profile` gọi `get_account`/`rename_account` qua façade của `auth`, còn `profile` giữ handler và các kiểu response (`MeResponse`, `PublicProfile`).
- Avatar: `PUT /me/avatar` (cần đăng nhập) nhận body là chính các byte của ảnh, không phụ thuộc `Content-Type`; lớn hơn 5 MB trả `413 payload_too_large` (USER-PROFILE-S8); không phải JPEG/PNG/WebP theo nội dung, không giải mã được hoặc cạnh lớn hơn 10 000 px trả `422` với `fields.avatar` là `avatar_unsupported_format` (USER-PROFILE-S9). Thành công trả `200` với body như `GET /me`. `DELETE /me/avatar` trả `200` với `avatar_url` là `null` (USER-PROFILE-S12). Xử lý ảnh chạy qua `CpuLimiter` như argon2. Frontend chặn file quá 5 MB ngay trên trình duyệt trước khi gửi.
- Body không đọc được (không phải JSON hợp lệ, thiếu trường, sai kiểu, thiếu `Content-Type: application/json`) trả `400` với `code` là `invalid_body`, không có `fields` (USER-AUTH-S48). Body lớn hơn giới hạn (mặc định 2 MB của axum) trả `413` với `code` là `payload_too_large` (USER-AUTH-S49), để client phân biệt được với body sai dạng; upload ảnh (D12) dùng lại mã này. Request chạy quá 30 giây trả `408` với `code` là `request_timeout` (D2). Không tách mã theo nguyên nhân: frontend luôn gửi body đúng dạng sau khi zod kiểm tra, nên lỗi này là lỗi lập trình, không hiển thị cho người dùng; chi tiết từ serde chỉ ghi log ở mức `debug`.
- Mã lỗi của trường là enum riêng của từng tính năng (`AuthFieldError` trong `src/features/auth/error.rs`), derive `strum::IntoStaticStr` với `serialize_all = "snake_case"`, nên compiler bắt mã gõ sai và JSON vẫn là chuỗi. `FieldErrors` trong `src/http/validation.rs` là map field → `Vec<&'static str>` (`#[serde(transparent)]`) với hàm `add(field, code: impl Into<&'static str>)`, nên lớp HTTP không biết tính năng nào có mã gì và tính năng mới không sửa file dùng chung. Đổi tên một biến thể làm đổi mã API mà compiler không báo, nên mỗi enum mã lỗi có một unit test khóa danh sách chuỗi. Thêm mã mới phải sửa cùng lúc danh sách trên, enum của tính năng, union type `FieldErrorCode` và file dịch ở frontend (mã chính là key dịch của next-intl).
- Mỗi tính năng có enum lỗi riêng (`AuthError` trong `features/auth/error.rs`, dùng `thiserror` với `#[from]` cho `sqlx::Error`, `argon2::password_hash::Error`, `askama::Error`, `JoinError`); service trả `Result<_, AuthError>`. `impl From<AuthError> for AppError` nằm cùng file và là chỗ duy nhất quyết định status và mã của từng lỗi; nó dùng `match` liệt kê đủ biến thể, không có `_ =>`, để biến thể mới (ví dụ `InvalidCredentials` ở task 4.7) không biên dịch được cho tới khi được map, thay vì âm thầm thành `500`.
- Mã là chuỗi có nghĩa, không phải số: mã số không che được gì vì frontend phải giữ bảng số → thông báo, và thông tin nhạy cảm đã được che bằng hành vi (USER-AUTH-R2, S21, S27); chuỗi đọc được ngay trong log và test, và không cần bảng ánh xạ riêng có thể lệch giữa FE và BE.

### D15. Mã hóa thông tin cá nhân ở tầng ứng dụng
Cột được mã hóa trong change này: `users.email_ciphertext`, `users.display_name_ciphertext`. Bảng `login_throttles` chỉ lưu `email_hmac`. Tên hiển thị không cần tra cứu hay unique nên không có cột HMAC.
- Mã hóa bằng AES-256-GCM (crate `aes-gcm`), nonce 12 byte ngẫu nhiên cho mỗi lần mã hóa. Giá trị lưu: `key_version (1 byte) ‖ nonce (12 byte) ‖ ciphertext + tag (16 byte)`. Change này chỉ có `key_version = 1`; byte này để sau đổi khóa được mà không phải đổi định dạng.
- Tra cứu và unique dùng `email_hmac = HMAC-SHA256(DATA_HMAC_KEY, email đã chuẩn hóa)` (crate `hmac` + `sha2`).
- Hai khóa riêng `DATA_ENCRYPTION_KEY` và `DATA_HMAC_KEY` (32 byte, base64) đọc từ biến môi trường vào `AppState`; thiếu hoặc sai độ dài thì app không khởi động. Code nằm trong `src/shared/crypto/`: `key.rs` (`SecretKey`), `cipher.rs` (`encrypt`, `decrypt`; hằng số định dạng `KEY_VERSION`, `NONCE_LENGTH` để private trong file), `hmac.rs` (`hmac`), `error.rs` (`CryptoError`). `crypto` là code thuần, không I/O, nên thuộc `shared` chứ không thuộc `infra`.
- Thay vì: `pgcrypto` → khóa phải đi vào câu SQL nên dễ lộ qua log; chỉ mã hóa at-rest → người đọc được DB đang chạy hoặc bản dump vẫn thấy email; mã hóa deterministic thay cho HMAC → lộ việc hai dòng cùng giá trị và ít thư viện Rust hỗ trợ.
- Prod bật thêm mã hóa at-rest của nhà cung cấp DB (không cần code).

### D16. Kiểm tra dữ liệu bằng newtype ("parse, don't validate")
Mỗi giá trị đầu vào có quy tắc là một newtype với field private và hàm `parse(&str) -> Result<Self, Vec<AuthFieldError>>`: `EmailAddress` (bỏ khoảng trắng, chữ thường, kiểm tra định dạng), `Password` (NFC, quy tắc USER-AUTH-R3), `DisplayName` (bỏ khoảng trắng, NFC, 1–50 ký tự). Phần `Err` là `Vec<AuthFieldError>` (D14). Vì chỉ `parse` tạo được giá trị, có một `Password` trong tay nghĩa là nó đã hợp lệ và đã chuẩn hóa; service và hàm hash nhận newtype thay vì `String`.
- DTO request trong `dto/request.rs` giữ field `String` đúng hình dạng JSON. Chuyển từ DTO sang kiểu nghiệp vụ bằng `TryFrom` đặt trong file dto (ví dụ `impl TryFrom<RegisterRequest> for Registration` trong `dto/request.rs`), để chiều phụ thuộc là dto → model và model không đổi khi API đổi tên field: gọi `parse` của mọi field rồi gom lỗi vào `FieldErrors`, để một request báo đủ mọi field sai và mọi quy tắc mật khẩu chưa đạt cùng lúc (USER-AUTH-S7).
- Newtype nằm trong `features/auth/model/`, mỗi kiểu một file (`email_address.rs`, `password.rs`, `display_name.rs`, `registration.rs`), và được dùng lại cho đăng nhập (`EmailAddress`, USER-AUTH-S20), gửi lại xác thực, quên/đặt lại/đổi mật khẩu (`EmailAddress`, `Password`). `DisplayName` chuyển sang `src/shared/` khi `profile` cần nó (task 5.2), kèm enum mã lỗi riêng trong `shared`, vì `shared` không được phụ thuộc `AuthFieldError`.
- `Debug` của `Password` được viết tay, chỉ in `Password(..)`, để mật khẩu không lọt vào log mà struct chứa nó (ví dụ `Registration`) vẫn derive được `Debug`.
- Mỗi newtype có unit test ngay trong file (D3); test qua HTTP vẫn giữ nguyên theo scenario.
- Thay vì: `#[serde(try_from = "String")]` trên field → serde dừng ở field lỗi đầu tiên và axum trả lỗi dạng chữ thường thay vì D14; crate `validator`/`garde` → thêm macro derive che mất logic, và kiểm tra xong giá trị vẫn là `String` nên không ngăn được việc quên kiểm tra.

## Risks / Trade-offs

- [Process bị kill cứng hoặc crash sau khi trả response nhưng trước khi gửi xong email] → Email bị mất; người dùng bấm gửi lại. Khi tắt bình thường (`SIGTERM`), graceful shutdown chờ task nền xong (D2). Chấp nhận được ở MVP.
- [Kẻ xấu cố tình nhập sai để khóa tài khoản người khác] → Đặt lại mật khẩu qua email mở khóa ngay (USER-AUTH-R11).
- [Link 15 phút hết hạn khi email đến chậm] → Trang báo hết hạn có sẵn nút gửi lại link mới.
- [Cấu trúc nhiều file nhỏ khi tính năng còn ít use case] → Chấp nhận để mọi tính năng cùng một khuôn và không phải refactor lần hai (D2).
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
