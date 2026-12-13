# Proposal

## Why

Review toàn bộ backend tìm ra ba chỗ yếu khi vận hành, không thuộc tính năng nào:

- Pool database chỉ có 5 connection và chờ lấy connection tối đa 30 giây, bằng timeout của request. Khi pool cạn, request chờ hết 30 giây rồi nhận `408 request_timeout`, thay vì được báo ngay là server đang bận.
- Biến môi trường `RUST_LOG` không có tác dụng vì thiếu feature `env-filter` của `tracing-subscriber`, nên log luôn ở mức `info` và không bật được log `debug` khi cần điều tra.
- Khi tắt server, backend chờ các task gửi email không giới hạn thời gian. SMTP chậm làm việc tắt kéo quá 10 giây của Docker, process bị `SIGKILL` và email chưa gửi mất mà không có log.

## What Changes

- Request không lấy được connection database trong vài giây bị từ chối với `503 server_busy`, cùng mã lỗi quá tải của `add-auth-hardening`.
- `RUST_LOG` điều khiển mức log, mặc định `info`.
- Việc chờ task nền khi tắt server có giới hạn thời gian; hết giờ thì ghi log số task còn dở rồi thoát.

## Capabilities

### New Capabilities
- (không có; change này chỉ đổi cách backend vận hành, không đổi hành vi sản phẩm)

### Modified Capabilities
- (không có)

## Impact

- `apps/backend`: `infra/db.rs` (thời gian chờ connection), ánh xạ lỗi sang `AppError`, `app/telemetry.rs`, `app/shutdown.rs`, `Cargo.toml` (feature `env-filter`).
- API: mọi endpoint dùng database có thể trả `503 server_busy` khi pool cạn.
- Env: thêm `RUST_LOG` vào `.env.example`, `docker/dev/.env.example`, `docker/prod/.env.example` của backend và `README.md`.
- Change này dùng `AppError::ServerBusy` do task 1 của `add-auth-hardening` tạo (đã merge).

## Out of scope

- Cấu hình số connection của pool qua biến môi trường: giữ hằng số cho tới khi có số liệu tải thật.
- Header `Retry-After`.
- Hàng đợi email bền để không mất email khi tắt server: vẫn theo D8 của `add-auth`.
- Đặt timeout riêng cho SMTP trong `lettre`.

## Open questions

- (không còn)
