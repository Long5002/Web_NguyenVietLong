# BÀI TẬP LỚN: LẬP TRÌNH WEB

* **Họ và tên:** Nguyễn Văn A
* **Mã sinh viên:** K205520114001
* **Lớp:** K56KMT.01
* **Tên học phần:** Lập trình Web
* **Link GitHub:** https://github.com/username/BTL_Web_NguyenVanA
* **Tên miền triển khai:**
  * Website 1: https://web1.tenmiencuaban.id.vn
  * Website 2 & API: https://web2.tenmiencuaban.id.vn

---

## BÀI TẬP 1: XÂY DỰNG HẠ TẦNG MÁY CHỦ VÀ TRIỂN KHAI ĐA TÊN MIỀN

### 1. Thiết lập môi trường & Docker Compose
Hệ thống được triển khai trên môi trường ảo hóa Ubuntu Linux với Docker và Docker Compose. Tệp `docker-compose.yml` khởi chạy đồng thời 5 dịch vụ: `nginx`, `nodered`, `mariadb`, `phpmyadmin`, `cloudflared`.

*(Dán nội dung tệp `docker-compose.yml` của bạn vào đây)*

![Trạng thái các container Docker](images/docker_ps.png)

### 2. Cấu hình Reverse Proxy & Virtual Host trên Nginx
Tệp cấu hình `nginx/conf.d/default.conf` phân tách 2 tên miền phụ độc lập:

*(Dán nội dung tệp `default.conf` của bạn vào đây)*

### 3. Kết quả triển khai thực tế qua Cloudflare Tunnel
* **Website 1 (`web1.tenmiencuaban.id.vn`):**
![Kết quả Website 1](images/web1_result.png)

* **Quản trị cơ sở dữ liệu phpMyAdmin:**
![Giao diện phpMyAdmin](images/phpmyadmin.png)

### 4. Tổng kết và bài học kinh nghiệm (Bài tập 1)
* **Lỗi kỹ thuật gặp phải:**
  1. *Lỗi xung đột cổng (Port Conflict):* Cổng `80` trên máy chủ ảo đã bị dịch vụ mặc định chiếm dụng khiến container Nginx không thể khởi động.
  2. *Lỗi kết nối Cloudflare Tunnel:* Cấu hình URL dịch vụ trên Cloudflare trỏ về `localhost:8080` thay vì tên container `nginx:80` khiến Tunnel báo lỗi `502 Bad Gateway`.
* **Phương pháp khắc phục:**
  1. Ánh xạ cổng ngoài của Nginx sang `8080:80` trong `docker-compose.yml`.
  2. Đưa tất cả container vào chung một bridge network (`btl_network`) và cấu hình Public Hostname trên Cloudflare trỏ trực tiếp tới `http://nginx:80`.
* **Kiến thức rút ra:** Nắm vững cơ chế phân giải DNS nội bộ giữa các container trong Docker Compose và cách đưa dịch vụ local ra Internet an toàn mà không cần mở port trên Router thông qua Cloudflare Tunnel.

---

## BÀI TẬP 2: XÂY DỰNG VÀ TÍCH HỢP DỊCH VỤ API

### 1. Thiết kế Backend RESTful API bằng Node-RED
Sử dụng luồng gồm 3 node (`http in` -> `function` -> `http response`) tạo endpoint `/api/tacke`. Node `function` thực hiện thuật toán sắp xếp danh sách sinh viên theo số tiền giảm dần và phân loại mức độ trước khi đóng gói thành chuỗi JSON theo đúng cấu trúc yêu cầu.

![Luồng xử lý Node-RED](images/nodered_flow.png)

![Kết quả JSON trả về từ Endpoint](images/api_json.png)

### 2. Định tuyến API qua Nginx Reverse Proxy & Tích hợp Frontend
Cấu hình khối `location /api/` trong Nginx để chuyển tiếp request từ trình duyệt vào `http://nodered:1880/api/`. Trên tệp `web2/index.html`, sử dụng hàm `fetch('/api/tacke')` của JavaScript để lấy dữ liệu bất đồng bộ và render thành bảng HTML.

![Kết quả hiển thị trên Website 2](images/web2_result.png)

### 3. Tổng kết và bài học kinh nghiệm (Bài tập 2)
* **Lỗi kỹ thuật gặp phải:**
  1. *Lỗi Mixed Content & CORS:* Khi gọi trực tiếp địa chỉ `http://localhost:1880/api/tacke` từ trang web chạy giao thức `https://`, trình duyệt chặn yêu cầu vì vi phạm chính sách bảo mật HTTPS và khác nguồn (Cross-Origin).
  2. *Lỗi mất đường dẫn `/api/` khi proxy:* Cấu hình `proxy_pass http://nodered:1880;` thiếu dấu gạch chéo ở cuối dẫn đến việc chuyển tiếp sai URL.
* **Phương pháp khắc phục:**
  1. Định tuyến API đi qua cùng tên miền chính thông qua Nginx Reverse Proxy (`location /api/ { proxy_pass http://nodered:1880/api/; }`) và gọi đường dẫn tương đối `/api/tacke` trong JavaScript.
* **Kiến thức rút ra:** Hiểu rõ cơ chế hoạt động của Reverse Proxy trong việc thống nhất nguồn gốc (Same-Origin) giữa Frontend và Backend, giúp loại bỏ lỗi CORS/Mixed Content và bảo mật cổng chạy thực tế của Node-RED.