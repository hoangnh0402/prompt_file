# NGỮ CẢNH
Dựa trên cấu trúc đã tạo ở bước trước. Bây giờ chúng ta sẽ xây dựng hạ tầng và bộ giả lập dữ liệu (Edge Layer).

# NHIỆM VỤ 2: HẠ TẦNG & SIMULATOR

## Bước 2.1: Cấu hình Docker Compose
Viết file `docker-compose.yml` ở thư mục gốc để chạy các service sau:
1.  `mongodb`: Sử dụng image mongo mới nhất, port 27017.
2.  `redis`: Sử dụng image redis alpine, port 6379.
3.  `rabbitmq`: Sử dụng image rabbitmq:management (để có giao diện web quản lý), port 5672 và 15672.
4.  Mount volume cho các DB để dữ liệu không bị mất khi restart.

## Bước 2.2: Viết Edge Simulator (Python)
Trong thư mục `/edge-simulator`, hãy viết script `simulator.py`:
1.  Kết nối tới RabbitMQ.
2.  Giả lập sinh dữ liệu ngẫu nhiên từ 3 nguồn sau:
    * **Sensor (IoT):** `{ "source": "sensor", "id": "ss-01", "type": "temp", "val": <random 20-100>, "ts": <timestamp> }`
    * **Camera AI:** `{ "source": "camera", "id": "cam-01", "detect": "fire", "confidence": 0.95, "ts": <timestamp> }` (Lưu ý: thỉnh thoảng random ra chữ "fire" hoặc "accident" để test dữ liệu Nóng).
    * **User Log:** `{ "source": "app", "user": "u1", "action": "login", "ts": <timestamp> }`
3.  Đẩy liên tục các JSON message này vào hàng đợi (Queue) tên là `edge_data_queue` của RabbitMQ (sleep 0.5s giữa các lần đẩy).

## Bước 2.3: Viết Edge Exporter (Cơ chế đóng gói file)
Trong thư mục `/edge-simulator`, viết tiếp script `exporter.py`:
1.  Chạy định kỳ 10 giây/lần.
2.  Lấy (Consume) toàn bộ message đang có trong `edge_data_queue`.
3.  Ghi tất cả message đó vào một file JSON (VD: `batch_123456.json`) và lưu vào thư mục chia sẻ `./shared_data`.

## Yêu cầu:
* Tạo `Dockerfile` cho thư mục `edge-simulator` để cài đặt python và thư viện `pika`.
* Cập nhật `docker-compose.yml` để chạy service simulator này và mount thư mục `./shared_data` ra ngoài để Backend có thể đọc được.