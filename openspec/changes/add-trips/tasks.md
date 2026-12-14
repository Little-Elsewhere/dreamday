# Tasks

Quy ước như `add-auth`: task "test đỏ" chỉ viết test (chạy và FAIL); task ngay sau viết code tới khi test xanh; mỗi cặp là một PR với hai commit. Tên test chứa ID scenario.

## 1. `trips` — backend

- [ ] 1.1 Migration `trips` và `trip_members` (D1); kiểm tra: `#[sqlx::test]` xác nhận DB chặn `end_date < start_date` và `visibility` ngoài hai giá trị
- [ ] 1.2 Test đỏ tạo trip và kiểm tra dữ liệu: TRIPS-S1–S8
- [ ] 1.3 Cài đặt module `trips` theo D2 của `add-auth`: newtype `TripName`, `Destination`, `TripDescription`, `TripDates`, `TimeZoneName`, `CurrencyCode`, `TryFrom<TripRequest> for TripDetails`, `POST /trips` tạo trip và hàng owner trong một transaction; kiểm tra: test của 1.2 xanh
- [ ] 1.4 Test đỏ danh sách, xem trip và góc nhìn công khai: TRIPS-S9–S14, S33
- [ ] 1.5 Cài đặt `GET /trips`, `GET /trips/{id}`, `GET /public/trips/{id}`, `PublicTrip`, `profile::public_profile` (D1, D2); kiểm tra: test của 1.4 xanh
- [ ] 1.6 Test đỏ sửa trip và đổi chế độ: TRIPS-S15–S21
- [ ] 1.7 Cài đặt `PUT /trips/{id}` và `PUT /trips/{id}/visibility`; kiểm tra: test của 1.6 xanh
- [ ] 1.8 Test đỏ xóa, thùng rác và khôi phục: TRIPS-S22, S24, S25
- [ ] 1.9 Cài đặt `DELETE /trips/{id}`, `GET /trips/deleted`, `POST /trips/{id}/restore` (D4); kiểm tra: test của 1.8 xanh
- [ ] 1.10 Đổi trait `Storage` sang `put`/`move_file`/`presign_get` với `StorageArea` (D3), thêm `S3_PUBLIC_ENDPOINT` vào config, các file `.env.example` của backend, `compose.yaml` và `README.md` ở repo gốc; avatar dùng API mới; kiểm tra: test tích hợp RustFS cho upload riêng tư, presign mở được rồi hết hạn, chuyển file hai chiều; test avatar vẫn xanh
- [ ] 1.11 Test đỏ ảnh bìa: TRIPS-S23, S26–S32
- [ ] 1.12 Cài đặt xử lý ảnh bìa (chuyển phần dùng chung với avatar sang `shared/image.rs`), `PUT/DELETE /trips/{id}/cover`, chuyển file theo chế độ hiển thị và thùng rác với thứ tự của D3; kiểm tra: test của 1.11 xanh

## 2. `trips` — frontend

- [ ] 2.1 Test đỏ Vitest: schema form trip (TRIPS-S3–S8) và hàm chọn route công khai cho `/trips/{id}` (D5)
- [ ] 2.2 Cài đặt schema zod, mặc định múi giờ/tiền tệ và sửa `routes.ts` (D5); kiểm tra: test của 2.1 xanh
- [ ] 2.3 Test đỏ Playwright tạo, danh sách và xem trip: TRIPS-S1, S4, S9, S11
- [ ] 2.4 Cài đặt trang danh sách, trang tạo trip, trang trip cho thành viên; kiểm tra: test của 2.3 xanh trên cả 3 viewport
- [ ] 2.5 Test đỏ Playwright sửa trip, đổi chế độ, trang công khai và metadata: TRIPS-S12, S13, S15, S16, S19, S20, S33, S34
- [ ] 2.6 Cài đặt trang sửa trip, công tắc chế độ hiển thị, trang công khai với `generateMetadata` (D5); kiểm tra: test của 2.5 xanh
- [ ] 2.7 Test đỏ Playwright xóa, thùng rác, khôi phục: TRIPS-S22, S23
- [ ] 2.8 Cài đặt nút xóa có xác nhận, trang thùng rác và khôi phục; kiểm tra: test của 2.7 xanh
- [ ] 2.9 Test đỏ Playwright ảnh bìa: TRIPS-S26, S28, S29, S31
- [ ] 2.10 Cài đặt form ảnh bìa và hiển thị ảnh bìa ở danh sách, trang trip, trang công khai; kiểm tra: test của 2.9 xanh

## 3. Kiểm tra tích hợp

- [ ] 3.1 Chạy toàn bộ test backend, Vitest và Playwright trên stack Compose; kiểm tra: tất cả xanh và mọi scenario TRIPS-S1–S35 có ít nhất một test mang ID của nó

## Workflow follow-up

- Sau mỗi PR merge vào submodule, pin submodule ở repo gốc bằng một commit `chore: pin …` riêng.
- Khi mọi task xong, archive change bằng `/opsx:archive add-trips`.
