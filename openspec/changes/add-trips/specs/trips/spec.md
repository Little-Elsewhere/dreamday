# Spec Delta

## Purpose

Cho người dùng tạo không gian chung cho mỗi chuyến đi (trip) với thông tin cơ bản, ảnh bìa, chế độ riêng tư/công khai và góc nhìn công khai để chia sẻ.

## ADDED Requirements

### Requirement: TRIPS-R1 Tạo trip
Người dùng đã đăng nhập SHALL tạo trip với tên, điểm đến (tùy chọn), mô tả (tùy chọn), ngày bắt đầu, ngày kết thúc, múi giờ mặc định và loại tiền tệ. Người tạo MUST trở thành owner của trip. Trip mới MUST là `private`.

#### Scenario: TRIPS-S1 Tạo trip hợp lệ
- **GIVEN** người dùng đã đăng nhập
- **WHEN** họ tạo trip tên `Đà Lạt mùa hoa`, điểm đến `Đà Lạt`, từ `2027-01-10` đến `2027-01-14`, múi giờ `Asia/Ho_Chi_Minh`, tiền tệ `VND`
- **THEN** trip được tạo với đúng các thông tin đó, ở chế độ `private`
- **AND** người tạo là owner của trip và thấy trip trong danh sách trip của mình

#### Scenario: TRIPS-S2 Khách không tạo được trip
- **WHEN** khách chưa đăng nhập gửi yêu cầu tạo trip
- **THEN** hệ thống từ chối vì chưa đăng nhập và không có trip nào được tạo

### Requirement: TRIPS-R2 Kiểm tra thông tin trip
Tên MUST được bỏ khoảng trắng hai đầu và dài 1–100 ký tự. Điểm đến (sau khi bỏ khoảng trắng) MUST dài tối đa 100 ký tự và mô tả tối đa 2000 ký tự; chuỗi rỗng được lưu là không có. Ngày kết thúc MUST không trước ngày bắt đầu và trip MUST dài tối đa 365 ngày. Múi giờ MUST là tên múi giờ IANA hợp lệ. Tiền tệ MUST là mã ISO 4217 đang lưu hành. Mỗi trường sai MUST được báo lỗi trên chính trường đó.

#### Scenario: TRIPS-S3 Tên được bỏ khoảng trắng
- **WHEN** người dùng tạo trip tên `  Hội An  `
- **THEN** tên được lưu là `Hội An`

#### Scenario: TRIPS-S4 Tên rỗng hoặc quá dài
- **WHEN** người dùng tạo trip tên chỉ có khoảng trắng hoặc dài 101 ký tự
- **THEN** hệ thống từ chối và báo lỗi ở trường tên

#### Scenario: TRIPS-S5 Ngày kết thúc trước ngày bắt đầu
- **WHEN** người dùng tạo trip từ `2027-01-14` đến `2027-01-10`
- **THEN** hệ thống từ chối và báo lỗi ở trường ngày kết thúc

#### Scenario: TRIPS-S6 Trip quá dài
- **WHEN** người dùng tạo trip từ `2027-01-01` đến `2028-01-02`
- **THEN** hệ thống từ chối và báo lỗi ở trường ngày kết thúc

#### Scenario: TRIPS-S7 Múi giờ và tiền tệ không hợp lệ
- **WHEN** người dùng tạo trip với múi giờ `GMT+7` và tiền tệ `ABC`
- **THEN** hệ thống từ chối, báo lỗi ở trường múi giờ và ở trường tiền tệ

#### Scenario: TRIPS-S8 Điểm đến và mô tả quá dài
- **WHEN** người dùng tạo trip với điểm đến dài 101 ký tự và mô tả dài 2001 ký tự
- **THEN** hệ thống từ chối, báo lỗi ở trường điểm đến và ở trường mô tả

### Requirement: TRIPS-R3 Danh sách trip của tôi
Người dùng đã đăng nhập SHALL xem danh sách các trip chưa xóa mà họ là thành viên (owner hoặc member), kèm vai trò của họ trong từng trip, trip bắt đầu muộn hơn đứng trước. Danh sách MUST NOT chứa trip của người khác mà họ không là thành viên, kể cả trip public.

#### Scenario: TRIPS-S9 Chỉ thấy trip của mình
- **GIVEN** An là owner của trip A, member của trip B; Bình là owner của trip C (public)
- **WHEN** An mở danh sách trip của mình
- **THEN** An thấy A (owner) và B (member), không thấy C

#### Scenario: TRIPS-S10 Trip đã xóa không nằm trong danh sách
- **GIVEN** An đã xóa trip A
- **WHEN** An mở danh sách trip của mình
- **THEN** A không có trong danh sách

### Requirement: TRIPS-R4 Xem trip
Thành viên (owner, member) SHALL xem đầy đủ thông tin trip kèm vai trò của mình. Viewer (người không là thành viên, đã đăng nhập hay khách) SHALL xem trip `public` qua góc nhìn công khai (TRIPS-R9). Trip `private` hoặc đã xóa MUST trả về "không tìm thấy" cho mọi người không được xem, giống hệt trip không tồn tại.

#### Scenario: TRIPS-S11 Owner và member xem trip private
- **GIVEN** trip private có owner An và member Bình
- **WHEN** An hoặc Bình mở trip
- **THEN** họ thấy đầy đủ thông tin trip và vai trò của mình

#### Scenario: TRIPS-S12 Viewer không xem được trip private
- **GIVEN** trip private của An
- **WHEN** Chi (đã đăng nhập, không là thành viên) hoặc khách mở trip
- **THEN** hệ thống trả về không tìm thấy, giống như trip không tồn tại

#### Scenario: TRIPS-S13 Viewer xem trip public
- **GIVEN** trip public của An
- **WHEN** Chi (đã đăng nhập, không là thành viên) hoặc khách mở trip
- **THEN** cả hai thấy cùng góc nhìn công khai của trip

#### Scenario: TRIPS-S14 Trip đã xóa không xem được
- **GIVEN** trip public của An đã bị xóa
- **WHEN** Bình (member), Chi hoặc khách mở trip hoặc URL công khai của nó
- **THEN** hệ thống trả về không tìm thấy

### Requirement: TRIPS-R5 Sửa trip
Chỉ owner SHALL sửa tên, điểm đến, mô tả, ngày, múi giờ mặc định và tiền tệ của trip, theo cùng quy tắc kiểm tra như khi tạo (TRIPS-R2). Member MUST bị từ chối; viewer MUST nhận "không tìm thấy" như TRIPS-R4.

#### Scenario: TRIPS-S15 Owner sửa trip
- **WHEN** owner đổi tên trip thành `Đà Lạt tháng Giêng` và ngày kết thúc thành `2027-01-15`
- **THEN** trip được lưu với thông tin mới

#### Scenario: TRIPS-S16 Owner sửa với dữ liệu sai
- **WHEN** owner đổi tên trip thành chuỗi rỗng
- **THEN** hệ thống từ chối, báo lỗi ở trường tên và trip giữ nguyên

#### Scenario: TRIPS-S17 Member không sửa được trip
- **WHEN** member gửi yêu cầu sửa trip
- **THEN** hệ thống từ chối vì không có quyền và trip giữ nguyên

#### Scenario: TRIPS-S18 Viewer không sửa được trip
- **WHEN** người không là thành viên gửi yêu cầu sửa một trip public hoặc private
- **THEN** hệ thống trả về không tìm thấy và trip giữ nguyên

### Requirement: TRIPS-R6 Đổi chế độ hiển thị
Chỉ owner SHALL đổi trip giữa `private` và `public`. Đổi chế độ MUST NOT làm thay đổi nội dung trip.

#### Scenario: TRIPS-S19 Owner công khai trip
- **GIVEN** trip private
- **WHEN** owner đổi sang `public`
- **THEN** khách mở được góc nhìn công khai của trip

#### Scenario: TRIPS-S20 Owner đưa trip về private
- **GIVEN** trip public
- **WHEN** owner đổi sang `private`
- **THEN** khách và người không là thành viên mở trip thì nhận không tìm thấy

#### Scenario: TRIPS-S21 Member và viewer không đổi được chế độ
- **WHEN** member hoặc người không là thành viên gửi yêu cầu đổi chế độ hiển thị
- **THEN** member bị từ chối vì không có quyền, người không là thành viên nhận không tìm thấy, và chế độ giữ nguyên

### Requirement: TRIPS-R7 Xóa và khôi phục trip
Chỉ owner SHALL xóa trip. Xóa MUST là xóa mềm: trip vào thùng rác của owner, không ai truy cập được (TRIPS-R4), và dữ liệu con giữ nguyên. Owner SHALL xem thùng rác và khôi phục trip; trip khôi phục trở lại nguyên vẹn với cùng chế độ hiển thị và ảnh bìa như trước khi xóa. Không có cơ chế tự xóa vĩnh viễn.

#### Scenario: TRIPS-S22 Owner xóa trip
- **WHEN** owner xóa trip
- **THEN** trip biến khỏi danh sách trip của mọi thành viên và có trong thùng rác của owner

#### Scenario: TRIPS-S23 Owner khôi phục trip
- **GIVEN** trip public có ảnh bìa đã bị xóa
- **WHEN** owner khôi phục trip từ thùng rác
- **THEN** trip trở lại danh sách, vẫn public với cùng thông tin và ảnh bìa, và khách xem lại được

#### Scenario: TRIPS-S24 Member và viewer không xóa được trip
- **WHEN** member hoặc người không là thành viên gửi yêu cầu xóa trip
- **THEN** member bị từ chối vì không có quyền, người không là thành viên nhận không tìm thấy, và trip không bị xóa

#### Scenario: TRIPS-S25 Thùng rác chỉ của owner
- **GIVEN** An là owner của trip A đã xóa, Bình là member của A
- **WHEN** Bình mở thùng rác của mình hoặc gửi yêu cầu khôi phục A
- **THEN** thùng rác của Bình không có A, yêu cầu khôi phục nhận không tìm thấy và A vẫn ở trạng thái đã xóa

### Requirement: TRIPS-R8 Ảnh bìa
Chỉ owner SHALL upload, thay hoặc gỡ ảnh bìa của trip. Ảnh MUST là JPEG, PNG hoặc WebP, tối đa 5 MB, định dạng xác định từ nội dung file. Ảnh lưu MUST là WebP rộng tối đa 1600px, giữ tỉ lệ, đã xóa toàn bộ metadata.

#### Scenario: TRIPS-S26 Owner upload ảnh bìa
- **WHEN** owner upload ảnh JPEG 3000×2000 có chứa vị trí GPS
- **THEN** ảnh bìa là WebP 1600×1067 không còn metadata nào

#### Scenario: TRIPS-S27 Ảnh nhỏ giữ nguyên kích thước
- **WHEN** owner upload ảnh PNG 800×600
- **THEN** ảnh bìa là WebP 800×600

#### Scenario: TRIPS-S28 File quá lớn hoặc giả dạng ảnh
- **WHEN** owner upload ảnh 6 MB hoặc một file PDF đổi tên thành `cover.png`
- **THEN** hệ thống từ chối với thông báo tương ứng và giữ ảnh bìa cũ

#### Scenario: TRIPS-S32 Member và viewer không đổi được ảnh bìa
- **WHEN** member hoặc người không là thành viên gửi yêu cầu upload hoặc gỡ ảnh bìa
- **THEN** member bị từ chối vì không có quyền, người không là thành viên nhận không tìm thấy, và ảnh bìa giữ nguyên

### Requirement: TRIPS-R10 Phục vụ ảnh bìa
Khi trip public và chưa xóa, ảnh bìa MUST được phục vụ công khai qua URL không đoán được; ngược lại ảnh MUST chỉ xem được qua URL tạm thời có hạn ngắn, cấp cho thành viên sau khi kiểm tra quyền. Ảnh bị thay hoặc gỡ MUST không còn xem được qua URL cũ và được giữ lại (không xóa vĩnh viễn).

#### Scenario: TRIPS-S29 Ảnh bìa trip private
- **GIVEN** trip private có ảnh bìa
- **WHEN** thành viên mở trip
- **THEN** họ thấy ảnh bìa qua một URL tạm thời
- **AND** URL đó không còn mở được sau khi hết hạn
- **AND** ảnh không có ở vùng công khai

#### Scenario: TRIPS-S30 Ảnh bìa theo chế độ hiển thị
- **GIVEN** trip private có ảnh bìa
- **WHEN** owner đổi trip sang `public`
- **THEN** ảnh bìa xem được công khai qua URL không đoán được, không cần đăng nhập
- **WHEN** owner đổi trip về `private` hoặc xóa trip
- **THEN** URL công khai đó không còn mở được

#### Scenario: TRIPS-S31 Thay và gỡ ảnh bìa
- **GIVEN** trip public có ảnh bìa
- **WHEN** owner thay ảnh khác hoặc gỡ ảnh bìa
- **THEN** URL ảnh cũ không còn mở được và dữ liệu ảnh cũ vẫn được giữ lại

### Requirement: TRIPS-R9 Góc nhìn công khai
Góc nhìn công khai của trip MUST là một dạng dữ liệu riêng chỉ gồm: tên, điểm đến, mô tả, ngày bắt đầu, ngày kết thúc, múi giờ mặc định, tiền tệ, ảnh bìa và tác giả (tên hiển thị + avatar của owner). Nó MUST NOT chứa email, danh sách thành viên, lời mời hay vai trò. Trang công khai SHALL có URL ổn định xem được khi chưa đăng nhập, và metadata chia sẻ link gồm tiêu đề, mô tả và ảnh bìa.

#### Scenario: TRIPS-S33 Dữ liệu của góc nhìn công khai
- **GIVEN** trip public của An có ảnh bìa
- **WHEN** khách xem trip
- **THEN** dữ liệu trả về chỉ gồm các trường của góc nhìn công khai, với tác giả là tên hiển thị và avatar của An
- **AND** không có email của An hay của ai khác

#### Scenario: TRIPS-S34 Metadata khi chia sẻ link
- **GIVEN** trip public có ảnh bìa
- **WHEN** một dịch vụ chia sẻ link đọc trang công khai của trip
- **THEN** trang có tiêu đề là tên trip, mô tả của trip và ảnh bìa trong metadata chia sẻ

#### Scenario: TRIPS-S35 Thành viên mở trang công khai
- **GIVEN** trip public
- **WHEN** member của trip mở URL của trip
- **THEN** họ thấy trang trip đầy đủ của thành viên, không phải góc nhìn công khai
