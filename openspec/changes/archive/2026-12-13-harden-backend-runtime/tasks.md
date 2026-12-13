# Tasks

Quy ước như `add-auth-hardening`: task "test đỏ" chỉ viết test (phải chạy và FAIL vì chưa có code), task ngay sau nó viết code cho tới khi test xanh; mỗi cặp nằm chung một PR với hai commit (test trước, cài đặt sau). Change này không có capability nên test được đặt tên theo hành vi.

## 1. Pool cạn trả `server_busy` (`apps/backend`)

- [x] 1.1 Test đỏ: pool 1 connection, `acquire_timeout` ngắn, test giữ connection rồi gọi `GET /auth/session` với một token bất kỳ thì nhận `503 server_busy` trước timeout của request; unit test `AppError::from(sqlx::Error::PoolTimedOut)` là `503` (D1); kiểm tra: các test chạy và FAIL
- [x] 1.2 Cài đặt `DB_ACQUIRE_TIMEOUT`, `impl From<sqlx::Error> for AppError`, `AuthError::Database` đi qua đó, đổi test `a_database_error_becomes_internal_error` sang một lỗi sqlx khác (D1); kiểm tra: test của 1.1 xanh, mọi test cũ xanh, clippy sạch

## 2. Giới hạn thời gian chờ task nền khi tắt (`apps/backend`)

- [x] 2.1 Test đỏ: `#[tokio::test(start_paused = true)]` với một task nền ngủ 60 giây, `drain` trả về sau `SHUTDOWN_DRAIN_TIMEOUT`; test cũ `drain_waits_for_background_tasks_to_finish` vẫn giữ (D3); kiểm tra: test chạy và FAIL
- [x] 2.2 Cài đặt `SHUTDOWN_DRAIN_TIMEOUT` và timeout trong `drain`, log `warn` số task còn dở (D3); kiểm tra: test của 2.1 xanh, mọi test của `shutdown.rs` xanh

## 3. `RUST_LOG` điều khiển mức log (`apps/backend`)

- [x] 3.1 Bật feature `env-filter` bằng `cargo add tracing-subscriber --features env-filter`, `telemetry::init` dùng `EnvFilter` mặc định `info`, thêm `RUST_LOG=info` vào `.env.example`, `docker/dev/.env.example`, `docker/prod/.env.example` và README của backend (D2); kiểm tra: chạy backend với `RUST_LOG=debug` thấy log `debug` của `TraceLayer` khi gọi một request, không đặt biến thì chỉ thấy `info`

## Workflow follow-up

- Sau mỗi PR merge vào `apps/backend`, pin submodule ở repo gốc bằng một commit `chore: pin …` riêng.
