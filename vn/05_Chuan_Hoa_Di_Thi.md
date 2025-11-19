# NGỮ CẢNH
Hệ thống đã hoạt động. Bây giờ là bước QUAN TRỌNG NHẤT: Chuẩn hóa theo quy chế thi OLP PMNM 2025 để đạt điểm tối đa phần PoF (Proof of Concept).

# NHIỆM VỤ 5: CHUẨN HÓA MÃ NGUỒN & TÀI LIỆU

## Bước 5.1: Thêm License Header (Bắt buộc)
Theo quy chế, mọi file mã nguồn phải có thông tin bản quyền.
Hãy rà soát và thêm đoạn comment này vào đầu TẤT CẢ các file (`.java`, `.py`, `.js`, `.vue`):

/*

Copyright 2025 Haui.HIT-H2K Team

Licensed under the Apache License, Version 2.0 (the "License");

you may not use this file except in compliance with the License.

You may obtain a copy of the License at

http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software

distributed under the License is distributed on an "AS IS" BASIS,

WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.

See the License for the specific language governing permissions and

limitations under the License. */

## Bước 5.2: Viết README.md Chuyên nghiệp
Cập nhật file `README.md` với nội dung sau (trình bày đẹp):
1.  **Giới thiệu:** Tóm tắt dự án OpenLinkedHub.
2.  **Kiến trúc:** Mô tả luồng dữ liệu (Edge -> Core -> Tiering).
3.  **Cài đặt (Installation):** Hướng dẫn cực ngắn gọn:
    ```bash
    git clone ...
    cd open-linked-hub
    docker-compose up --build
    ```
4.  **Sử dụng:**
    * Dashboard: `http://localhost:3000`
    * API Docs: `http://localhost:8080/swagger-ui.html`

## Bước 5.3: Tạo Changelog & Clean up
1.  Tạo file `CHANGELOG.md` ghi lại các thay đổi (VD: Init project, Add Simulator, Implement ML...).
2.  Tạo file `.gitignore` chuẩn cho Java, Node, Python.
3.  **Xóa sạch** các file rác, file binary, thư mục `target`, `node_modules`, `.idea` nếu lỡ commit.

**Hành động:** Hãy thực hiện rà soát và cập nhật toàn bộ dự án theo các tiêu chuẩn trên ngay bây giờ.