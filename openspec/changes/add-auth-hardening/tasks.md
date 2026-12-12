# Tasks

Quy ước như `add-auth`: task "test đỏ" chỉ viết test (phải chạy và FAIL vì chưa có code), task ngay sau nó viết code cho tới khi các test đó xanh; mỗi cặp nằm chung một PR với hai commit (test trước, cài đặt sau). Tên test chứa ID scenario. Change này làm sau khi PR quên/đặt lại mật khẩu (task 4.10–4.11 của `add-auth`) đã merge.

## 1. Giới hạn phép băm mật khẩu (`user-auth` R17, `apps/backend`)

- [x] 1.1 Test đỏ: unit test `CpuLimiter` (chạy closure khi còn permit; trả `CpuBusy` sau `max_wait` khi hết permit; permit được trả khi closure chạy xong kể cả khi future gọi `run` đã bị hủy) và test tích hợp USER-AUTH-S50–S54, trong đó `TestApp` nhận semaphore do test tạo và test giữ hết permit để dựng trạng thái bận (D1); kiểm tra: các test chạy và FAIL
- [x] 1.2 Cài đặt `infra/cpu_limiter.rs`, field `cpu_limiter` trong `AppState`, `CPU_WAIT_TIMEOUT` trong `app/constants.rs`, `hash_password`/`verify_password` chạy qua limiter, `AuthError::ServerBusy` → `AppError::ServerBusy` (`503 server_busy`), trả lại lượt thử đăng nhập khi bận (D1, D2); kiểm tra: test của 1.1 xanh, mọi test cũ xanh, clippy sạch

## 2. Phản hồi trước khi tra tài khoản (`user-auth` R18, `apps/backend`)

- [ ] 2.1 Test đỏ USER-AUTH-S55–S57: pool ít connection bị test giữ hết, `POST /auth/forgot-password` và `/auth/resend-verification` phải trả `202` trong vòng 1 giây, sau khi trả connection và chờ task nền thì email đã được gửi; email sai định dạng vẫn `422` và không có task nền nào (D3); kiểm tra: các test chạy và FAIL
- [ ] 2.2 Cài đặt: handler lấy `now` rồi giao phần tra user, phát token và gửi email cho task nền qua `background_tasks`, lỗi trong task chỉ ghi log (D3); sửa test cũ đếm token ngay sau response để chờ task nền trước (`finish_background_tasks`); kiểm tra: test của 2.1 xanh, mọi test của `forgot_password.rs` và `resend_verification.rs` xanh

## Workflow follow-up

- Khi làm trang auth ở frontend (nhóm task 6 của `add-auth`), thêm key dịch `server_busy` cùng các mã lỗi khác.
- Archive change này sau khi `add-auth` đã archive, vì nó thêm requirement vào capability `user-auth` do `add-auth` tạo.
- Sau mỗi PR merge vào `apps/backend`, pin submodule ở repo gốc bằng một commit `chore: pin …` riêng.
