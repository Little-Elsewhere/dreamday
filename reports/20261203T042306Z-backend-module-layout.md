# Đề xuất tổ chức file và thư mục cho backend

- Thời điểm: 2026-12-03T04:23:06Z (bản 2: rà lại theo quy tắc module và visibility của Rust; bản 3: thêm các rủi ro khi làm sai; bản 4: bỏ ngưỡng tách file, áp dụng cấu trúc đầy đủ ngay từ đầu theo quyết định của owner)
- Phạm vi: `apps/backend` tại commit `6c00590` (`src/`, `tests/api/`, `templates/`), đối chiếu D2, D3, D14, D16 trong `openspec/changes/add-auth/design.md` và quy tắc ranh giới module trong `openspec/config.yaml`
- Tiếp nối: `reports/20261202T031649Z-backend-structure-review.md` (báo cáo đó sửa logic và hạ tầng; báo cáo này chỉ bàn chỗ đặt code)
- Toolchain kiểm chứng: rustc 1.100.1, edition 2024, clippy cùng phiên bản

## Thay đổi so với bản 1

Bản 1 đúng hướng nhưng có năm chỗ chưa chuẩn, nay đã sửa trong báo cáo:

1. **Chọn sai kiểu file module.** Bản 1 khuyên dùng `mod.rs` và lint `self_named_module_files`. The Rust Book (chương 7.5, mục "Alternate File Paths") gọi `auth.rs` đặt cạnh thư mục `auth/` là "the most idiomatic file paths", còn `auth/mod.rs` là "older style, still supported path"; nhược điểm sách nêu là có nhiều file cùng tên `mod.rs` mở cùng lúc trong editor. `mod.rs` không bị deprecate và không có lint mặc định nào cảnh báo, nhiều dự án lớn (tokio, vaultwarden) vẫn dùng. Bản 2 đổi sang kiểu mới và dùng lint `clippy::mod_module_files`.
2. **Chưa có quy tắc visibility.** Bản 1 không nói gì là `pub`, `pub(crate)`, `pub(super)` hay private, cũng không nói `lib.rs` xuất ra những gì. Bản 2 thêm mục [Visibility và public API](#visibility-và-public-api). Mọi quy tắc trong mục đó đã được thử trên một crate mẫu với rustc 1.100.
3. **`send_in_background(state: &AppState)` đặt trong `infra/` làm `infra` phụ thuộc `app`,** trái với sơ đồ phụ thuộc của chính bản 1. Bản 2 cho hàm này nhận `&TaskTracker` và `Arc<dyn Mailer>`.
4. **`crypto` đặt nhầm trong `infra/`.** `infra/` được định nghĩa là adapter ra bên ngoài, nằm sau một trait, còn `crypto` là code thuần, không I/O. Đặt nó ở `infra/` còn khiến `config` (chứa `SecretKey`) phụ thuộc `infra`. Bản 2 chuyển `crypto` sang `shared/`.
5. **"Mọi `const` vào `constants.rs`" mâu thuẫn với nguyên tắc privacy của Rust.** Hằng số định dạng nội bộ (`NONCE_LENGTH`, `KEY_VERSION`) chỉ `cipher.rs` dùng. Chuyển sang file khác buộc phải nâng chúng lên `pub(super)`, để lộ chi tiết định dạng cho cả module anh em. Bản 2 tách hai loại hằng số (xem [Quy tắc đặt item](#quy-tắc-đặt-item-loại-nào-ở-file-nào)).

## Thay đổi so với bản 2

6. **Chưa nói tới chỗ dễ hỏng âm thầm.** Bản 3 thêm mục [Rủi ro khi làm sai và cách chặn](#rủi-ro-khi-làm-sai-và-cách-chặn). Mục này liệt kê những lỗi mà compiler và test hiện tại không bắt được, mỗi lỗi kèm một test hoặc lint để chặn. Đoạn mẫu `From<AuthError> for AppError` cũng đổi sang `match` liệt kê đủ biến thể.

## Thay đổi so với bản 3

7. **Bỏ ngưỡng tách file.** Bản 3 đề xuất bắt đầu bằng file phẳng (`dto.rs`, `handlers.rs`, `security.rs`, `mail.rs`) và chỉ tách thành thư mục khi vượt khoảng 300 dòng hoặc từ 3 use case trở lên. Owner quyết định áp dụng [cấu trúc đầy đủ](#cấu-trúc-đề-xuất) ngay từ lần refactor đầu, để mọi tính năng sau này theo một khuôn duy nhất và không phải refactor lần hai khi file lớn lên. Đánh đổi được chấp nhận: hiện có nhiều file chỉ 5–20 dòng, và mỗi use case mới chạm nhiều file hơn.

## Kết luận

**Hướng "mỗi tính năng một thư mục" vẫn đúng, nhưng bên trong đang chia theo "file nào tiện thì bỏ vào".** Có năm vấn đề cụ thể:

1. **`shared/` là thùng chứa chung.** Chín file trong đó thuộc bốn loại khác hẳn nhau: khởi động app (`config`, `state`), lớp HTTP (`error`, `extract`, phần extractor của `locale`), adapter ra ngoài (`db`, `mailer`, `clock`) và code thuần (`crypto`). Nhìn tên thư mục không biết một file thuộc loại nào, cũng không biết nó được phép `use` những gì.
2. **`shared/` đang phụ thuộc ngược vào `auth`.** `FieldErrorCode` trong `shared/error.rs` chứa `PasswordMissingDigit`, `DisplayNameLength`… là mã lỗi của auth. `AppError` có `From<argon2::…>` mà chỉ auth dùng argon2. Điều này vi phạm quy tắc "Shared code never depends on a feature module" của `config.yaml`. Khi thêm trips, members, expenses, mỗi tính năng sẽ phải sửa `shared/error.rs`.
3. **Một file trộn nhiều loại item.** `auth/model.rs` (355 dòng) chứa cùng lúc newtype nghiệp vụ, struct hàng DB (`NewUser`, `RegisteredUser`, `NewEmailToken`), enum `TokenPurpose`, hằng số và `TryFrom<RegisterRequest>` (khiến model phụ thuộc vào dto, sai chiều). `auth/emails.rs` vừa render template vừa spawn task nền. `auth/token.rs` vừa sinh số ngẫu nhiên vừa ghi DB.
4. **Hằng số và lỗi rải rác.** `REQUEST_TIMEOUT` ở `lib.rs`, `PASSWORD_LENGTH` ở `auth/model.rs`, `EMAIL_TOKEN_LIFETIME` ở `auth/token.rs`, tên biến môi trường viết thẳng thành chuỗi trong `config.rs`, đường dẫn `/auth/register` viết thẳng trong `routes.rs`. `ConfigError`, `CryptoError`, `MailError` mỗi cái nằm lẫn trong file logic.
5. **Public API của crate lớn hơn mức cần.** `lib.rs` có `pub mod shared`, và mọi file trong `shared/` đều `pub mod`. Như vậy `AppError`, `AppJson`, `crypto::encrypt` đều là public API, dù chỉ `main.rs` và `tests/` dùng thư viện này và hai nơi đó chỉ cần vài item. Hệ quả: lint `dead_code` không bao giờ báo item thừa trong `shared/`, vì rustc coi mọi item `pub` có thể được crate khác dùng.

**Đề xuất:** giữ một crate, giữ hàm tự do trong `db` (D2), nhưng:

- (a) tách `shared/` thành các tầng có tên rõ ràng và chiều phụ thuộc một chiều;
- (b) trong mỗi module, mỗi *loại* item có một file hoặc thư mục cố định: `constants.rs`, `error.rs`, `model/`, `dto/`, `db/`, `service/`, `handlers/`;
- (c) mỗi item có visibility hẹp nhất có thể, được compiler và lint kiểm tra.

## Các dự án đã tham khảo

Cây thư mục lấy trực tiếp từ nhánh chính của từng repo (qua GitHub API) tại thời điểm viết báo cáo.

| Dự án | Cách chia | Lấy gì cho Dreamday |
|---|---|---|
| `LukeMathWalker/zero-to-production` | Theo tầng ở gốc: `routes/`, `domain/`, `authentication/`, `startup.rs`, `configuration.rs`, `telemetry.rs`, `email_client.rs` | `startup.rs` + `telemetry.rs` tách khỏi `main.rs`; `domain/` mỗi newtype một file (`subscriber_email.rs`, `subscriber_name.rs`); route lớn thành thư mục, mỗi method một file (`login/get.rs`, `login/post.rs`) |
| `launchbadge/realworld-axum-sqlx` (nhóm làm sqlx) | Mọi thứ web trong `http/`: `error.rs`, `extractor.rs`, `types.rs`, mỗi tài nguyên một file/thư mục; `config.rs` ở gốc | Gom lỗi HTTP và extractor dùng chung vào một module `http/`; SQL nằm cạnh logic, không có tầng repository |
| `loco-rs/loco` (framework "Rails cho Rust", starter `examples/demo`) | `app.rs`, `controllers/`, `models/`, `views/`, `mailers/` (mỗi mail một thư mục template), `workers/`, `initializers/`, `dtos/` | Mỗi email có thư mục template riêng; `app.rs` là nơi lắp ráp duy nhất; tách `dtos/` khỏi `models/`. Dùng kiểu `mailers/auth.rs` cạnh `mailers/auth/` (kiểu file module mới) |
| `dani-garcia/vaultwarden` | `api/` (handler theo nhóm), `db/models/` (mỗi bảng một file), `auth.rs` cạnh `auth/`, `crypto.rs`, `config.rs`, `mail.rs` ở gốc | Mỗi bảng một file trong `db/`; `crypto` là module độc lập không biết gì về HTTP |
| `rust-lang/crates.io` | Workspace nhiều crate: `crates_io_database/src/models/` mỗi bảng một file, crate riêng cho kiểu API (`crates_io_api_types`) | Chia DB model theo bảng; tách hẳn kiểu request/response khỏi model. Workspace thì **chưa cần** (D2 đã giải thích) |
| `sebadob/rauthy` | Workspace: `api/` (handler) và `api_types/` (dto) song song, cùng tên file theo tài nguyên (`users.rs`, `sessions.rs`) | Dto và handler đặt tên file giống nhau theo use case để dễ tìm cặp |
| `LemmyNet/lemmy` | Workspace: `db_schema/src/source/` (struct hàng DB) tách khỏi `db_schema/src/impls/` (truy vấn) | Struct hàng DB là loại item riêng, không trộn với newtype nghiệp vụ |
| `tokio-rs/axum` `examples/` | Mỗi ví dụ một `main.rs`; `customize-extractor-error` tách mỗi cách làm extractor một file | Mẫu `AppJson` đang dùng; extractor dùng chung đặt trong module `extract` |

Điểm chung của các dự án lớn: **gốc crate có ít thư mục, mỗi thư mục là một tầng có trách nhiệm rõ ràng; bên trong tầng, file đặt tên theo tài nguyên hoặc use case; struct hàng DB, kiểu API và kiểu nghiệp vụ là ba loại khác nhau.** Dreamday đã làm đúng phần "theo tính năng", chỉ thiếu phần "loại item nào ở file nào" và "item nào được thấy từ đâu".

## Cấu trúc đề xuất

Dùng kiểu file module mới: module `x` có con thì khai báo ở `x.rs`, các con nằm trong thư mục `x/`. File `x.rs` chỉ chứa khai báo `mod`, `use` re-export và (nếu ngắn) item chính của module.

Cây dưới đây được áp dụng **đầy đủ ngay từ lần refactor đầu tiên**: mỗi loại item có file hoặc thư mục riêng, kể cả khi hiện chỉ có một use case và file chỉ vài dòng. Tính năng mới (profile, trips…) theo đúng khuôn này từ commit đầu, không có giai đoạn "file phẳng rồi tách sau".

Quy tắc "chỉ tạo file khi đã có item" của D2 vẫn giữ, nhưng hiểu theo **item**, không theo kích thước: không tạo file rỗng hay file cho use case chưa làm (`service/login.rs` chỉ xuất hiện khi làm login). Có item rồi thì item đó vào đúng chỗ của loại nó trong cây, dù file chỉ có một struct.

### Cây thư mục


```
src/
├── main.rs                      telemetry, Config::from_env, app::run; không còn logic
├── lib.rs                       khai báo module gốc, quyết định public API (xem mục Visibility)
│
├── app.rs                       pub fn run, pub use build_router, AppState
├── app/                         lắp ráp ứng dụng (composition root), được dùng mọi module
│   ├── constants.rs             REQUEST_TIMEOUT
│   ├── router.rs                build_router: nest router của từng tính năng, fallback 404
│   ├── middleware.rs            TraceLayer, timeout, HandleErrorLayer → AppError
│   ├── shutdown.rs              chờ SIGINT/SIGTERM
│   ├── state.rs                 AppState
│   └── telemetry.rs             khởi tạo tracing-subscriber
│
├── config.rs                    Config, Config::from_env, from_lookup
├── config/
│   ├── constants.rs             tên biến env (APP_PORT, DATABASE_URL…), DEFAULT_PORT
│   └── error.rs                 ConfigError
│
├── http.rs                      lớp web dùng chung, không biết tính năng nào tồn tại
├── http/
│   ├── error.rs                 AppError, ErrorBody, impl IntoResponse
│   ├── validation.rs            FieldErrors (map field → danh sách mã lỗi &'static str)
│   ├── extract.rs
│   └── extract/
│       ├── json.rs              AppJson
│       └── locale.rs            impl FromRequestParts for Locale
│
├── infra.rs                     adapter ra thế giới bên ngoài, mỗi cái sau một trait (D3)
├── infra/
│   ├── db.rs                    connect, migrate
│   ├── db/
│   │   └── constants.rs         MAX_CONNECTIONS
│   ├── clock.rs                 trait Clock
│   ├── clock/
│   │   ├── system.rs            SystemClock
│   │   └── fake.rs              FakeClock
│   ├── mailer.rs                trait Mailer, struct Email, send_in_background
│   └── mailer/
│       ├── error.rs             MailError
│       ├── smtp.rs              SmtpMailer
│       └── fake.rs              FakeMailer
│
├── shared.rs                    code thuần dùng chung: không I/O, không axum/sqlx, không phụ thuộc module nội bộ
├── shared/
│   ├── locale.rs                enum Locale, from_accept_language, code
│   ├── crypto.rs                pub use các item bên dưới
│   └── crypto/
│       ├── error.rs             CryptoError
│       ├── key.rs               SecretKey
│       ├── cipher.rs            encrypt, decrypt (+ const KEY_VERSION, NONCE_LENGTH private)
│       └── hmac.rs              hmac
│
├── features.rs                  mod auth; mod health; (re-export router cho app)
└── features/
    ├── health.rs                GET /health (một file là đủ)
    ├── auth.rs                  khai báo module con (private) + façade pub(crate)
    └── auth/
        ├── constants.rs         PASSWORD_LENGTH, DISPLAY_NAME_LENGTH, EMAIL_TOKEN_LIFETIME, TOKEN_BYTES
        ├── error.rs             AuthError, AuthFieldError, impl From<AuthError> for AppError
        ├── routes.rs            router(): chỉ là bảng path → handler
        ├── handlers.rs          mod register; pub(crate) use register::register;
        ├── handlers/
        │   └── register.rs
        ├── dto.rs
        ├── dto/
        │   └── register.rs      RegisterRequest, impl TryFrom<RegisterRequest> for Registration
        ├── model.rs             re-export phẳng: pub(crate) use password::Password; …
        ├── model/               kiểu nghiệp vụ đã kiểm tra (D16), không biết HTTP lẫn SQL
        │   ├── email_address.rs
        │   ├── password.rs
        │   ├── display_name.rs
        │   ├── registration.rs
        │   └── token_purpose.rs
        ├── db.rs                pub(crate) mod users; pub(crate) mod email_tokens;
        ├── db/                  mọi truy vấn sqlx của auth, mỗi bảng một file (D2)
        │   ├── users.rs         NewUser, RegisteredUser + insert_user_unless_email_exists, lock_user_by_email_hmac
        │   └── email_tokens.rs  NewEmailToken + revoke_email_tokens, insert_email_token
        ├── security.rs
        ├── security/            thuật toán của auth, không chạm DB
        │   ├── password_hash.rs hash_password (sau này verify_password), spawn_blocking
        │   └── token.rs         generate_token → (token, token_hash)
        ├── mail.rs
        ├── mail/                mỗi loại email một file: struct template askama + tiêu đề + render
        │   ├── verify_email.rs
        │   └── account_exists.rs
        ├── service.rs           mod register; mod email_token; pub(crate) use register::register;
        └── service/             logic nghiệp vụ, mỗi use case một file
            ├── email_token.rs   issue_verification_token (thu hồi cũ + tạo mới), pub(super)
            └── register.rs

templates/email/                 giữ nguyên; khi thêm email thì đặt cùng tên file với auth/mail/*.rs

tests/api/
├── main.rs                      mod helpers; mod health; mod auth;
├── helpers.rs                   pub use các item bên dưới
├── helpers/
│   ├── constants.rs             APP_URL, ENCRYPTION_KEY, HMAC_KEY, START_TIME
│   ├── app.rs                   TestApp, build_test_app
│   └── request.rs               TestResponse, get, post_json, post_raw
├── health.rs
├── auth.rs                      mod register; mod schema;
└── auth/
    ├── register.rs              (từ auth_register.rs)
    └── schema.rs                (từ auth_schema.rs)
```

`tests/api/database.rs` kiểm tra kết nối và migration, giữ ở gốc `tests/api/` vì chỉ có một file.

### Chiều phụ thuộc

```
app ──► features ──► http ──► shared
 │          │                   ▲
 │          ├──► infra ─────────┘
 └──► config ──► shared         features đọc config qua AppState
```

- `shared` không `use` module nội bộ nào. `http`, `infra` và `config` chỉ dùng `shared`. `features` dùng `http`, `infra`, `shared` và `app::AppState`.
- Ngoại lệ có chủ đích: `app` dựng router từ `features`, còn handler của `features` nhận `State<AppState>` từ `app`. Rust cho phép hai module trong cùng crate tham chiếu lẫn nhau, và realworld-axum-sqlx cũng đặt `ApiContext` cạnh router. Nếu muốn cắt hẳn vòng này thì chuyển `state.rs` sang `http/state.rs`, nhưng hiện chưa đáng làm.
- `infra::mailer::send_in_background` nhận `&TaskTracker` và `Arc<dyn Mailer>`, không nhận `&AppState`, để `infra` không phụ thuộc `app`. Service gọi `send_in_background(&state.background_tasks, state.mailer.clone(), email)`.
- Tính năng này không `use` file con của tính năng khác. Rust bắt buộc điều này: xem mục dưới.

## Visibility và public API

### Các quy tắc của Rust mà cấu trúc dựa vào

Đã chạy thử trên một crate mẫu với rustc 1.100, edition 2024:

| Quy tắc | Hệ quả cho Dreamday |
|---|---|
| Item không ghi gì là **private**: thấy được trong module khai báo nó và mọi module con cháu | Trong `auth.rs`, `mod db;` (private) nghĩa là chỉ `auth` và các con của nó (`service`, `handlers`…) dùng được `db`. Tính năng khác gọi `crate::features::auth::db` sẽ bị lỗi `E0603: module db is private` |
| Visibility thật của một item là **mức hẹp nhất dọc đường đi** từ gốc crate | Một `pub(crate) fn` trong `auth/db/users.rs` vẫn không ra khỏi `auth`, vì `mod db` là private. **Ranh giới tính năng nằm ở chữ `mod` không có `pub` trong `auth.rs`**, không phải ở từng hàm |
| `pub(super)` là "module cha và con cháu của cha" | Viết `pub(super)` trong `auth/constants.rs` thì toàn bộ `auth` thấy được. Nhưng viết `pub(super)` trong `auth/db/users.rs` thì chỉ `db` thấy được, còn `service` **không** thấy. File nằm sâu hai cấp trở lên phải dùng `pub(crate)` |
| `main.rs` và mỗi binary trong `tests/` là **crate khác**, chỉ thấy item `pub` đi được từ gốc thư viện | Thứ gì `main.rs` hoặc `tests/api/` dùng thì phải `pub` cả đường đi. Thứ khác giữ `pub(crate)` trở xuống |
| Lint `private_interfaces` (warn mặc định từ Rust 1.74, thay lỗi cứng E0446) báo khi item `pub` lộ một kiểu hẹp hơn nó | `pub fn build_router(state: AppState)` buộc `AppState` và kiểu của mọi field `pub` trong nó (`Config`, `dyn Clock`, `dyn Mailer`, `SecretKey`) cũng phải `pub` |
| Lint `unreachable_pub` (rustc, allow mặc định) báo `pub` trên item không đi được tới từ gốc crate | Bật lint này thì chữ `pub` chỉ còn nghĩa là "public API của crate"; bên trong dùng `pub(crate)` hoặc `pub(super)`. Tokio và rust-analyzer đều bật lint này |
| `dead_code` chỉ báo item không đi được ra ngoài crate | Để `features` và `http` là private ở `lib.rs` thì compiler báo được handler, dto, hàm db không ai dùng. Hiện tại `pub mod shared` làm lint này không bắt được gì trong `shared/` |
| Module và hàm cùng tên không xung đột vì nằm ở hai namespace khác nhau (type và value) | `handlers.rs` có `mod register;` cùng `pub(crate) use register::register;` là hợp lệ; `routes.rs` viết `post(handlers::register)`. Code hiện tại đã làm vậy trong `service/mod.rs` |

### Public API của crate (`lib.rs`)

Chỉ `main.rs` và `tests/api/` dùng thư viện này. Hai nơi đó cần: `app::run`, `app::build_router`, `AppState` và mọi kiểu trong field của nó, `Config`, `SecretKey`, `FakeClock`, `FakeMailer`, `Email`. Ngoài các item này, không gì khác được `pub`:

```rust
pub mod app;
pub mod config;
pub mod infra;
pub mod shared;

mod features;
mod http;
```

- `app.rs`: `mod router; mod middleware; …` là private; chỉ `pub use router::build_router; pub use state::AppState; pub async fn run(config: Config)`, cùng `pub mod telemetry` (hoặc `pub use telemetry::init as init_telemetry`).
- `infra.rs`: `pub mod clock; pub mod mailer; pub(crate) mod db;`. Trong `clock.rs`, các con là private và được re-export: `pub use system::SystemClock; pub use fake::FakeClock;`. Như vậy test viết `infra::clock::FakeClock`, không viết `infra::clock::fake::FakeClock`.
- `shared.rs`: `pub mod crypto; pub(crate) mod locale;`. `SecretKey` phải `pub` vì nằm trong `Config`. `encrypt`, `decrypt`, `hmac` để `pub(crate)`: tests không gọi chúng.
- `http` và `features` là private. `AppError`, `AppJson`, handler, dto đều là chi tiết bên trong. Đúng với D3: test tích hợp chỉ đi qua HTTP.

### Visibility bên trong một tính năng

Façade `features/auth.rs`:

```rust
mod constants;
mod db;
mod dto;
mod error;
mod handlers;
mod mail;
mod model;
mod routes;
mod security;
mod service;

pub(crate) use routes::router;
```

- **Mọi `mod` trong façade đều private.** Sau này tính năng khác cần dữ liệu của auth (ví dụ trips cần tên hiển thị), façade thêm đúng một dòng `pub(crate) use service::find_display_name;` hoặc extractor `pub(crate) use …::CurrentUser;`. Đây là cách compiler thực thi quy tắc "chỉ gọi hàm công khai trong service của module đó" trong `config.yaml`.
- **Item dùng chung giữa các file trong tính năng là `pub(crate)`.** Vì ranh giới đã nằm ở `mod` private của façade, `pub(crate)` không làm lộ item ra ngoài auth. Không dùng `pub` vì `unreachable_pub` sẽ báo; không dùng `pub(in crate::features::auth)` vì dài mà không thêm được bảo vệ nào.
- **`pub(super)` chỉ dùng khi item thật sự chỉ dành cho module cha:** `constants.rs` (con trực tiếp của `auth`), `service/email_token.rs` (chỉ use case trong `service` dùng).
- **Mặc định là private.** Hàm phụ trong một file (ví dụ `read_required` trong `config.rs`) và struct chỉ một hàm dùng (`ErrorBody`, `HealthBody`) không ghi `pub` gì cả.
- **Field của struct cũng có visibility.** Newtype `Password(String)` giữ field private và chỉ mở `as_str()`. Đó là điều làm `Password::parse` thành con đường duy nhất tạo ra giá trị hợp lệ (D16). Struct hàng DB (`NewUser`) và dto dùng field `pub(crate)` vì chỉ là dữ liệu.
- **`#[cfg(test)] mod tests` dùng `use super::*;`** nên thấy được item private của file. Không cần nâng visibility chỉ để unit test.

### Cách re-export trong thư mục: theo loại

| Loại thư mục | Cách khai báo trong file cha | Cách gọi |
|---|---|---|
| Chứa **kiểu** (`model`, `dto`) | Con private, re-export phẳng: `mod password; pub(crate) use password::Password;` | `model::Password`, không lặp `model::password::Password` (Rust API Guidelines, C-REEXPORT) |
| Chứa **hàm theo bảng** (`db`) | Con là `pub(crate) mod users;`, không re-export | `db::users::insert_user_unless_email_exists(…)`: tên bảng là ngữ cảnh khi đọc service |
| Chứa **use case** (`service`, `handlers`) | Con private, re-export hàm cùng tên: `mod register; pub(crate) use register::register;` | `service::register(…)`, `handlers::register` |
| Chứa **mỗi file một việc** (`mail`, `security`) | Con là `pub(crate) mod`, mỗi file một hàm động từ | `mail::verify_email::render(…)`, `security::token::generate()` |

Không dùng `pub use x::*` (glob re-export): khi thêm item mới, nó lộ ra mà không ai chủ động quyết định, và đọc code không biết item đến từ đâu.

### Lint cần thêm vào `Cargo.toml`

```toml
[lints.rust]
unsafe_code = "forbid"
unreachable_pub = "warn"

[lints.clippy]
dbg_macro = "deny"
todo = "deny"
unimplemented = "deny"
mod_module_files = "warn"
```

Không bật `clippy::redundant_pub_crate` (nhóm nursery): lint này đòi điều ngược lại với `unreachable_pub` cho item trong module private.

## Quy tắc đặt item: loại nào ở file nào

Áp dụng cho mọi module có thư mục con (`config`, `shared::crypto`, `features::auth`…). Chỉ tạo file khi đã có item để đặt vào (D2).

| Loại item | Nơi đặt | Visibility | Ví dụ |
|---|---|---|---|
| Hằng số nghiệp vụ (giá trị trong spec) và tham số vận hành (timeout, pool size, cổng mặc định, tên biến env) | `constants.rs` của module sở hữu | `pub(super)`, hoặc `pub(crate)` nếu module con cháu sâu hơn cần | `auth/constants.rs`: `PASSWORD_LENGTH`, `EMAIL_TOKEN_LIFETIME` |
| Hằng số định dạng nội bộ chỉ một file dùng | `const` private ở đầu file đó | private | `shared/crypto/cipher.rs`: `KEY_VERSION`, `NONCE_LENGTH` |
| Enum lỗi | `error.rs` của module | `pub(crate)`, hoặc `pub` nếu public API trả nó (`ConfigError`, `MailError`) | `auth/error.rs`: `AuthError`, `AuthFieldError` |
| Kiểu nghiệp vụ (newtype, enum nghiệp vụ, command) | `model/`, mỗi kiểu một file, `parse` và unit test cùng file | kiểu `pub(crate)`, field private | `model/password.rs`: `Password` |
| Kiểu request/response API | `dto/`, mỗi use case một file, kèm `TryFrom<…Request>` sang model | `pub(crate)` | `dto/register.rs` |
| Struct hàng DB và truy vấn | `db/`, mỗi bảng một file, struct ở đầu, hàm truy vấn bên dưới | `pub(crate)` | `db/users.rs`: `NewUser`, `insert_user_unless_email_exists` |
| Logic nghiệp vụ | `service/`, mỗi use case một file; phần nhiều use case dùng chung là file `pub(super)` cùng thư mục | `pub(crate)` cho use case | `service/register.rs`, `service/email_token.rs` |
| Handler axum | `handlers/`, mỗi use case một file, cùng tên với file trong `dto/` và `service/` | `pub(crate)` | `handlers/register.rs` |
| Bảng route | `routes.rs`, chỉ `Router::new().route(…)` | `router` là `pub(crate)` | `.route("/register", post(handlers::register))` |
| Thuật toán của tính năng (hash, sinh token) | `security/` của tính năng; nếu dùng chung nhiều tính năng thì `shared/crypto/` | `pub(crate)` | `security/password_hash.rs` |
| Nội dung email | `mail/`, mỗi email một file | `render` là `pub(crate)`, struct template private | `mail/verify_email.rs` |
| Trait + bản thật + bản giả của dịch vụ ngoài | `infra/<dịch vụ>.rs` (trait) + `infra/<dịch vụ>/<bản thật>.rs` + `fake.rs` | `pub` vì `AppState` và test cần | `infra/mailer/smtp.rs`, `infra/mailer/fake.rs` |

Lý do tách hai loại hằng số: Rust không cho một file thấy `const` private của file khác. Đưa `NONCE_LENGTH` sang `constants.rs` thì phải viết `pub(super)`, và mọi file khác trong `crypto` thấy được chi tiết định dạng mà chúng không cần biết. Hằng số nghiệp vụ thì ngược lại: chúng là "tham số của spec", nhiều file cùng dùng (`model`, `service`) và cần tìm ở một chỗ.

Ba quy ước đi kèm:

- **Tên file giống nhau theo use case.** `dto/register.rs`, `handlers/register.rs`, `service/register.rs`, `tests/api/auth/register.rs`. Mở một use case là biết ngay bốn file cần xem (giống cách rauthy ghép `api/users.rs` với `api_types/users.rs`).
- **Kiểu file module mới**: `auth.rs` cạnh `auth/`, không có `mod.rs`, được lint `clippy::mod_module_files` kiểm tra. Lợi ích thực tế: tab editor hiện `auth.rs`, `db.rs` thay vì năm tab cùng tên `mod.rs`.
- **Tiền tố path của route do `app/router.rs` quyết định.** `app/router.rs` gọi `.nest("/auth", features::auth::router())`, còn `auth/routes.rs` chỉ khai báo `"/register"`. Đổi tiền tố chỉ sửa một chỗ, và không cần hằng số cho path.

## Thay đổi chính, kèm ví dụ

### 1. Lỗi: mỗi module một enum, chỉ `http/error.rs` biết HTTP

Hiện tại `AppError` biết cả argon2, askama, sqlx và mã lỗi của auth. Đề xuất theo mẫu phổ biến "lỗi theo module, đổi sang lỗi HTTP ở biên".

`features/auth/error.rs`:

```rust
use crate::http::error::AppError;

#[derive(Debug, Clone, Copy, PartialEq, Eq, strum::IntoStaticStr)]
#[strum(serialize_all = "snake_case")]
pub(crate) enum AuthFieldError {
    EmailInvalid,
    DisplayNameLength,
    PasswordLength,
    PasswordMissingUppercase,
    PasswordMissingLowercase,
    PasswordMissingDigit,
    PasswordMissingSpecial,
}

#[derive(Debug, thiserror::Error)]
pub(crate) enum AuthError {
    #[error(transparent)]
    Database(#[from] sqlx::Error),
    #[error(transparent)]
    PasswordHash(#[from] argon2::password_hash::Error),
    #[error(transparent)]
    Template(#[from] askama::Error),
    #[error(transparent)]
    Join(#[from] tokio::task::JoinError),
}

impl From<AuthError> for AppError {
    fn from(error: AuthError) -> AppError {
        match error {
            AuthError::Database(_)
            | AuthError::PasswordHash(_)
            | AuthError::Template(_)
            | AuthError::Join(_) => AppError::Internal(Box::new(error)),
        }
    }
}
```

`match` liệt kê từng biến thể, không có nhánh `_ =>`. Khi login thêm `AuthError::InvalidCredentials`, code sẽ không biên dịch được cho tới khi ai đó quyết định biến thể này ra status nào. Nếu viết `AppError::Internal(Box::new(error))` cho mọi trường hợp như bản 2, sai mật khẩu sẽ âm thầm trả `500` (xem rủi ro 3).

`http/validation.rs`:

```rust
#[derive(Debug, Default, Serialize)]
#[serde(transparent)]
pub(crate) struct FieldErrors(BTreeMap<&'static str, Vec<&'static str>>);

impl FieldErrors {
    pub(crate) fn add(&mut self, field: &'static str, code: impl Into<&'static str>) { … }
    pub(crate) fn is_empty(&self) -> bool { … }
}
```

Được gì:

- `http` không còn biết auth có những mã lỗi nào. Trips thêm `TripFieldError` trong `features/trips/error.rs` mà không sửa file dùng chung.
- `#[derive(strum::IntoStaticStr)]` sinh sẵn `impl From<AuthFieldError> for &'static str` với tên dạng snake_case. Nhờ vậy vẫn không phải gõ chuỗi tay, giữ được lợi ích của D14. Đây là crate phổ biến; chọn bản mới nhất lúc làm.
- `impl From<AuthError> for AppError` hợp lệ với orphan rule vì cả hai kiểu đều thuộc crate này, và nó nằm trong `auth/error.rs`. Nhờ đó `http` không phải `use` gì từ `features`, đúng chiều phụ thuộc.
- Khi có login, `AuthError` thêm `InvalidCredentials`, `AccountLocked`, `TokenExpired`; `From<AuthError> for AppError` là chỗ duy nhất quyết định mỗi lỗi ra status và mã nào. Service trả `Result<_, AuthError>`, nên test service đọc được lý do thất bại cụ thể.
- `AppError` chỉ còn các biến thể HTTP chung (`NotFound`, `InvalidBody`, `PayloadTooLarge`, `RequestTimeout`, `Validation`, `Internal`) và `From<JsonRejection>`.
- Test hiện đang đọc `errors["email"]` thì đổi sang một accessor `FieldErrors::get(field)` hoặc so với `serde_json::json!`.

### 2. Hằng số: gom về `constants.rs`, kể cả tên biến env

`config/constants.rs`:

```rust
pub(super) const DEFAULT_PORT: u16 = 8000;
pub(super) const APP_PORT: &str = "APP_PORT";
pub(super) const DATABASE_URL: &str = "DATABASE_URL";
pub(super) const APP_URL: &str = "APP_URL";
pub(super) const SMTP_URL: &str = "SMTP_URL";
pub(super) const SMTP_FROM: &str = "SMTP_FROM";
pub(super) const DATA_ENCRYPTION_KEY: &str = "DATA_ENCRYPTION_KEY";
pub(super) const DATA_HMAC_KEY: &str = "DATA_HMAC_KEY";
```

Tên biến env xuất hiện ở `config.rs`, trong `ConfigError` và trong unit test của config. Hiện gõ sai một chuỗi thì compiler không bắt được. Unit test trong `config.rs` thấy các hằng `pub(super)` này qua `use super::*;`.

`features/auth/constants.rs`:

```rust
use std::ops::RangeInclusive;

use chrono::TimeDelta;

pub(super) const DISPLAY_NAME_LENGTH: RangeInclusive<usize> = 1..=50;
pub(super) const PASSWORD_LENGTH: RangeInclusive<usize> = 8..=128;
pub(super) const EMAIL_TOKEN_LIFETIME: TimeDelta = TimeDelta::minutes(15);
pub(super) const TOKEN_BYTES: usize = 32;
```

`pub(super)` ở đây là `auth` và mọi con cháu của nó (`model/password.rs`, `service/email_token.rs`), đủ cho mọi chỗ dùng mà không lộ ra tính năng khác. Các con số trong spec (8–128 ký tự, 15 phút…) nằm cùng một file, nên đối chiếu với `openspec/` chỉ cần mở một chỗ.

### 3. Model, dto, db tách thành ba loại

- `model/` chỉ chứa kiểu nghiệp vụ. `Registration` không còn biết `RegisterRequest`.
- `dto/register.rs` chứa `RegisterRequest` **và** `impl TryFrom<RegisterRequest> for Registration`. Chiều phụ thuộc là dto → model, đúng hướng: model không đổi khi API đổi tên field. Field của `Registration` để `pub(crate)` vì service cần destructure nó, còn field của newtype bên trong vẫn private.
- `NewUser`, `RegisteredUser`, `NewEmailToken` là hình dạng của hàng trong bảng, chuyển sang `db/users.rs` và `db/email_tokens.rs`, đặt trên các hàm truy vấn dùng chúng (giống `source/` + `impls/` của Lemmy nhưng gộp theo bảng).
- `auth/model.rs` hiện có khoảng 190 dòng test. Chia mỗi kiểu một file thì test của `Password` nằm trong `model/password.rs`, mỗi file còn dưới 150 dòng, không cần tách test ra file riêng.

### 4. Khởi động app gom vào `app`

`lib.rs` hiện chứa router, middleware, fallback và test của middleware; `main.rs` chứa dựng state, serve và bắt tín hiệu. Đề xuất gom vào `app` (giống `startup.rs` của zero2prod và `app.rs` của loco).

`main.rs`:

```rust
use dreamday_backend::app;
use dreamday_backend::config::Config;

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    app::telemetry::init();
    let config = Config::from_env().unwrap_or_else(|error| {
        eprintln!("configuration error: {error}");
        std::process::exit(1);
    });
    app::run(config).await
}
```

`app::run` dựng `SmtpMailer`, pool, `AppState`, rồi serve và chờ `TaskTracker`. Như vậy `main.rs` không cần `use` gì từ `infra`, và `SmtpMailer` có thể hạ xuống `pub(crate)` nếu test không dùng. `app/router.rs` giữ `pub fn build_router(state)` để `tests/api/helpers/app.rs` vẫn dựng router với state giả như hiện nay. Test của `convert_middleware_error` chuyển theo hàm sang `app/middleware.rs`.

`build_router` có thứ tự cố định: gom mọi router tính năng, gắn fallback, rồi gọi `middleware::apply(router)` một lần ở cuối, sau cùng là `.with_state(state)`. Thứ tự này quan trọng vì `.layer()` chỉ bọc những route đã thêm trước nó (xem rủi ro 1).

```rust
pub fn build_router(state: AppState) -> Router {
    let routes = Router::new()
        .merge(features::health::router())
        .nest("/auth", features::auth::router())
        .fallback(respond_not_found);
    middleware::apply(routes).with_state(state)
}
```

### 5. Dịch vụ ngoài: trait, bản thật, bản giả mỗi cái một file

`infra/mailer.rs` và `infra/clock.rs` chứa trait; bản thật (`smtp.rs`, `system.rs`) và bản giả (`fake.rs`) nằm trong thư mục cùng tên. `send_in_background` chuyển từ `auth/emails.rs` sang `infra/mailer.rs` với chữ ký không phụ thuộc `AppState`, vì profile, trips và lời mời cũng sẽ gửi mail nền. Khi thêm `Storage` (task 5.3) chỉ cần lặp lại khuôn này: `infra/storage.rs` + `infra/storage/{s3.rs, fake.rs, error.rs}`.

`FakeClock` và `FakeMailer` phải `pub` vì `tests/api/` là crate khác, và `#[cfg(test)]` của thư viện không áp dụng cho test tích hợp (D2 đã ghi). Tùy chọn: bọc `fake.rs` trong `#[cfg(feature = "test-support")]` và bật feature đó qua `[dev-dependencies] dreamday-backend = { path = ".", features = ["test-support"] }`, để binary production không chứa bản giả. Cách này hoạt động nhưng khó hiểu với người mới học Cargo; chỉ đáng làm khi số bản giả nhiều lên.

## Rủi ro khi làm sai và cách chặn

Lỗi biên dịch không đáng ngại, vì CI chạy `cargo clippy --all-targets -- -D warnings` nên mọi lint bật lên đều chặn merge. Mục này chỉ liệt kê những lỗi **compiler và test hiện tại không bắt được**, xếp theo mức nguy hiểm.

| # | Sai lầm | Hậu quả | Cách chặn |
|---|---|---|---|
| 1 | Thêm `.merge(…)` hoặc `.route(…)` **sau** dòng gắn layer khi router và middleware đã tách hai file | Route mới không có timeout và không có log request; app vẫn chạy bình thường, không lỗi nào | `build_router` theo thứ tự cố định, gắn middleware bằng một lệnh `middleware::apply` ở cuối; thêm test tích hợp: một route chậm (chỉ có trong test) trả `408 request_timeout` |
| 2 | Khi chuyển `main.rs` vào `app::run`, quên `background_tasks.close()` + `wait()`; hoặc gửi mail bằng `tokio::spawn` thay vì `TaskTracker` | Email đang gửi bị mất mỗi lần deploy hoặc restart; không test nào phát hiện | Thêm `{ path = "tokio::task::spawn", reason = "use infra::mailer::send_in_background or the TaskTracker in AppState" }` vào `disallowed-methods` của `clippy.toml`. Đã thử với clippy 1.100: lint bắt cả `tokio::spawn` lẫn `tokio::task::spawn`, không ảnh hưởng `TaskTracker::spawn` và `spawn_blocking`. `app::run` có unit test: task nền vẫn chạy xong sau khi tín hiệu tắt đến |
| 3 | `From<AuthError> for AppError` gói mọi biến thể vào `Internal` | Thêm `InvalidCredentials` mà quên map thì sai mật khẩu trả `500`, log báo lỗi nghiêm trọng | `match` liệt kê đủ biến thể, cấm `_ =>`; mỗi biến thể mới phải được xử lý thì mới biên dịch được |
| 4 | Đổi tên biến thể của `AuthFieldError` (ví dụ `EmailInvalid` → `InvalidEmail`) | Mã lỗi API đổi theo (`strum` và `serde` sinh chuỗi từ tên), frontend nhận mã lạ; compiler không báo | Chuyển test `field_error_codes_serialize_as_snake_case_strings` sang `AuthFieldError`, **không xóa**. Mỗi tính năng có enum mã lỗi thì có một test khóa chuỗi như vậy |
| 5 | Façade viết `pub(crate) mod db;` hoặc `pub(crate) use db::*;` | Mọi tính năng khác gọi thẳng SQL của auth; không lint nào báo vì đó là quyền đã cấp | Façade (`features/<x>.rs`) không có `pub(crate) mod` và không có glob re-export; mỗi dòng `pub(crate) use` cần lý do trong commit message. Review file façade như review public API |
| 6 | Di chuyển file đang dùng `pub(super)` lên nông hơn | Phạm vi item rộng ra mà không có cảnh báo nào | Chỉ dùng `pub(super)` ở con trực tiếp của module (`constants.rs`, file trong `service/`); còn lại dùng `pub(crate)` |
| 7 | Gõ sai tên field trong `FieldErrors::add("emial", …)` | Frontend không gắn được lỗi vào ô nhập | Test tích hợp hiện đã kiểm tra tên field cho mọi lỗi validate; giữ thói quen đó cho tính năng mới |

Những chỗ đã kiểm tra và **an toàn** khi di chuyển file:

- `sqlx::query!`: cache `.sqlx/` được khóa theo nội dung câu SQL, không theo vị trí file; CI có `cargo sqlx prepare --check`.
- `sqlx::migrate!()` và `#[template(path = …)]` của askama: đường dẫn tính từ thư mục gốc crate (`migrations/`, `templates/`).
- `.nest("/auth", …)`: router con không có fallback riêng sẽ dùng fallback 404 của router ngoài. Path trùng hoặc sai thì axum panic lúc dựng router, mà mọi test đều dựng router nên lỗi lộ ngay trong CI.
- Module trùng tên crate (module `hmac` và crate `hmac`, hoặc module `http` nếu sau này thêm crate `http` làm dependency trực tiếp) cho lỗi biên dịch `E0659`, không phải lỗi lúc chạy. Cách né là viết `::hmac::…` như code hiện tại.

Về cách làm: mỗi commit di chuyển chỉ dùng `git mv` và sửa đường dẫn `use`/`mod`, không sửa logic. Di chuyển kèm sửa nội dung thì git không nhận ra đổi tên: `git blame` mất lịch sử và diff khi review trông như viết lại toàn bộ.

## Bảng chuyển file

| Hiện tại | Đề xuất |
|---|---|
| `src/lib.rs` (router, middleware, fallback) | `app/router.rs`, `app/middleware.rs`, `app/constants.rs`; `lib.rs` chỉ còn khai báo module |
| `src/main.rs` (dựng state, serve, shutdown) | `app.rs` (`run`), `app/shutdown.rs`, `app/telemetry.rs` |
| `src/health.rs` | `features/health.rs` |
| `shared/state.rs` | `app/state.rs` |
| `shared/config.rs` | `config.rs`, `config/constants.rs`, `config/error.rs` |
| `shared/error.rs` | `http/error.rs` (`AppError`), `http/validation.rs` (`FieldErrors`), `features/auth/error.rs` (`AuthFieldError`, `From` của argon2/askama/JoinError) |
| `shared/extract.rs` | `http/extract/json.rs` |
| `shared/locale.rs` | `shared/locale.rs` (enum) + `http/extract/locale.rs` (extractor) |
| `shared/db.rs` | `infra/db.rs`, `infra/db/constants.rs` |
| `shared/clock.rs` | `infra/clock.rs` + `infra/clock/{system.rs, fake.rs}` |
| `shared/mailer.rs` | `infra/mailer.rs` + `infra/mailer/{error.rs, smtp.rs, fake.rs}` |
| `shared/crypto.rs` | `shared/crypto.rs` + `shared/crypto/{error.rs, key.rs, cipher.rs, hmac.rs}` |
| `shared/mod.rs`, `auth/mod.rs`, `auth/service/mod.rs` | `shared.rs`, `features/auth.rs`, `features/auth/service.rs` (kiểu file module mới) |
| `auth/routes.rs` | `features/auth/routes.rs` (bảng route) + `features/auth/handlers/register.rs` |
| `auth/dto.rs` | `features/auth/dto/register.rs` |
| `auth/model.rs` | `features/auth/model/*.rs`, `features/auth/constants.rs`, `features/auth/db/*.rs` (struct hàng), `features/auth/dto/register.rs` (`TryFrom`) |
| `auth/db.rs` | `features/auth/db/users.rs`, `features/auth/db/email_tokens.rs` |
| `auth/password.rs` | `features/auth/security/password_hash.rs` |
| `auth/token.rs` | `features/auth/security/token.rs` (`generate_token`) + `features/auth/service/email_token.rs` (`issue_verification_token`) |
| `auth/emails.rs` | `features/auth/mail/verify_email.rs`, `features/auth/mail/account_exists.rs`; `send_in_background` → `infra/mailer.rs` |
| `auth/service/register.rs` | `features/auth/service/register.rs` (đổi kiểu lỗi trả về thành `AuthError`) |
| `tests/api/helpers.rs` | `tests/api/helpers.rs` + `tests/api/helpers/{constants.rs, app.rs, request.rs}` |
| `tests/api/auth_register.rs`, `auth_schema.rs` | `tests/api/auth.rs` + `tests/api/auth/{register.rs, schema.rs}` |

## Những gì cố ý không đề xuất

- **Workspace nhiều crate** (crates.io, Lemmy, rauthy). Có lợi khi build chậm hoặc nhiều người cùng sửa; Dreamday chưa gặp cả hai. Ranh giới `mod` private ở trên đã cho compiler kiểm tra gần như những gì crate riêng kiểm tra. Sau này tách `infra` hay một tính năng thành crate thì `pub(crate)` đổi thành `pub` và di chuyển thư mục.
- **Struct repository + trait để mock.** D2 và D3 đã chọn hàm tự do nhận `&mut PgConnection` và test trên Postgres thật. Thư mục vẫn tên `db/`, không đổi thành `repository/`, để tên không gợi ý một pattern mà dự án không dùng.
- **Tầng `domain/` gom chung cả crate** (zero2prod). Hợp với app một tính năng; Dreamday sẽ có 7+ tính năng nên giữ `model/` trong từng tính năng.
- **`prelude` và `pub use x::*`.** Tiết kiệm vài dòng `use` nhưng làm mờ chỗ một item thật sự nằm và để lộ item mới mà không ai quyết định, đi ngược mục tiêu học Rust.
- **`pub(in crate::features::auth)`.** Chính xác hơn `pub(crate)` trên giấy, nhưng ranh giới đã được `mod` private của façade bảo đảm, nên chỉ làm code dài hơn.

## Checklist

Theo `openspec/config.yaml`, thay đổi cấu trúc khác D2 phải được ghi vào design trước khi code. Mỗi bước trong nhóm 2 nên là một commit riêng, chỉ di chuyển code, và `cargo clippy --all-targets` cùng `cargo test` phải sạch sau mỗi commit. Làm xong mục nào thì đánh `[x]` mục đó.

### 1. Cập nhật design (`openspec/changes/add-auth/design.md`)

- [ ] D2: thay cây thư mục bằng cấu trúc `app`, `config`, `http`, `infra`, `shared`, `features` và chiều phụ thuộc
- [ ] D2: thêm bảng "loại item nào ở file nào", gồm hai loại hằng số
- [ ] D2: cấu trúc đầy đủ áp dụng ngay từ đầu cho mọi tính năng; "chỉ tạo file khi đã có item" hiểu theo item, không theo kích thước file
- [ ] D2: thứ tự cố định trong `build_router` (gom router → fallback → `middleware::apply` → `with_state`) và quy tắc chỉ chạy task nền qua `TaskTracker`
- [ ] D2: thêm quy tắc visibility: public API của `lib.rs`, façade tính năng với `mod` private, `pub(crate)` cho item nội bộ, `pub(super)` khi chỉ cha dùng, field newtype private, cách re-export theo loại thư mục
- [ ] D2: kiểu file module mới (`x.rs` + `x/`) và các lint `unreachable_pub`, `clippy::mod_module_files`
- [ ] D2: router tính năng được `nest` ở `app/router.rs`, tính năng chỉ khai báo path tương đối
- [ ] D14: `FieldErrors` dùng chung chứa `&'static str`; mỗi tính năng có enum mã lỗi field riêng với `strum::IntoStaticStr`
- [ ] D14: mỗi tính năng có enum lỗi riêng (`AuthError`) và `From<…> for AppError` là chỗ duy nhất map sang HTTP
- [ ] D3: cấu trúc `tests/api/` theo tính năng, `helpers` tách `constants.rs`, `app.rs`, `request.rs`
- [ ] Thêm task refactor tương ứng vào `tasks.md`

### 2. Di chuyển code (mỗi dòng một commit, không đổi hành vi)

Mỗi commit dùng `git mv` và chỉ sửa `mod`/`use`, không sửa logic. Tạo đủ thư mục theo [cây thư mục](#cây-thư-mục) cho mọi item đang có.

- [ ] Đổi mọi `mod.rs` sang kiểu `x.rs` + `x/`, bật `clippy::mod_module_files`
- [ ] Tạo `app`: chuyển router, middleware, shutdown, state, telemetry ra khỏi `lib.rs` và `main.rs`
- [ ] Tạo `config` với `constants.rs` (tên biến env, `DEFAULT_PORT`) và `error.rs`
- [ ] Tạo `infra`: chuyển `db`, `clock`, `mailer`, tách trait / bản thật / bản giả / lỗi / hằng số
- [ ] Chuyển `send_in_background` sang `infra/mailer.rs`, nhận `&TaskTracker` và `Arc<dyn Mailer>` thay vì `&AppState`
- [ ] Tách `shared/crypto` thành `error.rs`, `key.rs`, `cipher.rs`, `hmac.rs`; hằng số định dạng giữ private trong `cipher.rs`
- [ ] Tạo `http`: `error.rs`, `extract/json.rs`, `extract/locale.rs`; giữ enum `Locale` ở `shared/locale.rs`
- [ ] Chuyển `health.rs` và `auth` vào `features`; `app/router.rs` dùng `.nest("/auth", …)`
- [ ] Tách `auth/model.rs` thành `model/*.rs`, `constants.rs`, struct hàng sang `db/*.rs`
- [ ] Chuyển `TryFrom<RegisterRequest> for Registration` sang `dto/register.rs`
- [ ] Tách `auth/db.rs` thành `db/users.rs` và `db/email_tokens.rs`
- [ ] Tách `auth/token.rs` thành `security/token.rs` và `service/email_token.rs`; `auth/password.rs` thành `security/password_hash.rs`
- [ ] Tách `auth/emails.rs` thành `mail/verify_email.rs` và `mail/account_exists.rs`
- [ ] Tách handler khỏi `routes.rs` sang `handlers/register.rs`
- [ ] Sắp xếp `tests/api/` theo tính năng và tách `helpers`

### 3. Chặn các rủi ro (làm trước hoặc cùng lúc với nhóm 2)

- [ ] Rủi ro 1: test đỏ trước, một route chậm chỉ có trong test trả `408 request_timeout` qua `build_router`; `build_router` gắn middleware bằng một lệnh `middleware::apply` ở cuối
- [ ] Rủi ro 2: thêm `tokio::task::spawn` vào `disallowed-methods` của `clippy.toml`; thêm test xác nhận task nền đã đăng ký vẫn chạy xong sau khi tín hiệu tắt đến
- [ ] Rủi ro 3: `From<AuthError> for AppError` dùng `match` đủ biến thể, không có `_ =>`
- [ ] Rủi ro 4: test khóa chuỗi mã lỗi được chuyển sang `AuthFieldError`, không bị xóa
- [ ] Rủi ro 5: façade `features/auth.rs` không có `pub(crate) mod` và glob re-export

### 4. Thu hẹp visibility

- [ ] `lib.rs`: `features` và `http` thành `mod` private; chỉ `app`, `config`, `infra`, `shared` là `pub`
- [ ] Bật `unreachable_pub = "warn"`, đổi mọi `pub` nội bộ mà lint báo sang `pub(crate)` hoặc `pub(super)`
- [ ] Sửa mọi cảnh báo `dead_code` lộ ra sau khi thu hẹp (xóa hoặc xác nhận item còn cần)
- [ ] Không có cảnh báo `private_interfaces` nào

### 5. Đổi kiểu lỗi (có test đỏ trước theo quy trình)

- [ ] Thêm `strum` (bản mới nhất), tạo `AuthFieldError` và `FieldErrors` trong `http/validation.rs`; test serialize mã lỗi chuyển theo
- [ ] Xóa `FieldErrorCode` khỏi phần dùng chung
- [ ] Tạo `AuthError`, service auth trả `Result<_, AuthError>`; bỏ `From<argon2…>`, `From<askama…>`, `From<JoinError>` khỏi `AppError`
- [ ] Xác nhận mọi test tích hợp trong `tests/api/auth/` vẫn xanh (body lỗi không đổi)

### 6. Tùy chọn, làm khi tiện

- [ ] Gate `fake.rs` bằng feature `test-support`
- [ ] Tách template email theo ngôn ngữ (`templates/email/vi/…`, `templates/email/en/…`) thay cho cờ `vi: bool`, và đưa tiêu đề email vào template
