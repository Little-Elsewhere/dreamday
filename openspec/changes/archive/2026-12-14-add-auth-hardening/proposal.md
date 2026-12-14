# Proposal

## Why

Phần auth của `add-auth` còn hai chỗ yếu mà review của task 4.10–4.11 tìm ra:

- Đăng ký, đăng nhập và đặt lại mật khẩu đều chạy argon2, một phép băm cố ý tốn CPU và bộ nhớ, và cả ba đều mở cho khách chưa đăng nhập. Chỉ cần gửi liên tục, kể cả với email không tồn tại hoặc token đặt lại bịa ra, kẻ tấn công đã chiếm được toàn bộ CPU của backend và làm chậm mọi request khác. Khóa đăng nhập theo email (USER-AUTH-R7) không chặn được việc này vì kẻ tấn công đổi email liên tục.
- Quên mật khẩu và gửi lại email xác thực trả phản hồi giống hệt nhau (USER-AUTH-R5, R10), nhưng với email có tài khoản thì server còn phát token, ghi database và render email trước khi trả lời. Đo thời gian phản hồi là biết email nào có tài khoản, điều mà hai requirement đó muốn che.

Review toàn bộ backend sau task 1 của change này tìm thêm năm chỗ yếu cùng loại:

- Đặt lại mật khẩu băm mật khẩu mới trước khi kiểm tra link, nên một link bịa ra vẫn chiếm một lượt băm và làm hết lượt cho người dùng thật.
- Lần đăng nhập kết thúc vì lỗi hệ thống hoặc client ngắt kết nối vẫn bị tính là lần sai, nên người dùng mạng chập chờn nhập đúng mật khẩu vẫn có thể bị khóa (trái USER-AUTH-R7). Ngoài ra, một lượt được trả lại có thể gỡ khóa mà lượt khác vừa báo cho người dùng.
- Đăng ký lặp lại bằng email đã xác thực gửi email "đã có tài khoản" mỗi lần, không giới hạn, nên có thể spam hộp thư nạn nhân.
- Đăng nhập nhận mật khẩu dài tới 2 MB và vẫn chuẩn hóa, băm toàn bộ.
- Email có tên miền là địa chỉ IP (`an@[10.0.0.1]`) được chấp nhận, nên server có thể bị dùng để gửi mail tới địa chỉ nội bộ.

## What Changes

- Backend giới hạn số phép băm mật khẩu chạy cùng lúc. Request phải chờ lượt băm quá lâu bị từ chối với lỗi `server_busy` (`503`) thay vì xếp hàng vô hạn.
- Request bị từ chối vì quá tải không thay đổi gì: không tạo tài khoản, không tạo phiên, không dùng link, không tính là lần đăng nhập sai.
- Request không cần băm mật khẩu (ví dụ kiểm tra phiên) vẫn được phục vụ bình thường khi các lượt băm đang bận.
- Quên mật khẩu và gửi lại email xác thực trả phản hồi ngay sau khi kiểm tra định dạng email; việc tra tài khoản, phát link và gửi email diễn ra sau khi đã phản hồi, nên thời gian phản hồi không phụ thuộc email có tài khoản hay không.

- Đặt lại mật khẩu kiểm tra link trước khi băm; link không dùng được bị từ chối mà không chiếm lượt băm.
- Chỉ lần đăng nhập sai mật khẩu mới được tính; khóa đã báo cho người dùng không bị lượt khác gỡ.
- Email báo đã có tài khoản gửi tối đa một lần mỗi 60 giây cho mỗi tài khoản.
- Mật khẩu đăng nhập dài hơn 128 ký tự bị từ chối như sai mật khẩu, không băm và không đếm.
- Email có tên miền là địa chỉ IP hoặc phần tên trong dấu nháy bị coi là sai định dạng.

## Capabilities

### New Capabilities
- (không có)

### Modified Capabilities
- `user-auth`: thêm requirement giới hạn phép băm mật khẩu chạy đồng thời (lỗi `server_busy`) và requirement thời gian phản hồi của quên mật khẩu, gửi lại xác thực không phụ thuộc email có tài khoản; thêm R19–R22 (chỉ đếm lần sai mật khẩu, giới hạn email đã có tài khoản, mật khẩu đăng nhập quá dài, email có tên miền thường). Capability này đang được tạo trong change `add-auth` (chưa archive), nên change này phải archive sau `add-auth`.

## Impact

- `apps/backend`: một bộ giới hạn dùng chung trong `AppState`, được dùng ở mọi chỗ băm hoặc kiểm tra mật khẩu (đăng ký, đăng nhập, đặt lại mật khẩu; đổi mật khẩu ở task 4.13 của `add-auth` dùng lại khi được làm). Service quên mật khẩu và gửi lại xác thực chạy phần tra cứu và gửi email trong task nền.
- `apps/backend`: module mới `features/email_log` sở hữu bảng `email_log`, ghi mọi email đã giao cho mailer theo người nhận (HMAC) và loại email, dùng chung cho mọi tính năng gửi email. Change này chỉ ghi email báo đã có tài khoản (D7).
- API: thêm mã lỗi `server_busy` (`503`) cho `POST /auth/register`, `/auth/login`, `/auth/reset-password`. `POST /auth/forgot-password` và `/auth/resend-verification` giữ nguyên hợp đồng (`202`, `422` khi email sai định dạng).
- `apps/frontend`: cần key dịch `server_busy` khi các trang auth được làm (nhóm task 6 của `add-auth`).

## Out of scope

- Rate limit theo IP (ở Nginx/CDN hoặc trong backend): ghi ở Risks của design, làm khi chuẩn bị lên production.
- Che chênh lệch thời gian của đăng ký: cả hai nhánh (email mới, email đã có) đều băm mật khẩu, phần chênh còn lại nhỏ so với argon2.
- Header `Retry-After` và cấu hình số lượt băm qua biến môi trường.
- Giới hạn các tác vụ tốn CPU khác (xử lý ảnh avatar của `add-auth` nhóm 5).

- Giới hạn body nhỏ hơn 2 MB riêng cho route auth: USER-AUTH-S49 đã quy định 2 MB, và D8 đã chặn phần tốn kém.
- Bỏ chuyển chữ thường phần tên của email: USER-AUTH-R1 quy định chuẩn hóa cả email; đổi khi có người dùng thật cần.
- Ghi email xác thực, đặt lại mật khẩu (và lời mời trip của `add-trip-members`) vào `email_log` và chuyển cooldown của chúng sang bảng này: hiện vẫn tính theo `email_tokens`, chưa cần đổi.
- Pool database, mức log và thời gian chờ khi tắt server: thuộc change `harden-backend-runtime`.

## Open questions

- (không còn)
