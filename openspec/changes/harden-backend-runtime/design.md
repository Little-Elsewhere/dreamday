# Design

## Context

- `infra/db.rs` tạo pool với `MAX_CONNECTIONS = 5` và `acquire_timeout` mặc định của sqlx (30 giây). `TimeoutLayer` của router cũng là 30 giây và trả `408 request_timeout`.
- `AuthError::Database(sqlx::Error)` hiện thành `500 internal_error` với mọi lỗi sqlx, kể cả `PoolTimedOut`.
- `app/shutdown.rs::drain` đóng `TaskTracker` rồi `wait()` không giới hạn. Docker gửi `SIGKILL` sau 10 giây kể từ `SIGTERM`.

## Goals / Non-Goals

**Goals:**
- Pool cạn được báo ngay bằng `503 server_busy`, không giữ request tới timeout chung.
- Bật được log chi tiết bằng `RUST_LOG` mà không sửa code.
- Process luôn tự thoát trước khi Docker kill, và để lại log khi bỏ task nền.

**Non-Goals:**
- Tối ưu số connection hay truy vấn.

## Decisions

### D1. `DB_ACQUIRE_TIMEOUT` và `PoolTimedOut` thành `server_busy`
`infra/db/constants.rs` thêm `DB_ACQUIRE_TIMEOUT = 3 giây`, truyền vào `PgPoolOptions::acquire_timeout`. Ánh xạ lỗi đổi `sqlx::Error::PoolTimedOut` thành `AppError::ServerBusy` ở một chỗ: `impl From<sqlx::Error> for AppError` trong `http/error.rs`, và `AuthError::Database` gọi qua đó thay vì tự trả lỗi nội bộ. Mọi feature sau này dùng lại mà không phải nhớ.
- 3 giây ngắn hơn `CPU_WAIT_TIMEOUT` (5 giây) và nhiều lần ngắn hơn timeout request, nhưng đủ cho truy vấn bình thường trả connection.
- Test tạo pool 1 connection với `acquire_timeout` vài chục mili giây (`#[sqlx::test]` nhận `PgPoolOptions`), giữ connection đó và gọi một endpoint cần database.
- Thay vì: tăng `MAX_CONNECTIONS` → chỉ dời điểm cạn, không đổi cách báo lỗi.

### D2. `EnvFilter` đọc `RUST_LOG`
Bật feature `env-filter` của `tracing-subscriber`; `telemetry::init` dựng `EnvFilter::try_from_default_env()` và dùng `EnvFilter::new("info")` khi biến không có hoặc sai cú pháp. `.env.example` ghi `RUST_LOG=info`.

### D3. `drain` có giới hạn thời gian
`app/constants.rs` thêm `SHUTDOWN_DRAIN_TIMEOUT = 8 giây` (dưới 10 giây của Docker, còn chỗ cho việc đóng pool). `drain` bọc `background_tasks.wait()` trong `tokio::time::timeout`; hết giờ thì ghi log `warn` kèm `background_tasks.len()` rồi trả về để process thoát.
- Thay vì: tăng `stop_grace_period` của compose → SMTP treo vẫn kéo dài vô hạn, và phải chỉnh ở mọi nơi deploy.

## Risks / Trade-offs

- [Lúc tải đột biến, request nhận `503` sớm hơn trước thay vì chờ được connection sau 3–30 giây] → Đúng mục tiêu: client biết thử lại; frontend đã cần key dịch `server_busy` từ `add-auth-hardening`.
- [Email còn trong task nền lúc hết 8 giây bị mất] → Có log `warn` với số task; người dùng bấm gửi lại như D8 của `add-auth`.
