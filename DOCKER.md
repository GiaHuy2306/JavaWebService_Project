# Chạy project với Docker

Yêu cầu: Docker Desktop (hoặc Docker Engine) có Docker Compose.

```bash
docker compose up --build
```

API chạy tại `http://localhost:8080`. Compose khởi chạy MySQL và Redis, đợi hai dịch vụ khỏe rồi mới chạy ứng dụng. Dữ liệu MySQL, Redis, CV tải lên và log được lưu trong Docker volumes.

Đăng nhập thử bằng tài khoản demo được tạo lúc ứng dụng khởi động: `admin`, `employer`, hoặc `candidate`; mật khẩu mặc định là `123456`. Chỉ dùng tài khoản và mật khẩu mẫu cho môi trường demo.

Dừng các container:

```bash
docker compose down
```

Xóa cả dữ liệu đã lưu (không thể khôi phục):

```bash
docker compose down -v
```

Có thể tạo file `.env` để đặt `DB_USERNAME`, `DB_PASSWORD`, `MYSQL_ROOT_PASSWORD`, `JWT_SECRET`, `MAIL_USERNAME`, và `MAIL_PASSWORD`. Trước khi triển khai thật, hãy đặt các giá trị bí mật riêng, không dùng giá trị mặc định trong Compose.
