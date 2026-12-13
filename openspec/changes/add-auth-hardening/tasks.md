# Tasks

Quy ước như `add-auth`: task "test đỏ" chỉ viết test (phải chạy và FAIL vì chưa có code), task ngay sau nó viết code cho tới khi các test đó xanh; mỗi cặp nằm chung một PR với hai commit (test trước, cài đặt sau). Tên test chứa ID scenario. Change này làm sau khi PR quên/đặt lại mật khẩu (task 4.10–4.11 của `add-auth`) đã merge.

## 1. Giới hạn phép băm mật khẩu (`user-auth` R17, `apps/backend`)

- [x] 1.1 Test đỏ: unit test `CpuLimiter` (chạy closure khi còn permit; trả `CpuBusy` sau `max_wait` khi hết permit; permit được trả khi closure chạy xong kể cả khi future gọi `run` đã bị hủy) và test tích hợp USER-AUTH-S50–S54, trong đó `TestApp` nhận semaphore do test tạo và test giữ hết permit để dựng trạng thái bận (D1); kiểm tra: các test chạy và FAIL
- [x] 1.2 Cài đặt `infra/cpu_limiter.rs`, field `cpu_limiter` trong `AppState`, `CPU_WAIT_TIMEOUT` trong `app/constants.rs`, `hash_password`/`verify_password` chạy qua limiter, `AuthError::ServerBusy` → `AppError::ServerBusy` (`503 server_busy`), trả lại lượt thử đăng nhập khi bận (D1, D2); kiểm tra: test của 1.1 xanh, mọi test cũ xanh, clippy sạch

## 2. Phản hồi trước khi tra tài khoản (`user-auth` R18, `apps/backend`)

- [ ] 2.1 Test đỏ USER-AUTH-S55–S57: pool ít connection bị test giữ hết, `POST /auth/forgot-password` và `/auth/resend-verification` phải trả `202` trong vòng 1 giây, sau khi trả connection và chờ task nền thì email đã được gửi; email sai định dạng vẫn `422` và không có task nền nào (D3); kiểm tra: các test chạy và FAIL
- [ ] 2.2 Cài đặt: handler lấy `now` rồi giao phần tra user, phát token và gửi email cho task nền qua `background_tasks`, lỗi trong task chỉ ghi log (D3); sửa test cũ đếm token ngay sau response để chờ task nền trước (`finish_background_tasks`); kiểm tra: test của 2.1 xanh, mọi test của `forgot_password.rs` và `resend_verification.rs` xanh

## 3. Kiểm tra link đặt lại trước khi băm (`user-auth` R17, `apps/backend`)

- [ ] 3.1 Test đỏ USER-AUTH-S58: test giữ hết permit, `POST /auth/reset-password` với token không tồn tại, đã dùng và đã hết hạn trả `400 token_invalid`/`token_expired` chứ không phải `503` (D4); kiểm tra: các test chạy và FAIL
- [ ] 3.2 Cài đặt truy vấn tra link chỉ đọc trong `db/email_tokens.rs` và gọi nó trước `hash_password` trong `reset_password`, giữ `redeem_email_token` trong transaction (D4); kiểm tra: test của 3.1 xanh, mọi test của `reset_password.rs` xanh

## 4. Chỉ đếm lần sai mật khẩu (`user-auth` R19, `apps/backend`)

- [ ] 4.1 Test đỏ USER-AUTH-S59–S61: S59 lưu một `password_hash` hỏng cho tài khoản đã sai 4 lần; S60 hủy future của `login` trong lúc test giữ hết permit, rồi chờ task nền và đăng nhập đúng; S61 test db gọi `reserve_login_attempt` tới lượt 5 rồi `release_login_attempt` với ticket 4 (D5, D6); kiểm tra: các test chạy và FAIL
- [ ] 4.2 Cài đặt `LoginAttempt` với `count`/`settle` và `Drop` trả lại lượt qua `background_tasks`, `release_login_attempt` nhận `ticket`, sửa test S50 và test db `releasing_the_fifth_ticket_lifts_the_lock` cho chữ ký mới (D5, D6); kiểm tra: test của 4.1 xanh, mọi test của `login.rs` và `login_throttles.rs` xanh

## 5. Giới hạn email báo đã có tài khoản (`user-auth` R20, `apps/backend`)

- [ ] 5.1 Test đỏ: test db của `record_email_unless_recent` (lần đầu ghi và trả `true`; trong cooldown trả `false` và không ghi; hết cooldown ghi lại; khác `kind` hoặc khác người nhận không ảnh hưởng nhau) và test API USER-AUTH-S62, S63 với `FakeClock` tua 30 và 61 giây (D7); kiểm tra: các test chạy và FAIL
- [ ] 5.2 Cài đặt migration tạo bảng `email_log`, module `features/email_log` (`model/email_kind.rs`, `db/email_log.rs`, `service/record_email_unless_recent.rs`, façade chỉ re-export `EmailKind` và hàm service), gọi nó trong nhánh email đã xác thực của `register` (D7); kiểm tra: test của 5.1 xanh, mọi test của `register.rs` xanh, `cargo sqlx prepare` không đổi gì ngoài các truy vấn mới

## 6. Mật khẩu đăng nhập quá dài (`user-auth` R21, `apps/backend`)

- [ ] 6.1 Test đỏ USER-AUTH-S64: test giữ hết permit, mật khẩu 129 ký tự và mật khẩu 2 MB đều trả `401 invalid_credentials` chứ không phải `503`, bộ đếm không đổi; unit test mật khẩu 128 ký tự tiếng Việt dạng tách dấu vẫn qua (D8); kiểm tra: các test chạy và FAIL
- [ ] 6.2 Cài đặt `MAX_LOGIN_PASSWORD_BYTES` và kiểm tra độ dài trước `reserve_login_attempt` (D8); kiểm tra: test của 6.1 xanh, mọi test của `login.rs` xanh

## 7. Email có tên miền thường (`user-auth` R22, `apps/backend`)

- [ ] 7.1 Test đỏ USER-AUTH-S65, S66 ở API, cùng unit test `EmailAddress::parse` từ chối `an@[10.0.0.1]`, `an@[IPv6:::1]`, `"an"@example.com`, `"an nguyen"@example.com` (D9); kiểm tra: các test chạy và FAIL
- [ ] 7.2 Cài đặt hai điều kiện mới trong `EmailAddress::parse` (D9); kiểm tra: test của 7.1 xanh, mọi test cũ xanh

## Workflow follow-up

- Khi làm trang auth ở frontend (nhóm task 6 của `add-auth`), thêm key dịch `server_busy` cùng các mã lỗi khác.
- Archive change này sau khi `add-auth` đã archive, vì nó thêm requirement vào capability `user-auth` do `add-auth` tạo.
- Sau mỗi PR merge vào `apps/backend`, pin submodule ở repo gốc bằng một commit `chore: pin …` riêng.
