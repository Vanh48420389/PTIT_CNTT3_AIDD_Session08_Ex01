# Hướng dẫn đưa ứng dụng Đặt phòng họp (v0.1) lên mạng

Ứng dụng chạy bằng **một tiến trình Node duy nhất** (`server/index.js`): vừa phục vụ các API `/api/*`, vừa phục vụ giao diện tĩnh đã build trong `dist/` trên cổng lấy từ biến môi trường `PORT` (mặc định `5191` khi chạy ở máy).

## 1. Chạy thử bản sản phẩm ở máy

Yêu cầu: Node.js `>= 22.13.0` (đã có `node:sqlite` tích hợp sẵn, không cần cài thêm thư viện native).

```bash
npm install
npm run build
PORT=4000 npm start
```

Mở trình duyệt tới `http://localhost:4000` để kiểm tra giao diện và API (`GET /api/rooms`, `GET /api/bookings`, đặt lịch có thiết bị, đổi giờ, hủy lịch).

## 2. Đưa lên mạng bằng Render (gói miễn phí)

1. Đẩy toàn bộ mã nguồn lên repo GitHub công khai và gắn tag `v0.1` cho commit cần phát hành:
   ```bash
   git tag -a v0.1 -m "Release v0.1: equipment request & single-process deploy"
   git push origin main --tags
   ```
2. Đăng nhập [Render](https://render.com) bằng tài khoản cá nhân, chọn **New + → Web Service**.
3. Kết nối tới repo GitHub chứa mã nguồn dự án và chọn nhánh `main`.
4. Điền cấu hình dịch vụ:
   - **Runtime:** `Node` (repo đã có sẵn `.node-version` là `22.14.0` và `engines.node >= 22.13.0` trong `package.json`).
   - **Build Command:** `npm install && npm run build`
   - **Start Command:** `npm start`
   - **Instance Type:** `Free`
   - **Environment Variables:** Không cần thêm khóa bí mật; Render tự truyền biến `PORT`.
5. Nhấn **Create Web Service** và chờ quá trình build + start hoàn tất (thường 1–2 phút).
6. Mở địa chỉ `https://<ten-dich-vu>.onrender.com` để kiểm tra lại các tiêu chí nghiệm thu của spec trên máy tính và điện thoại.

## 3. Lưu ý và giới hạn dữ liệu SQLite (bản 0.1)

- Ứng dụng lưu dữ liệu vào tệp SQLite cục bộ `server/data.db`.
- Trên gói miễn phí của Render (và đa số dịch vụ PaaS miễn phí khác):
  - Dịch vụ tự động **ngủ sau 15 phút** không có truy cập; lần mở lại đầu tiên có thể mất khoảng **30–60 giây**.
  - Hệ thống tệp là **tạm thời (ephemeral disk)** nên `server/data.db` sẽ bị xóa và khởi tạo lại về **3 lịch mẫu ban đầu** mỗi khi dịch vụ ngủ, khởi động lại hoặc triển khai bản mới.
- Giới hạn này đã được hiển thị trực tiếp ở chân trang ứng dụng để người dùng thử nắm rõ trước khi nhập liệu.

## 4. Cách quay lại bản trước (Rollback)

### Cách 1: Quay lại trực tiếp trên Render Dashboard (nhanh nhất)
1. Mở trang dịch vụ trên Render → chọn mục **Events** hoặc **Deploys**.
2. Tìm bản deploy ổn định ngay trước đó (hoặc bản tương ứng commit tag `v0.1`).
3. Nhấn **Rollback to this deploy** (hoặc **Redeploy** commit ổn định) và chờ dịch vụ khởi động lại.

### Cách 2: Quay lại bằng Git
- Nếu muốn hoàn tác một commit lỗi đã đẩy lên `main` mà vẫn giữ lịch sử rõ ràng:
  ```bash
  git revert <commit-hash-loi>
  git push origin main
  ```
- Nếu muốn đưa nhánh chính về đúng trạng thái bản phát hành ổn định `v0.1`:
  ```bash
  git checkout -b rollback-v0.1 v0.1
  ```
  Sau khi kiểm tra ổn ở máy (`npm run build && npm start`), đẩy lên nhánh phát hành để Render tự build lại bản ổn định.
