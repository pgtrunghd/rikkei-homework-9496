# Bài 3 – Khám sức khỏe VPS với Node Exporter

Chạy Compose trên máy Linux cần giám sát. Node Exporter dùng các bind mount chỉ đọc sau để lấy số liệu của máy chủ. [Node Exporter](https://github.com/prometheus/node_exporter#docker)

| Đường dẫn trên host | Mục đích |
| --- | --- |
| `/proc` | Số liệu từ kernel, ví dụ CPU và RAM |
| `/sys` | Thông tin thiết bị và các số liệu mà kernel xuất qua sysfs |
| `/` | Truy cập điểm gắn hệ thống tập tin để đo dung lượng. `rslave` truyền các mount mới từ host vào container. |

Node Exporter mặc định phục vụ `/metrics` trên cổng **9110**. Nếu mở cổng này ra Internet mà thiếu xác thực, người ngoài có thể đọc thông tin về tài nguyên và cấu hình máy chủ. Bài làm dùng mạng host trên Linux để quan sát mạng của VPS, và cả hai dịch vụ chỉ lắng nghe trên loopback. Job `node` scrape `127.0.0.1:9110` vì hai container cùng dùng mạng của máy host.

## Chạy và kiểm tra trên Linux

```sh
docker compose up -d
curl -fsS http://127.0.0.1:9110/metrics | grep -E '^(node_cpu_seconds_total|node_memory_MemAvailable_bytes|node_filesystem_avail_bytes)' | head
curl -fsSG http://127.0.0.1:9090/api/v1/query --data-urlencode 'query=up{job="node"}'
```

Sau lần scrape đầu tiên, kết quả truy vấn phải có giá trị `1`. Trên VPS từ xa, dùng đường hầm SSH để mở dashboard nội bộ.

```sh
ssh -L 9090:127.0.0.1:9090 user@vps
```

Sau đó mở [Targets](http://localhost:9090/targets). Khi Docker chạy trong máy ảo Linux trên macOS, số liệu phản ánh máy ảo Docker.
