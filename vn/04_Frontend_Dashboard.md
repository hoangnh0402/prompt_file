# NGỮ CẢNH
Backend đã chạy và đang xử lý dữ liệu. Chúng ta cần Dashboard để trình diễn cho giám khảo.

# NHIỆM VỤ 4: FRONTEND & API

## Bước 4.1: Viết API cho Backend (Spring Boot)
Tạo `DataController.java` cung cấp các API RESTful:
* `GET /api/v1/alerts`: Lấy danh sách dữ liệu HOT mới nhất từ Redis.
* `GET /api/v1/stats`: Trả về số lượng bản ghi Hot/Warm/Cold (để vẽ biểu đồ).
* `GET /api/v1/logs`: Tìm kiếm dữ liệu Warm/Cold (có phân trang).
* `GET /api/v1/export`: API trả về danh sách dữ liệu dưới dạng JSON array để phục vụ tải xuống.
* **Lưu ý:** Cấu hình CORS (`@CrossOrigin`) để Frontend gọi được.

## Bước 4.2: Khởi tạo Frontend (Nuxt.js)
Trong thư mục `/frontend`, khởi tạo dự án Nuxt 3. Cài đặt TailwindCSS để làm giao diện nhanh.

## Bước 4.3: Xây dựng giao diện Dashboard
Tạo trang chủ hiển thị 3 khu vực:
1.  **Khu vực Cảnh báo (Live):** Hiển thị các thẻ màu đỏ nhấp nháy nếu có dữ liệu HOT (gọi API `/alerts` mỗi 2 giây - Polling).
2.  **Khu vực Thống kê:** Biểu đồ tròn (Pie Chart) tỷ lệ dữ liệu Nóng/Ấm/Lạnh.
3.  **Khu vực Dữ liệu mở (Open Data Explorer):**
    * Hiển thị bảng dữ liệu (Table) cho phép lọc và xem chi tiết các dữ liệu đã lưu trong MongoDB.
    * **TÍNH NĂNG QUAN TRỌNG:** Thêm một nút bấm **"Tải xuống JSON"** (Download JSON) thật nổi bật ở góc bảng.
    * **Logic:** Khi người dùng bấm nút này, hệ thống sẽ tải về file `.json` chứa dữ liệu đang hiển thị. Đây là tính năng bắt buộc để chứng minh tiêu chí "Dữ liệu mở" của cuộc thi.

## Yêu cầu:
* Viết Dockerfile cho Frontend (sử dụng node:alpine).
* Cập nhật `docker-compose.yml` lần cuối để bao gồm cả service `backend` và `frontend`. Đảm bảo thứ tự khởi chạy (`depends_on`).