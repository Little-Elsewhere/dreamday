# Design

## Context

Change này dựng tính năng trip đầu tiên trên khung của `add-auth` (D2 về cấu trúc backend, D10 về BFF, D12 về xử lý ảnh, D14 về mã lỗi, D16 về newtype). Chỉ ghi các quyết định không suy ra được từ spec.

## Decisions

### D1. Mô hình dữ liệu và ranh giới module
- Module `features/trips` sở hữu hai bảng `trips` và `trip_members`. Danh sách thành viên là một phần của quyền truy cập trip nên nằm cùng module; change `add-trip-members` thêm lời mời và các hàm thêm/xóa thành viên qua façade của `trips`.
- `trips`: `id uuid` (v7), `owner_id → users`, `name text`, `destination text NULL`, `description text NULL`, `start_date date`, `end_date date`, `default_timezone text`, `currency text` (3 chữ hoa), `visibility text CHECK IN ('private','public')`, `cover_key text NULL`, `created_at`, `updated_at`, `deleted_at timestamptz NULL`. Ràng buộc `CHECK (end_date >= start_date)` đặt cả ở DB.
- `trip_members`: `trip_id → trips`, `user_id → users`, `role text CHECK IN ('owner','member')`, `created_at`; khóa chính `(trip_id, user_id)`. Tạo trip chèn hàng `owner` trong cùng transaction. Change này chưa có cách nào thêm member; test chèn hàng `member` trực tiếp để phủ scenario của member.
- Không có cột mã hóa: nội dung trip để dạng rõ theo `config.yaml`, và trip không chứa thông tin cá nhân.
- Quyền được đọc trong một truy vấn: trip chưa xóa nối `trip_members` theo người gọi. Không có hàng → `404 not_found` (không phân biệt "không tồn tại", "private", "đã xóa"). Có hàng nhưng thao tác chỉ dành cho owner → `403` với `code` là `trip_owner_only`. Thao tác ghi khóa hàng `trips` bằng `FOR UPDATE`.
- Tác giả trong góc nhìn công khai lấy qua `profile::public_profile(state, user_id)` (façade của `profile`, gọi `auth::get_account`), để `trips` không đọc bảng `users`.

### D2. API
| Route | Quyền | Kết quả |
|---|---|---|
| `POST /trips` | đăng nhập | `201` + `Trip` |
| `GET /trips` | đăng nhập | `200` + `Trip[]` mà người gọi là thành viên, chưa xóa, `start_date` giảm dần |
| `GET /trips/deleted` | đăng nhập | `200` + `Trip[]` đã xóa mà người gọi là owner, `deleted_at` giảm dần |
| `GET /trips/{id}` | thành viên | `200` + `Trip` |
| `PUT /trips/{id}` | owner | `200` + `Trip`; body đủ các trường sửa được |
| `PUT /trips/{id}/visibility` | owner | `200` + `Trip`; body `{ "visibility": "public" }` |
| `DELETE /trips/{id}` | owner | `204` |
| `POST /trips/{id}/restore` | owner, trip đã xóa | `200` + `Trip` |
| `PUT /trips/{id}/cover` | owner | `200` + `Trip`; body là byte ảnh như `PUT /me/avatar` |
| `DELETE /trips/{id}/cover` | owner | `200` + `Trip` |
| `GET /public/trips/{id}` | không cần đăng nhập | `200` + `PublicTrip`; trip private hoặc đã xóa → `404` |

- `Trip`: `id`, `name`, `destination`, `description`, `start_date`, `end_date` (`YYYY-MM-DD`), `default_timezone`, `currency`, `visibility`, `role` (`owner`/`member`), `cover_url`, `created_at`, `updated_at`, và `deleted_at` (chỉ khác `null` trong thùng rác).
- `PublicTrip` là struct riêng: `id`, `name`, `destination`, `description`, `start_date`, `end_date`, `default_timezone`, `currency`, `cover_url`, `author` (`PublicProfile`: `display_name`, `avatar_url`).
- `GET /trips/{id}` trả `404` cho người không là thành viên kể cả khi trip public; trang web gọi tiếp `GET /public/trips/{id}` (D5). Như vậy API nội bộ chỉ có một dạng response và góc nhìn công khai chỉ có một đường vào.
- Mã lỗi trường: `name_length`, `destination_length`, `description_length`, `end_date_before_start`, `trip_too_long`, `timezone_invalid`, `currency_invalid`, `cover_unsupported_format`; ngày sai định dạng là `invalid_body`. Ảnh lớn hơn 5 MB là `413 payload_too_large`.
- Múi giờ kiểm tra bằng `chrono-tz` (`Tz::from_str`), tiền tệ bằng `iso_currency` (`Currency::from_code`); hai crate này cũng cho tên đầy đủ và số chữ số thập phân mà `add-trip-expenses` cần.

### D3. Ảnh bìa
- Xử lý như avatar (D12 của `add-auth`), nhưng không cắt: thu nhỏ giữ tỉ lệ về rộng tối đa 1600 px (`resize` khi rộng hơn, giữ nguyên khi nhỏ hơn), WebP lossy. Code giải mã và kiểm tra định dạng dùng chung với avatar được chuyển sang `shared/image.rs`.
- Key `covers/<uuid4>.webp`. Vị trí file là hàm của trạng thái trip: ở vùng công khai khi trip `public` và chưa xóa, ngược lại ở vùng riêng tư, cùng key. Ảnh bị thay/gỡ chuyển sang `archive/covers/<trip_id>/<key>` ở vùng riêng tư.
- `cover_url`: vùng công khai → `MEDIA_PUBLIC_URL/<key>`; vùng riêng tư → presigned GET có hạn 15 phút, cấp mỗi lần trả `Trip` cho thành viên. Presign ký bằng endpoint mà trình duyệt truy cập được (`S3_PUBLIC_ENDPOINT`), khác `S3_ENDPOINT` mà backend dùng trong Docker.
- Thứ tự giữa DB và file để không bao giờ lộ ảnh: khi trip rời khỏi trạng thái công khai (đổi sang private, xóa) thì chuyển file sang vùng riêng tư **trước** khi commit, lỗi thì rollback; khi trip trở thành công khai (đổi sang public, khôi phục trip public) thì commit trước rồi mới chuyển file, lỗi chỉ ghi log (ảnh tạm thời không hiện, không lộ). Upload ảnh mới ghi file vào đúng vùng trong lúc giữ khóa hàng trip.
- Trait `Storage` đổi sang dạng tổng quát: `put(area, key, bytes, content_type)`, `move_file(from_area, from_key, to_area, to_key)`, `presign_get(key, ttl)`, với `enum StorageArea { Public, Private }`; avatar dùng lại `put`/`move_file`.

### D4. Thùng rác
`DELETE` đặt `deleted_at`, `restore` đặt lại `NULL`; không đụng tới `trip_members` hay dữ liệu con. Trip đã xóa chỉ xuất hiện ở `GET /trips/deleted` của owner; mọi route khác coi nó như không tồn tại.

### D5. Frontend
- Một URL cho trip: `/{locale}/trips/{id}`. Trang gọi `GET /trips/{id}` khi có phiên; nếu `404` hoặc không có phiên thì gọi `GET /public/trips/{id}`; vẫn `404` thì `notFound()`. Đường dẫn này không nằm trong `PROTECTED_PREFIXES` (khách mở được link chia sẻ); `/trips`, `/trips/new`, `/trips/deleted`, `/trips/{id}/edit` vẫn cần đăng nhập.
- `generateMetadata` chỉ dùng `PublicTrip` (title, description, `og:image` là ảnh bìa công khai), nên trip private không bao giờ có metadata lộ nội dung; trang trip private đặt `robots: noindex`.
- Form tạo/sửa: ngày bằng `<input type="date">`; múi giờ là danh sách `Intl.supportedValuesOf('timeZone')`, mặc định múi giờ của trình duyệt; tiền tệ là danh sách `Intl.supportedValuesOf('currency')` hiển thị tên theo ngôn ngữ, mặc định `VND` ở `vi` và `USD` ở `en`. Zod kiểm tra cùng quy tắc với backend.
- Hiển thị khoảng ngày bằng `Intl.DateTimeFormat#formatRange` theo locale.

## Risks / Trade-offs
- Presigned URL hết hạn sau 15 phút: trang mở lâu sẽ mất ảnh bìa cho tới khi tải lại. Chấp nhận được với MVP.
- Chuyển file sau commit có thể thất bại, để ảnh bìa của trip public tạm thời không hiện; lỗi được ghi log để xử lý tay.
