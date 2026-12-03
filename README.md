# BÀI TẬP LỚN: LẬP TRÌNH WEB

* **Họ và tên:** Nguyễn Việt Long
* **Mã sinh viên:** K235480106047
* **Lớp:** K59KMT.01
* **Tên học phần:** Lập trình Web
* **Link GitHub:** https://github.com/Long5002/Web_NguyenVietLong
* **Tên miền triển khai:**
  * Website 1: https://web1.longhb.id.vn
  * Website 2 & API: https://web2.longhb.id.vn

---

## BÀI TẬP 1: XÂY DỰNG HẠ TẦNG MÁY CHỦ VÀ TRIỂN KHAI ĐA TÊN MIỀN

### 1. Thiết lập môi trường & Docker Compose
Hệ thống được triển khai trên môi trường ảo hóa Ubuntu Linux với Docker và Docker Compose. Tệp `docker-compose.yml` khởi chạy đồng thời 5 dịch vụ: `nginx`, `nodered`, `mariadb`, `phpmyadmin`, `cloudflared`.
```
version: '3.8'

services:
  nginx:
    image: nginx:alpine
    container_name: nginx_NguyenVietLong
    restart: unless-stopped
    ports:
      - "8088:80"
    volumes:
      - ./nginx/conf.d:/etc/nginx/conf.d
      - ./web1:/usr/share/nginx/html/web1
      - ./web2:/usr/share/nginx/html/web2
    depends_on:
      - nodered
    networks:
      - btl_network

  nodered:
    image: nodered/node-red:latest
    container_name: nodered_NguyenVietLong
    restart: unless-stopped
    ports:
      - "1888:1880"
    volumes:
      - nodered_data:/data
    networks:
      - btl_network

  mariadb:
    image: mariadb:10.11
    container_name: mariadb_NguyenVietLong
    restart: unless-stopped
    environment:
      MYSQL_ROOT_PASSWORD: rootpassword123
      MYSQL_DATABASE: btl_web_db
      MYSQL_USER: sinhvien
      MYSQL_PASSWORD: userpassword123
    volumes:
      - mariadb_data:/var/lib/mysql
    networks:
      - btl_network

  phpmyadmin:
    image: phpmyadmin:latest
    container_name: phpmyadmin_NguyenVietLong
    restart: unless-stopped
    environment:
      PMA_HOST: mariadb
      PMA_PORT: 3306
    ports:
      - "8081:80"
    depends_on:
      - mariadb
    networks:
      - btl_network

  cloudflared:
    image: cloudflare/cloudflared:latest
    container_name: cloudflared_NguyenVietLong
    restart: unless-stopped
    command: tunnel --no-autoupdate run --token eyJhIjoiNTU5MzQ5MmE5MTUwYWNkYTU5Y2M1YTE5NzlhMGUxYWMiLCJ0IjoiZGIzNzJlMWUtZmZmMC00NmUxLTlhZWQtZTM1N2Y5YzI4NGU0IiwicyI6Ik1qUTJPVGM1T0dNdE9UTTVOUzAwTm1OaUxXRmlZV0l0TVRjMk9XVTBOVGxoWVdFMSJ9
    depends_on:
      - nginx
    networks:
      - btl_network

volumes:
  nodered_data:
  mariadb_data:

networks:
  btl_network:
    driver: bridge
```
<img width="1366" height="768" alt="docker_compose" src="https://github.com/user-attachments/assets/6f2298c9-0366-49f6-8e72-6ebc8a04ae05" />


### 2. Cấu hình Reverse Proxy & Virtual Host trên Nginx
Tệp cấu hình `nginx/conf.d/default.conf` phân tách 2 tên miền phụ độc lập:

```
# Cấu hình Website 1 (Trang giới thiệu & Thông tin cá nhân)
server {
    listen 80;
    server_name web1.longhb.id.vn;

    location / {
        root /usr/share/nginx/html/web1;
        index index.html;
        try_files $uri $uri/ =404;
    }
}

# Cấu hình Website 2 (Trang ứng dụng gọi API Node-RED)
server {
    listen 80;
    server_name web2.longhb.id.vn;

    location / {
        root /usr/share/nginx/html/web2;
        index index.html;
        try_files $uri $uri/ =404;
    }

    # Reverse Proxy định tuyến API sang Node-RED
    location /api/ {
        proxy_pass http://nodered:1880/api/;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### 3. Kết quả triển khai thực tế qua Cloudflare Tunnel
* **Website 1 (`web1.longhb.id.vn`):**
<img width="1366" height="768" alt="web1" src="https://github.com/user-attachments/assets/b78f8f99-51f6-4c42-944c-b88a7ff9a40d" />

* **Quản trị cơ sở dữ liệu phpMyAdmin:**
<img width="1366" height="768" alt="phpMyAdmin" src="https://github.com/user-attachments/assets/c73d0918-d959-41f2-b1d9-4d866ffe0f6e" />

### 4. Tổng kết và bài học kinh nghiệm (Bài tập 1)
* **Lỗi kỹ thuật gặp phải:**
  1. *Lỗi xung đột cổng (Port Conflict):* Cổng mặc định `80` và `1880` trên máy chủ đã bị các tiến trình cũ hoặc dịch vụ hệ thống chiếm dụng, khiến container Nginx và Node-RED không thể ánh xạ cổng ra máy host.
  2. *Lỗi kết nối Cloudflare Tunnel:* Cấu hình URL dịch vụ trên Cloudflare trỏ về `localhost:8088` thay vì tên container `nginx:80` khiến Tunnel báo lỗi `502 Bad Gateway`.
  3. Tồn đọng container cũ: Khi chạy lệnh `docker ps` xuất hiện lẫn các container cũ từ trước làm khó kiểm soát trạng thái hệ thống.
* **Phương pháp khắc phục:**
  1. Ánh xạ cổng ngoài của Nginx sang `8088:80` và Node-RED sang `1888:1880` trong `docker-compose.yml`.
  2. Đưa tất cả container vào chung một bridge network (`btl_network`) và cấu hình Public Hostname trên Cloudflare trỏ trực tiếp tới `http://nginx:80`.
  3. Dọn dẹp các container cũ không sử dụng bằng lệnh docker rm -f để đảm bảo chỉ vận hành 5 container định danh của dự án.
* **Kiến thức rút ra:** Nắm vững quy trình đóng gói và điều phối đa dịch vụ bằng Docker Compose, cơ chế phân giải tên miền nội bộ giữa các container và phương pháp đưa ứng dụng web nội bộ ra Internet bảo mật qua HTTPS mà không cần mở cổng (Port Forwarding) trên Router nhờ Cloudflare Tunnel.

---

## BÀI TẬP 2: XÂY DỰNG VÀ TÍCH HỢP DỊCH VỤ API

### 1. Thiết kế Backend RESTful API bằng Node-RED
Sử dụng luồng gồm 3 node (`http in` -> `function` -> `http response`) tạo endpoint `/api/tacke`. Node `function` thực hiện thuật toán sắp xếp danh sách sinh viên theo số tiền giảm dần và phân loại mức độ trước khi đóng gói thành chuỗi JSON theo đúng cấu trúc yêu cầu.

**Luồng xử lý Node-RED**
<img width="1366" height="768" alt="node_red_flow" src="https://github.com/user-attachments/assets/22f72666-e95d-4687-a7cc-3b8d3a4292ae" />

**Kết quả JSON trả về từ Endpoint**
<img width="1366" height="768" alt="API_JSON" src="https://github.com/user-attachments/assets/b85c7292-9333-4b74-adca-ca55de09cd58" />


### 2. Định tuyến API qua Nginx Reverse Proxy & Tích hợp Frontend
Cấu hình khối `location /api/` trong Nginx để chuyển tiếp request từ trình duyệt vào `http://nodered:1888/api/`. Trên tệp `web2/index.html`, sử dụng hàm `fetch('/api/tacke')` của JavaScript để lấy dữ liệu bất đồng bộ và render thành bảng HTML.

**Kết quả hiển thị trên Website 2**
<img width="1366" height="768" alt="web2(connected_node_red)" src="https://github.com/user-attachments/assets/9fc61c7b-bc12-4669-a44a-06551f4d75d0" />

### 3. Tổng kết và bài học kinh nghiệm (Bài tập 2)
* **Lỗi kỹ thuật gặp phải:**
  1. *Lỗi Mixed Content & CORS:* Khi gọi trực tiếp địa chỉ `http://localhost:1888/api/tacke` từ trang web chạy giao thức `https://`, trình duyệt chặn yêu cầu vì vi phạm chính sách bảo mật HTTPS và khác nguồn (Cross-Origin).
  2. *Lỗi mất đường dẫn `/api/` khi proxy:* Cấu hình `proxy_pass http://nodered:1880;` thiếu dấu gạch chéo ở cuối dẫn đến việc chuyển tiếp sai URL.
* **Phương pháp khắc phục:**
  1. Cấu hình Nginx làm Reverse Proxy định tuyến mọi yêu cầu bắt đầu bằng /api/ trên cùng tên miền web2.longhb.id.vn vào thẳng container nodered:1880.
  2. Sử dụng đường dẫn tương đối fetch('/api/tacke') ở phía Frontend để trình duyệt tự động gửi request cùng giao thức HTTPS và cùng tên miền gốc. 
* **Kiến thức rút ra:**  Hiểu rõ cơ chế hoạt động của Reverse Proxy trong kiến trúc Microservices, cách giải quyết triệt để vấn đề CORS và Mixed Content trên môi trường thực tế, cũng như quy trình xây dựng và tiêu thụ RESTful API giữa Backend (Node-RED) và Frontend (HTML/JavaScript).
