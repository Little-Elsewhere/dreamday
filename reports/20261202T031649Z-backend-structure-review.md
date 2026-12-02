# Đánh giá cấu trúc và code backend

- Thời điểm: 2026-12-02T03:16:49Z
- Phạm vi: `apps/backend` tại commit `faedc96` (src, tests, migrations, CI), đối chiếu với D2, D8, D14, D16 trong `openspec/changes/add-auth/design.md`

## Kết luận

**Khung tổng thể không có vấn đề.** Cách chia một crate, mỗi tính năng một thư mục và phần dùng chung trong `shared/` giống các dự án axum/sqlx tham khảo được nhiều nhất: `zero2prod` của Luca Palmieri và `realworld-axum-sqlx` của chính nhóm làm sqlx. Các dự án lớn chia theo tầng (`controllers/`, `models/`) như crates.io, hoặc tách workspace nhiều crate như Lemmy. Cả hai cách đó đều chỉ đáng làm khi có nhiều người và build chậm. Hiện tại chưa gặp cả hai vấn đề này, nên không cần đập bỏ khung.

**Chỗ lộn xộn nằm gọn trong `src/auth/service.rs`.** Mới có một endpoint mà file này đã làm sáu việc: kiểm tra dữ liệu đầu vào, hash mật khẩu, sinh token, viết SQL, render template email, rồi gửi mail chạy nền. Theo `tasks.md`, auth còn 9 use case nữa (xác thực email, gửi lại, đăng nhập, khóa, phiên, đăng xuất, quên/đặt lại/đổi mật khẩu). Giữ quy tắc "mỗi tính năng đúng 5 file" của D2 thì file này sẽ dài 1500–2000 dòng. Thứ khó mở rộng là quy tắc 5 file đó, chứ không phải khung thư mục.

## Cấu trúc đề xuất

Giữ nguyên khung, chỉ chia nhỏ bên trong từng tính năng:

```
src/
├── main.rs              khởi động + graceful shutdown
├── lib.rs               build_router + middleware (TraceLayer, timeout)
├── health.rs
├── shared/
│   ├── error.rs         AppError, FieldErrorCode (enum, theo D14)
│   ├── extract.rs       AppJson: lỗi JSON trả về đúng dạng D14
│   ├── locale.rs        Locale là extractor (chuyển từ auth/model.rs ra đây)
│   └── clock, config, crypto, db, mailer, state  (giữ nguyên)
└── auth/
    ├── mod.rs, routes.rs, dto.rs
    ├── model.rs         newtype EmailAddress/Password/DisplayName + TryFrom (D16)
    ├── password.rs      hash/verify trong spawn_blocking, hash giả cho D7
    ├── token.rs         sinh token, phát/dùng/thu hồi email_tokens
    ├── emails.rs        template askama + tiêu đề → Email (hàm thuần, dễ unit test)
    └── service/         mỗi use case một file
        ├── register.rs
        ├── verify_email.rs
        └── login.rs …
```

Cấu trúc này vẫn đúng tinh thần D2: không thêm tầng repository chỉ để chuyển tiếp, SQL vẫn nằm cạnh logic. Khác biệt là mỗi file chỉ làm một việc. `password.rs`, `token.rs` và `emails.rs` không phải tầng trung gian, vì login, reset và resend sẽ dùng lại chúng.

## Các vấn đề trong code, xếp theo mức nghiêm trọng

1. **Hai người đăng ký cùng một email cùng lúc thì trả 500** (`src/auth/service.rs:52-74`). Cả hai request đều `SELECT` thấy chưa có ai, rồi cùng `INSERT`. Request thứ hai vi phạm ràng buộc UNIQUE và rơi vào `Internal`. Nên dùng `INSERT … ON CONFLICT (email_hmac) DO NOTHING RETURNING id`, và bọc việc tạo user cùng token vào một transaction. Nếu không, insert token lỗi sẽ để lại một user không có token.
2. **Lỗi JSON không đúng dạng D14.** `Json<RegisterRequest>` của axum tự trả lỗi dạng chữ thường: thiếu field thì 422 kèm text, sai cú pháp thì 400, thiếu content-type thì 415. Frontend sẽ nhận một 422 không có `code`. Các test hiện tại chưa phủ trường hợp này. Cách sửa chuẩn là ví dụ `customize-extractor-error` của axum: tạo `#[derive(FromRequest)] #[from_request(via(Json), rejection(AppError))] struct AppJson<T>`.
3. **Code đang lệch spec.** D16 yêu cầu newtype `EmailAddress`/`Password`/`DisplayName` và `TryFrom<RegisterRequest>`, D14 yêu cầu enum `FieldErrorCode`. Code vẫn dùng `String` và `&'static str` (`FieldErrors = BTreeMap<&str, Vec<&str>>`), nên gõ sai một mã lỗi thì compiler không bắt được. Task 4.3 cũng chưa được tick dù đã commit. Riêng việc làm theo D16 đã đưa được khoảng 60 dòng kiểm tra ra khỏi service.
4. **`AppError::Internal(String)` làm mất lỗi gốc.** Đoạn `.map_err(|e| AppError::Internal(e.to_string()))` lặp lại 5 lần. Nên đổi thành `Internal(#[source] Box<dyn Error + Send + Sync>)` và thêm `From` cho `MailError`, `askama::Error`, `JoinError`; khi đó chỉ còn `?`.
5. **Gửi mail bằng SMTP đồng bộ trong `spawn_blocking`, theo kiểu gửi rồi bỏ mặc.** Mỗi email chiếm một luồng blocking, và khi tắt server thì email đang gửi bị mất (chưa có `with_graceful_shutdown`). Lettre có sẵn `AsyncSmtpTransport<Tokio1Executor>`, và D8 cũng ghi là `tokio::spawn`. Đổi sang async thì trait `Mailer` cần `async-trait`, hoặc trả về `Pin<Box<dyn Future>>`, vì `async fn` trong trait chưa dùng được với `dyn`.
6. **Chưa có middleware nào.** Gần như mọi dự án tham khảo đều có `tower-http` `TraceLayer` để log request, cùng `TimeoutLayer`. Hiện tại request lỗi không để lại log nào ngoài `Internal`.
7. **`Config` derive `Debug` trong khi chứa `smtp_url` và `database_url` có mật khẩu.** Chỉ cần `tracing::debug!(?config)` là lộ mật khẩu. Nên bọc hai field này giống `SecretKey`.
8. **`Locale` đặt trong `auth/model.rs`** nhưng profile, trips và lời mời đều sẽ cần. Nên chuyển sang `shared/` và implement `FromRequestParts`, để handler nhận thẳng `locale: Locale` thay vì `HeaderMap`.

## Nên làm thêm khi tiện

- **Test:** mỗi file trong `tests/` bị biên dịch thành một binary riêng, nên thời gian build tăng theo số file. zero2prod gom tất cả vào `tests/api/main.rs` với các `mod`.
- **Dựng app:** `main.rs` và `tests/common` đang tự lắp `AppState` hai lần. Nên gom vào một chỗ (kiểu `Application::build` của zero2prod), và cho test một hàm tạo `Config` mặc định. Như vậy thêm một biến env sẽ không làm hỏng mọi test.
- **Lint:** thêm `[lints]` vào `Cargo.toml` (`unsafe_code = "forbid"` và một vài lint clippy chọn lọc).

## Checklist

Theo `openspec/config.yaml`, mọi thay đổi khác với D2 phải được ghi vào design trước khi code, nên làm theo thứ tự các nhóm dưới đây. Làm xong mục nào thì đánh `[x]` mục đó.

### 1. Cập nhật design (`openspec/changes/add-auth/design.md`)

- [x] D2: mọi truy vấn sqlx nằm trong `db.rs` của tính năng (hàm nhận `&mut PgConnection`), transaction do `service.rs` mở, email gửi sau commit
- [x] D2: nới quy tắc 5 file; cho phép thêm file theo trách nhiệm (`password.rs`, `token.rs`, `emails.rs`) và thư mục `service/` theo use case
- [x] D2: thêm `shared/extract.rs` (`AppJson`), D14: `invalid_body` và scenario USER-AUTH-S48
- [x] D2: thêm `shared/locale.rs` (`Locale` là extractor)
- [x] D2: thêm middleware `tower-http` (`TraceLayer`, `TimeoutLayer`) và graceful shutdown
- [x] D8: mailer async (`AsyncSmtpTransport<Tokio1Executor>`), chọn `async-trait` hay `Pin<Box<dyn Future>>`
- [x] D14: `AppError::Internal` giữ lỗi gốc thay vì `String`
- [x] Cập nhật `tasks.md` cho các task refactor mới (4.14–4.19)

### 2. Refactor đăng ký (task 4.3)

- [x] Test đỏ: hai request đăng ký cùng email song song đều trả `202` (vấn đề 1)
- [x] Test đỏ: JSON sai cú pháp, thiếu field, thiếu content-type trả lỗi dạng D14 (vấn đề 2)
- [x] `FieldErrorCode` enum trong `shared/error.rs`, thay `&'static str` (vấn đề 3)
- [x] Newtype `EmailAddress`, `Password`, `DisplayName` với `parse` và unit test trong `auth/model.rs` (vấn đề 3)
- [x] `TryFrom<RegisterRequest> for Registration` gom lỗi mọi field (vấn đề 3)
- [x] `AppError::Internal(#[source] Box<dyn Error + Send + Sync>)` và `From` cho `sqlx::Error`, `askama::Error`, `argon2::password_hash::Error`, `JoinError` (vấn đề 4)
- [x] `AppJson` extractor, handler dùng `AppJson` thay `Json` (vấn đề 2)
- [x] Chuyển `Locale` sang `shared/locale.rs` và implement `FromRequestParts` (vấn đề 8)
- [x] Tách `auth/password.rs`, `auth/token.rs`, `auth/emails.rs`
- [x] Chuyển `auth/service.rs` thành `auth/service/register.rs`
- [x] `INSERT … ON CONFLICT (email_hmac) DO NOTHING` (vấn đề 1)
- [x] Transaction cho user + token, email gửi sau commit (vấn đề 1)
- [x] Tách mọi truy vấn auth vào `auth/db.rs`
- [x] Render email trước commit, chỉ gửi sau commit (review: tránh 500 khi đã lưu)
- [x] Body quá 2 MB trả `413 payload_too_large` (USER-AUTH-S49)
- [x] Đăng ký lại email chưa xác thực thu hồi token `verify_email` cũ, khóa hàng user bằng `FOR UPDATE` (USER-AUTH-R4)
- [x] `is_valid_email` dùng `lettre::Address` và yêu cầu domain có dấu chấm, kèm unit test
- [x] Tick task 4.3 trong `tasks.md` khi mọi test xanh

### 3. Hạ tầng chạy app (PR riêng)

- [x] `Mailer` async với `AsyncSmtpTransport`, gửi bằng `tokio::spawn` (vấn đề 5)
- [x] `axum::serve(...).with_graceful_shutdown(...)` (vấn đề 5)
- [x] `TraceLayer` và `TimeoutLayer` của `tower-http` (vấn đề 6)
- [x] Bọc `smtp_url` và `database_url` trong `Config` để `Debug` không lộ mật khẩu (vấn đề 7)

### 4. Nên làm thêm khi tiện

- [x] Gom `tests/*.rs` vào `tests/api/main.rs`
- [x] ~~Gom việc dựng `AppState` của `main.rs` và `tests/common` vào một chỗ~~: bỏ qua có chủ đích. Hai chỗ khác nhau ở mọi field (bản thật và bản giả), gom lại không bớt được gì; thêm field vào `Config` thì cả hai báo lỗi biên dịch, đó là điều mong muốn. Phần dựng app giả đã nằm một chỗ trong `tests/api/helpers.rs`
- [x] Thêm `[lints]` vào `Cargo.toml`
