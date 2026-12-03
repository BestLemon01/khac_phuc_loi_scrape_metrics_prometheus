# KHẮC PHỤC LỖI SCRAPE METRICS TRÊN PROMETHEUS DOCKER

## 1. Tại sao `localhost:8080` báo lỗi `Connection refused`?
Khi Prometheus chạy bên trong Docker container và Backend chạy trực tiếp trên máy chủ Host:
- `localhost` bên trong container Prometheus trỏ tới **chính container Prometheus đó**, không phải máy Host. Vì trong container Prometheus không có dịch vụ nào chạy ở port `8080`, Prometheus báo `State: DOWN` (`connection refused`).
- **Cách sửa:** Đổi target thành `host.docker.internal:8080` (kèm `extra_hosts: ["host.docker.internal:host-gateway"]` trên Linux) hoặc IP mạng nội bộ của máy Host.

## 2. Xử lý bẫy `metrics_path` cho Spring Boot
- Mặc định Prometheus tự gọi đường dẫn `/metrics`.
- Tuy nhiên, Spring Boot Actuator xuất dữ liệu Prometheus tại endpoint **`/actuator/prometheus`**.
- Do đó, bắt buộc phải bổ sung chỉ thị `metrics_path: '/actuator/prometheus'` trong `prometheus.yml`.
