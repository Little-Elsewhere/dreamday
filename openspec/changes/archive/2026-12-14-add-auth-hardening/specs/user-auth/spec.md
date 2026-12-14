# Spec Delta

## ADDED Requirements

### Requirement: USER-AUTH-R17 Giới hạn phép băm mật khẩu chạy đồng thời
Hệ thống MUST giới hạn số phép băm và kiểm tra mật khẩu chạy cùng lúc. Request phải chờ lượt quá thời gian cho phép MUST bị từ chối với lỗi `server_busy` và MUST NOT thay đổi gì: không tạo tài khoản, không tạo phiên, không dùng link, không tính là lần đăng nhập sai. Request không cần băm mật khẩu MUST được phục vụ bình thường trong lúc đó. Đặt lại mật khẩu MUST kiểm tra link trước khi băm, để link không dùng được bị từ chối mà không chiếm lượt băm.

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

#### Scenario: USER-AUTH-S58 Link đặt lại không dùng được bị từ chối mà không băm
- **GIVEN** mọi lượt băm đang bận
- **WHEN** khách đặt mật khẩu mới hợp lệ với một link không tồn tại, đã dùng hoặc đã hết hạn
- **THEN** hệ thống từ chối ngay với lỗi link không hợp lệ hoặc hết hạn như USER-AUTH-S38, không phải `server_busy`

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

### Requirement: USER-AUTH-R19 Chỉ lần sai mật khẩu mới được tính
Một lần đăng nhập MUST chỉ được tính là lần sai theo USER-AUTH-R7 khi hệ thống đã kiểm tra xong và mật khẩu sai hoặc email không có tài khoản. Lần đăng nhập kết thúc vì lý do khác (lỗi hệ thống, quá tải, client ngắt kết nối, hết thời gian xử lý request) MUST NOT được tính. Khi hệ thống đã báo tạm khóa cho một email, email đó MUST bị khóa đủ thời gian của USER-AUTH-R7.

#### Scenario: USER-AUTH-S59 Lỗi hệ thống khi kiểm tra mật khẩu không tính là lần sai
- **GIVEN** `an@example.com` đã đăng nhập sai 4 lần liên tiếp
- **WHEN** người dùng đăng nhập và hệ thống gặp lỗi khi kiểm tra mật khẩu
- **THEN** hệ thống báo lỗi hệ thống và không tạo phiên
- **AND** email đó không bị khóa, bộ đếm vẫn là 4 lần sai

#### Scenario: USER-AUTH-S60 Client ngắt kết nối giữa lúc kiểm tra không tính là lần sai
- **GIVEN** tài khoản đã xác thực `an@example.com` đã đăng nhập sai 4 lần liên tiếp
- **WHEN** người dùng đăng nhập với đúng mật khẩu và request bị hủy trước khi hệ thống kiểm tra xong
- **THEN** email đó không bị khóa
- **AND** lần đăng nhập tiếp theo với đúng mật khẩu thành công như USER-AUTH-S20

#### Scenario: USER-AUTH-S61 Lượt bị trả lại không gỡ khóa đã báo
- **GIVEN** `an@example.com` đã đăng nhập sai 3 lần liên tiếp
- **WHEN** hai lần đăng nhập vào email đó chạy cùng lúc, một lần bị từ chối với `server_busy` và một lần sai mật khẩu được báo tạm khóa
- **THEN** email đó bị khóa đăng nhập 30 phút kể từ lần báo tạm khóa

### Requirement: USER-AUTH-R20 Giới hạn email báo đã có tài khoản
Email cho biết đã có tài khoản (USER-AUTH-S3) MUST được gửi tối đa một lần mỗi 60 giây cho mỗi tài khoản. Đăng ký lặp lại trong khoảng đó MUST nhận phản hồi giống hệt USER-AUTH-S1 nhưng không gửi thêm email.

#### Scenario: USER-AUTH-S62 Đăng ký lặp lại quá nhanh bằng email đã xác thực
- **GIVEN** `an@example.com` đã có tài khoản đã xác thực và vừa nhận email báo đã có tài khoản 30 giây trước
- **WHEN** khách đăng ký lại với `an@example.com`
- **THEN** hệ thống hiển thị cùng màn hình như USER-AUTH-S1
- **AND** không gửi thêm email nào tới `an@example.com`

#### Scenario: USER-AUTH-S63 Đăng ký lại sau 60 giây bằng email đã xác thực
- **GIVEN** `an@example.com` đã có tài khoản đã xác thực và nhận email báo đã có tài khoản 61 giây trước
- **WHEN** khách đăng ký lại với `an@example.com`
- **THEN** hệ thống gửi lại email báo đã có tài khoản như USER-AUTH-S3

### Requirement: USER-AUTH-R21 Mật khẩu đăng nhập quá dài
Đăng nhập với mật khẩu dài hơn độ dài tối đa của USER-AUTH-R3 (128 ký tự) MUST bị từ chối với cùng thông báo như USER-AUTH-S21, MUST NOT băm mật khẩu và MUST NOT được tính là lần đăng nhập sai, vì mật khẩu như vậy không thể đúng.

#### Scenario: USER-AUTH-S64 Đăng nhập với mật khẩu quá dài
- **GIVEN** tài khoản đã xác thực `an@example.com` và mọi lượt băm đang bận
- **WHEN** khách đăng nhập vào `an@example.com` với mật khẩu 129 ký tự
- **THEN** hệ thống từ chối ngay với cùng thông báo như USER-AUTH-S21, không phải `server_busy`
- **AND** bộ đếm lần sai của email đó không đổi

### Requirement: USER-AUTH-R22 Email phải có tên miền thường
Mọi nơi nhận email (đăng ký, đăng nhập, gửi lại xác thực, quên mật khẩu) MUST coi là sai định dạng một email có tên miền dạng địa chỉ IP hoặc có phần tên nằm trong dấu nháy kép.

#### Scenario: USER-AUTH-S65 Email có tên miền là địa chỉ IP
- **WHEN** khách đăng ký với email `an@[10.0.0.1]`
- **THEN** hệ thống từ chối và báo lỗi định dạng ở trường email như USER-AUTH-S12
- **AND** không tạo tài khoản, không gửi email

#### Scenario: USER-AUTH-S66 Email có phần tên trong dấu nháy
- **WHEN** khách yêu cầu đặt lại mật khẩu với email `"an nguyen"@example.com`
- **THEN** hệ thống từ chối và báo lỗi định dạng ở trường email như USER-AUTH-S57
