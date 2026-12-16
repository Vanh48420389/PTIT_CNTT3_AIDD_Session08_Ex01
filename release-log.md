# Nhật ký bản 0.1

- **Link chạy:** Chạy bản sản phẩm 1 tiến trình Node tại máy (`npm run build && PORT=4191 npm start` → `http://localhost:4191`). Chưa hoàn tất đăng nhập tài khoản Render trên trình duyệt; mã nguồn đã cấu hình đầy đủ (`.node-version`, `package.json`, `server/index.js` đọc `PORT` và phục vụ `dist/` + `/api/*`) kèm hướng dẫn triển khai chi tiết trong `docs/deploy.md`.
- **Dịch vụ dùng:** Render (gói Free Web Service — cấu hình sẵn trong `docs/deploy.md`; đã tự chạy thử bản sản phẩm 1 tiến trình Node ở máy).
- **Commit gắn tag v0.1:** Tag `v0.1` trên nhánh `main` (chứa đủ Task 1–4, cấu hình chạy 1 tiến trình Node `4e11006`, `docs/deploy.md` và `release-log.md`).

## Từng task trong plan

| Task | Lời giao (tóm tắt) | Bạn kiểm bằng cách | Kết quả | Chỗ agent làm lệch |
|---|---|---|---|---|
| Task 1 — Dữ liệu (`server/db.js`) | Thêm cột `equipment TEXT` vào bảng `bookings` và migration an toàn cho `server/data.db` cũ, không làm mất 3 lịch mẫu. | Chạy `node server/show-bookings.js` trước và sau khi sửa `server/db.js` (2 lần liên tiếp trên cùng `server/data.db` không xóa DB). | Đạt (`77eb245`) | Bản nháp plan ban đầu chỉ thêm cột trong `CREATE TABLE IF NOT EXISTS`, quên migration `PRAGMA table_info` + `ALTER TABLE` cho DB đã tồn tại → đã sửa trước khi code. |
| Task 2 — API (`server/index.js`) | Validate `ALLOWED_EQUIPMENT`, chuẩn hóa thứ tự, lưu/đọc `equipment`, bảo toàn `equipment` khi đổi giờ (`PATCH /reschedule`). | Gọi `GET /api/bookings`, `POST` với `["Micro","Máy chiếu"]`, `POST` rỗng, `POST` với `["Tivi"]`, `PATCH /reschedule`, `npm run show:bookings`. | Đạt (`77eb245`) | Bản nháp ban đầu quên copy `equipment` khi `reschedule` và chưa sắp xếp thứ tự chuẩn `['Máy chiếu', 'Micro', 'Bảng trắng']` khi client gửi ngược → đã bổ sung đầy đủ. |
| Task 3 — Màn Đặt phòng (`src/BookingForm.jsx`, `src/styles.css`) | Thêm 3 ô đánh dấu `Máy chiếu`, `Micro`, `Bảng trắng` (mặc định không chọn), gửi kèm `equipment` trong `POST /api/bookings` và đặt lại sau khi đặt thành công. | Sửa `BookingForm.jsx` và `styles.css`, chạy `npm run build` (pass trong 1.11s), kiểm tra payload JSON `POST /api/bookings` trên server thật. | Đạt (`674be2f`) | Quy tắc CSS cũ `input { display: block; width: 100%; }` sẽ làm vỡ layout checkbox nếu không ghi đè riêng; `fetch` cũ cũng thiếu header `content-type: application/json` → đã bổ sung `.equipment-option input[type='checkbox']` và header JSON. |
| Task 4 — Màn Lịch của tôi (`src/MyBookings.jsx`, `src/styles.css`) | Hiển thị dòng `Cần: ...` trên `article.booking-card` khi có thiết bị, ẩn khi rỗng và giữ nguyên sau khi đổi giờ. | Sửa `MyBookings.jsx` và `styles.css`, chạy `npm run build` (pass trong 835ms), kiểm tra trả về `result.booking.equipment` sau `PATCH /reschedule`. | Đạt (`75453b6`) | Không lệch; thẻ cập nhật từ `result.booking` giữ nguyên mảng `equipment` đã chuẩn hóa thứ tự. |
| Chuẩn bị bản chạy thật (`server/index.js`, `package.json`, `.node-version`, `src/main.jsx`, `docs/deploy.md`) | Thực hiện theo `prompt-deploy.txt`: 1 tiến trình Node duy nhất chạy cả `dist/` lẫn `/api/*` trên cổng `PORT`, thêm `npm start`, viết `docs/deploy.md`, hiển thị lưu ý giới hạn SQLite. | Chạy `npm run build` rồi `PORT=4191 node server/index.js`, kiểm tra trả HTML tĩnh tại `/`, kiểm tra toàn bộ 5 tiêu chí nghiệm thu của spec và API 404 trả JSON trên cổng `4191`. | Đạt (`4e11006`) | Cần chặn các đường dẫn `/api/*` không tồn tại trả về JSON `404` thay vì rơi vào SPA fallback `dist/index.html`, và khai báo `.node-version` (`22.14.0`) + `engines.node >= 22.13.0` để `node:sqlite` chạy ổn định trên dịch vụ web. |

## Tiêu chí nghiệm thu của spec

| Tiêu chí | Ở máy | Trên mạng |
|---|---|---|
| 1. Đặt lịch chọn Micro và Máy chiếu: thẻ hiện `"Cần: Máy chiếu, Micro"`. | Đạt (`POST /api/bookings` trả `201`, lưu và trả về `["Máy chiếu","Micro"]`, `MyBookings.jsx` render `Cần: Máy chiếu, Micro`). | Chưa deploy lên dịch vụ bên thứ ba (đã kiểm trên bản sản phẩm 1 tiến trình `PORT=4191 npm start`). |
| 2. Đặt lịch không chọn gì: thẻ không có dòng `"Cần"`. | Đạt (`POST /api/bookings` với `equipment: []` trả `201`, `equipment` rỗng → điều kiện `booking.equipment?.length > 0` ẩn dòng `"Cần"`). | Chưa deploy lên dịch vụ bên thứ ba (đã kiểm trên bản sản phẩm 1 tiến trình `PORT=4191 npm start`). |
| 3. Đổi giờ lịch ở tiêu chí 1: thẻ vẫn hiện đủ thiết bị. | Đạt (`PATCH /api/bookings/:id/reschedule` trả `200`, dòng mới giữ nguyên `["Máy chiếu","Micro"]` và cập nhật thẻ). | Chưa deploy lên dịch vụ bên thứ ba (đã kiểm trên bản sản phẩm 1 tiến trình `PORT=4191 npm start`). |
| 4. Gọi API với thiết bị `"Tivi"`: bị từ chối, không có lịch mới. | Đạt (`POST /api/bookings` với `["Tivi"]` trả `400 {"error":"Thiết bị không hợp lệ"}`, danh sách lịch không có bản ghi `"Họp Tivi"`). | Chưa deploy lên dịch vụ bên thứ ba (đã kiểm trên bản sản phẩm 1 tiến trình `PORT=4191 npm start`). |
| 5. Các lịch có từ trước vẫn hiện bình thường. | Đạt (`GET /api/bookings?owner=Nam` trả đủ 2 lịch mẫu cũ của Nam: *Họp nhóm tuần* và *Demo cho khách* với `equipment: []`). | Chưa deploy lên dịch vụ bên thứ ba (đã kiểm trên bản sản phẩm 1 tiến trình `PORT=4191 npm start`). |

## Cách quay lại bản trước

1. **Trên Render Dashboard:** Vào trang Web Service → mở tab **Events** hoặc **Deploys** → chọn bản triển khai ổn định trước đó (hoặc commit gắn tag `v0.1`) → nhấn **Rollback to this deploy** để đưa dịch vụ về bản cũ ngay lập tức.
2. **Bằng Git:**
   - Hoàn tác commit lỗi mà vẫn giữ lịch sử rõ ràng:
     ```bash
     git revert <commit-hash-loi>
     git push origin main
     ```
   - Hoặc khôi phục đúng mã nguồn của bản phát hành ổn định `v0.1`:
     ```bash
     git checkout -b rollback-v0.1 v0.1
     ```
     Kiểm thử lại bằng `npm run build && npm start` rồi đẩy lên nhánh phát hành.

## Giới hạn người dùng thử cần biết

- Bản `0.1` sử dụng cơ sở dữ liệu SQLite lưu trực tiếp trong tệp `server/data.db` trên máy chủ.
- Khi chạy trên gói miễn phí của các dịch vụ web (ví dụ Render Free): dịch vụ sẽ ngủ sau **15 phút** không có truy cập (lần mở lại đầu tiên mất khoảng **30–60 giây**), và đĩa lưu trữ là tạm thời nên tệp `server/data.db` sẽ bị xóa và tự khởi tạo lại về **3 lịch mẫu ban đầu** mỗi khi hệ thống ngủ, khởi động lại hoặc triển khai bản mới.
- Thông báo giới hạn này cũng đã được hiển thị trực tiếp ở chân trang ứng dụng (`src/main.jsx`) để người dùng thử biết trước khi nhập liệu.
