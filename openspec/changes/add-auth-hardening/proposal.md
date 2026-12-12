# Proposal

## Why

Phần auth của `add-auth` còn hai chỗ yếu mà review của task 4.10–4.11 tìm ra:

- Đăng ký, đăng nhập và đặt lại mật khẩu đều chạy argon2, một phép băm cố ý tốn CPU và bộ nhớ, và cả ba đều mở cho khách chưa đăng nhập. Chỉ cần gửi liên tục, kể cả với email không tồn tại hoặc token đặt lại bịa ra, kẻ tấn công đã chiếm được toàn bộ CPU của backend và làm chậm mọi request khác. Khóa đăng nhập theo email (USER-AUTH-R7) không chặn được việc này vì kẻ tấn công đổi email liên tục.
- Quên mật khẩu và gửi lại email xác thực trả phản hồi giống hệt nhau (USER-AUTH-R5, R10), nhưng với email có tài khoản thì server còn phát token, ghi database và render email trước khi trả lời. Đo thời gian phản hồi là biết email nào có tài khoản, điều mà hai requirement đó muốn che.

## What Changes

- Backend giới hạn số phép băm mật khẩu chạy cùng lúc. Request phải chờ lượt băm quá lâu bị từ chối với lỗi `server_busy` (`503`) thay vì xếp hàng vô hạn.
- Request bị từ chối vì quá tải không thay đổi gì: không tạo tài khoản, không tạo phiên, không dùng link, không tính là lần đăng nhập sai.
- Request không cần băm mật khẩu (ví dụ kiểm tra phiên) vẫn được phục vụ bình thường khi các lượt băm đang bận.
- Quên mật khẩu và gửi lại email xác thực trả phản hồi ngay sau khi kiểm tra định dạng email; việc tra tài khoản, phát link và gửi email diễn ra sau khi đã phản hồi, nên thời gian phản hồi không phụ thuộc email có tài khoản hay không.

## Capabilities

### New Capabilities
- (không có)

### Modified Capabilities
- `user-auth`: thêm requirement giới hạn phép băm mật khẩu chạy đồng thời (lỗi `server_busy`) và requirement thời gian phản hồi của quên mật khẩu, gửi lại xác thực không phụ thuộc email có tài khoản. Capability này đang được tạo trong change `add-auth` (chưa archive), nên change này phải archive sau `add-auth`.

## Impact

- `apps/backend`: một bộ giới hạn dùng chung trong `AppState`, được dùng ở mọi chỗ băm hoặc kiểm tra mật khẩu (đăng ký, đăng nhập, đặt lại mật khẩu; đổi mật khẩu ở task 4.13 của `add-auth` dùng lại khi được làm). Service quên mật khẩu và gửi lại xác thực chạy phần tra cứu và gửi email trong task nền.
- API: thêm mã lỗi `server_busy` (`503`) cho `POST /auth/register`, `/auth/login`, `/auth/reset-password`. `POST /auth/forgot-password` và `/auth/resend-verification` giữ nguyên hợp đồng (`202`, `422` khi email sai định dạng).
- `apps/frontend`: cần key dịch `server_busy` khi các trang auth được làm (nhóm task 6 của `add-auth`).

## Out of scope

- Rate limit theo IP (ở Nginx/CDN hoặc trong backend): ghi ở Risks của design, làm khi chuẩn bị lên production.
- Che chênh lệch thời gian của đăng ký: cả hai nhánh (email mới, email đã có) đều băm mật khẩu, phần chênh còn lại nhỏ so với argon2.
- Header `Retry-After` và cấu hình số lượt băm qua biến môi trường.
- Giới hạn các tác vụ tốn CPU khác (xử lý ảnh avatar của `add-auth` nhóm 5).

## Open questions

- (không còn)
