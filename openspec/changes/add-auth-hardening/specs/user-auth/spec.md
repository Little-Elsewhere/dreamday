# Spec Delta

## ADDED Requirements

### Requirement: USER-AUTH-R17 Giới hạn phép băm mật khẩu chạy đồng thời
Hệ thống MUST giới hạn số phép băm và kiểm tra mật khẩu chạy cùng lúc. Request phải chờ lượt quá thời gian cho phép MUST bị từ chối với lỗi `server_busy` và MUST NOT thay đổi gì: không tạo tài khoản, không tạo phiên, không dùng link, không tính là lần đăng nhập sai. Request không cần băm mật khẩu MUST được phục vụ bình thường trong lúc đó.

#### Scenario: USER-AUTH-S50 Đăng nhập khi các lượt băm đang bận
- **GIVEN** tài khoản đã xác thực `an@example.com` và mọi lượt băm đang bận lâu hơn thời gian chờ cho phép
- **WHEN** người dùng đăng nhập với đúng mật khẩu
- **THEN** hệ thống từ chối với lỗi `server_busy` và không tạo phiên
- **AND** lần thử đó không được tính là lần đăng nhập sai

#### Scenario: USER-AUTH-S51 Đăng ký khi các lượt băm đang bận
- **GIVEN** mọi lượt băm đang bận lâu hơn thời gian chờ cho phép
- **WHEN** khách đăng ký với dữ liệu hợp lệ
- **THEN** hệ thống từ chối với lỗi `server_busy`
- **AND** không tạo tài khoản, không gửi email

#### Scenario: USER-AUTH-S52 Đặt lại mật khẩu khi các lượt băm đang bận
- **GIVEN** link đặt lại còn hạn và mọi lượt băm đang bận lâu hơn thời gian chờ cho phép
- **WHEN** người dùng đặt mật khẩu mới hợp lệ
- **THEN** hệ thống từ chối với lỗi `server_busy` và mật khẩu không đổi
- **AND** link đó vẫn dùng được khi hệ thống hết bận

#### Scenario: USER-AUTH-S53 Request không cần băm vẫn được phục vụ
- **GIVEN** mọi lượt băm đang bận
- **WHEN** người dùng có phiên hợp lệ gọi API kiểm tra phiên
- **THEN** request được chấp nhận như bình thường

#### Scenario: USER-AUTH-S54 Có lượt trống trong thời gian chờ
- **GIVEN** mọi lượt băm đang bận
- **WHEN** người dùng đăng nhập với đúng mật khẩu và một lượt được trả lại trước khi hết thời gian chờ
- **THEN** đăng nhập thành công như USER-AUTH-S20

### Requirement: USER-AUTH-R18 Thời gian phản hồi không tiết lộ email có tài khoản
Phản hồi của yêu cầu quên mật khẩu và gửi lại email xác thực MUST được trả về sau khi chỉ kiểm tra định dạng email, trước khi hệ thống tra tài khoản, phát link hay gửi email, để thời gian phản hồi không phụ thuộc email có tài khoản hay không. Phần việc sau phản hồi MUST tuân theo USER-AUTH-R5 và USER-AUTH-R10.

#### Scenario: USER-AUTH-S55 Quên mật khẩu được phản hồi trước khi tra tài khoản
- **GIVEN** tài khoản `an@example.com` tồn tại và hệ thống tạm thời chưa tra được tài khoản
- **WHEN** khách yêu cầu đặt lại mật khẩu cho `an@example.com`
- **THEN** hệ thống phản hồi ngay giống hệt USER-AUTH-S32
- **AND** khi tra được tài khoản, hệ thống gửi email chứa link đặt lại tới `an@example.com`

#### Scenario: USER-AUTH-S56 Gửi lại xác thực được phản hồi trước khi tra tài khoản
- **GIVEN** tài khoản `an@example.com` chưa xác thực và hệ thống tạm thời chưa tra được tài khoản
- **WHEN** khách yêu cầu gửi lại email xác thực cho `an@example.com`
- **THEN** hệ thống phản hồi ngay giống hệt USER-AUTH-S17
- **AND** khi tra được tài khoản, hệ thống gửi email xác thực mới tới `an@example.com`

#### Scenario: USER-AUTH-S57 Email sai định dạng vẫn bị từ chối ngay
- **WHEN** khách yêu cầu đặt lại mật khẩu hoặc gửi lại xác thực với email `an@`
- **THEN** hệ thống từ chối và báo lỗi ở trường email như trước
- **AND** không có việc gì chạy sau phản hồi
