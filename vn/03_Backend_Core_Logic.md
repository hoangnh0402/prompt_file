# NGỮ CẢNH
Hạ tầng đã xong. Bây giờ hãy code phần lõi Backend bằng Spring Boot 3.3.1 và Java 17.

# NHIỆM VỤ 3: BACKEND CORE LOGIC

## Bước 3.1: Cài đặt Spring Boot
Khởi tạo dự án trong thư mục `/backend` với các dependency: Spring Web, Spring Data MongoDB, Spring Data Redis, Lombok, Spring Scheduler.
Cấu hình `application.properties` để kết nối MongoDB, Redis (dùng tên service trong docker-compose).

## Bước 3.2: Dịch vụ ML phân loại (Giả lập)
Trong thư mục `/ml-service`, viết một API Flask (Python) đơn giản `app.py`:
* Endpoint: `POST /predict`
* Logic:
    * Nếu dữ liệu đầu vào có từ khóa "fire", "accident", "high_temp" -> Trả về nhãn **"HOT"**.
    * Nếu là "sensor" thường -> Trả về nhãn **"WARM"**.
    * Còn lại -> Trả về nhãn **"COLD"**.
* Tạo Dockerfile cho service này và thêm vào docker-compose.

## Bước 3.3: Logic thu thập (Ingestion) & Phân luồng (Routing) - JAVA
Viết code Java trong Spring Boot:
1.  **IngestionService:** Dùng `@Scheduled` quét thư mục `./shared_data` cứ 10 giây/lần để tìm file JSON mới từ Edge.
2.  **Classification:** Với mỗi bản ghi, gọi sang ML Service (hoặc viết logic if-else tại chỗ nếu cần nhanh) để lấy nhãn (HOT/WARM/COLD).
3.  **Routing & Storage (Quan trọng):**
    * **HOT Data:** Lưu ngay vào Redis + Lưu vào MongoDB Collection `HotData`. Bắn log ra màn hình "CẢNH BÁO KHẨN CẤP!".
    * **WARM Data:** Lưu vào MongoDB Collection `WarmData`.
    * **COLD Data:** Lưu vào MongoDB Collection `ColdData`.

## Yêu cầu:
* Sử dụng Design Pattern phù hợp (Service, Repository).
* Xử lý lỗi (Try-catch) để một file lỗi không làm sập cả hệ thống.