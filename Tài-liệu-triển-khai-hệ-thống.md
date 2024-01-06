# Phiên bản sử dụng Laravel
## 1. Triển khai Backend thông qua Docker
> Lưu ý: các dịch vụ sẽ triển khai trên các cổng: 8001, 3307, 8090. Đảm bảo rằng các cổng trên không được sử dụng bởi các dịch vụ khác

### **1.1. Tải mã nguồn: [CatTop-Backend-Laravel](https://github.com/The-Untidy-Cat/CatTop-Backend-Laravel/archive/refs/tags/latest.zip)**

### **1.2. Khởi tạo Container thông qua Docker Compose tại thư mục gốc:  `docker compose up -d`**

### **1.3. Sau khi khởi tạo Container thành công, các dịch vụ của Backend khởi chạy với thông tin sau:**
- Laravel: http://localhost:8001
- mariaDB (thay thế cho MySQL): http://localhost:3307
- phpMyAdmin: http://localhost:8090

### **1.4. (Tuỳ chọn) Cấu hinh cơ sở dữ liệu tuỳ chỉnh thông qua biến môi trường ở tệp `.env.docker` tại thư mục gốc:**
- DB_HOST = "<Địa chỉ host>"
- DB_PORT = "<Cổng>"
- DB_DATABASE = "<Tên CSDL>"
- DB_USERNAME = "<Tên người dùng>"
- DB_PASSWORD= "<Mật khẩu xác thực>"

### **1.5. Nhập cơ sở dữ liệu: [cattop_sample.sql](https://raw.githubusercontent.com/The-Untidy-Cat/CatTop/main/backend/database/cattop_sample.sql)**
- Trường hợp cấu hình bước [1.4](https://github.com/The-Untidy-Cat/CatTop/wiki/T%C3%A0i-li%E1%BB%87u-tri%E1%BB%83n-khai-h%E1%BB%87-th%E1%BB%91ng#14-tu%E1%BB%B3-ch%E1%BB%8Dn-c%E1%BA%A5u-hinh-c%C6%A1-s%E1%BB%9F-d%E1%BB%AF-li%E1%BB%87u-tu%E1%BB%B3-ch%E1%BB%89nh-th%C3%B4ng-qua-bi%E1%BA%BFn-m%C3%B4i-tr%C6%B0%E1%BB%9Dng-%E1%BB%9F-t%E1%BB%87p-envdocker-t%E1%BA%A1i-th%C6%B0-m%E1%BB%A5c-g%E1%BB%91c): Nhập vào cơ sở dữ liệu đã cấu hình trước đó
- Trường hợp không cấu hình bước [1.4](https://github.com/The-Untidy-Cat/CatTop/wiki/T%C3%A0i-li%E1%BB%87u-tri%E1%BB%83n-khai-h%E1%BB%87-th%E1%BB%91ng#14-tu%E1%BB%B3-ch%E1%BB%8Dn-c%E1%BA%A5u-hinh-c%C6%A1-s%E1%BB%9F-d%E1%BB%AF-li%E1%BB%87u-tu%E1%BB%B3-ch%E1%BB%89nh-th%C3%B4ng-qua-bi%E1%BA%BFn-m%C3%B4i-tr%C6%B0%E1%BB%9Dng-%E1%BB%9F-t%E1%BB%87p-envdocker-t%E1%BA%A1i-th%C6%B0-m%E1%BB%A5c-g%E1%BB%91c): Nhập vào cơ sở dữ liệu `theuntidycat` qua dịch vụ phpMyAdmin/mariaDB ở bước [1.3](https://github.com/The-Untidy-Cat/CatTop/wiki/T%C3%A0i-li%E1%BB%87u-tri%E1%BB%83n-khai-h%E1%BB%87-th%E1%BB%91ng#13-sau-khi-kh%E1%BB%9Fi-t%E1%BA%A1o-container-th%C3%A0nh-c%C3%B4ng-c%C3%A1c-d%E1%BB%8Bch-v%E1%BB%A5-c%E1%BB%A7a-backend-kh%E1%BB%9Fi-ch%E1%BA%A1y-v%E1%BB%9Bi-th%C3%B4ng-tin-sau)

### **1.6. Restart Container chứa dịch vụ Laravel (main-container)**
> Backend sau khi cài đặt có thể sử dụng tại: http://localhost:8001/v1

## 2. Triển khai Backend với Nginx/Apache
Đang cập nhật

## 3. Triển khai Frontend
Đang cập nhật


