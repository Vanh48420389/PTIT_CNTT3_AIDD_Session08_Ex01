# Plan triển khai: Ghi thiết bị cần chuẩn bị (`equipment-request`)

- **Spec tham chiếu:** `docs/specs/equipment-request.md` (giữ nguyên, không sửa trong lúc triển khai)
- **Quy ước dự án:** `AGENTS.md`
- **Trạng thái duyệt:** Đã duyệt và chỉnh sửa trước khi viết code (xem mục *Lịch sử duyệt plan* bên dưới)
- **Phạm vi thực hiện đợt này:** Chỉ triển khai và kiểm đạt **Task 1** và **Task 2** (Task sau chỉ làm khi Task trước đã kiểm đạt). Task 3 và Task 4 để triển khai ở bước tiếp theo.

---

## Thứ tự triển khai (Dữ liệu → API → Màn hình)

### Task 1: Dữ liệu — Thêm cột `equipment` vào bảng `bookings` (an toàn cho dữ liệu cũ)

- **File sửa:** `server/db.js`
- **Thay đổi cụ thể:**
  1. Bổ sung cột `equipment TEXT` vào câu lệnh `CREATE TABLE IF NOT EXISTS bookings (...)`.
  2. Bổ sung bước migration tương thích ngược cho `server/data.db` đã tồn tại sẵn: kiểm tra `PRAGMA table_info(bookings)`, nếu chưa có cột `equipment` thì chạy `ALTER TABLE bookings ADD COLUMN equipment TEXT`.
  3. Không sửa hay xóa dữ liệu cũ; các dòng lịch có từ trước có giá trị `equipment = NULL` (tương đương không yêu cầu thiết bị).
  4. Kiểm tra `server/show-bookings.js` (`SELECT * FROM bookings ORDER BY id`) hiển thị được cột `equipment` mới.
- **Cách kiểm:**
  1. Khởi tạo trước `server/data.db` bằng bản gốc (có sẵn 3 lịch mẫu: `Họp nhóm tuần`, `Demo cho khách`, `Phỏng vấn`) rồi chạy `node server/show-bookings.js` để ghi nhận trạng thái ban đầu (3 dòng, chưa có cột `equipment`).
  2. Áp dụng sửa `server/db.js`, chạy lại `npm run show:bookings` trên chính tệp `server/data.db` cũ đó (không xóa DB).
  3. Kiểm tra:
     - Lệnh chạy không lỗi.
     - Bảng có thêm cột `equipment`.
     - Toàn bộ 3 dòng lịch cũ còn nguyên vẹn (`id` 1, 2, 3, đúng phòng/người đặt/tiêu đề/ngày/giờ) với `equipment: null`.
     - Chạy lại `npm run show:bookings` lần thứ 2 (idempotency) vẫn không báo lỗi trùng cột.

---

### Task 2: API — Validate, lưu, trả về và bảo toàn `equipment` khi đổi giờ

- **File sửa:** `server/index.js`
- **Thay đổi cụ thể:**
  1. Khai báo hằng số danh sách thiết bị hợp lệ theo đúng thứ tự của spec:
     `const ALLOWED_EQUIPMENT = ['Máy chiếu', 'Micro', 'Bảng trắng'];`
  2. Viết hàm chuẩn hóa/kiểm tra `parseEquipment(input)`:
     - Nếu `input === undefined` hoặc `input === null`: hợp lệ, trả về `[]`.
     - Nếu không phải mảng (`!Array.isArray(input)`): không hợp lệ.
     - Nếu có phần tử không phải chuỗi hoặc không thuộc `ALLOWED_EQUIPMENT` (ví dụ `"Tivi"`): không hợp lệ.
     - Nếu hợp lệ: khử trùng lặp và sắp xếp theo đúng thứ tự `ALLOWED_EQUIPMENT` (`Máy chiếu`, `Micro`, `Bảng trắng`).
  3. Lưu trữ xuống SQLite:
     - Mảng rỗng → lưu `NULL` (đồng nhất với lịch cũ).
     - Mảng có phần tử → lưu chuỗi JSON (ví dụ `'["Máy chiếu","Micro"]'`).
  4. Khi đọc ra trong `GET /api/bookings` và phản hồi `PATCH /api/bookings/:id/reschedule`:
     - Bổ sung `b.equipment` vào `BOOKING_SELECT` và chuyển đổi về mảng JS (`string[]`, `NULL` → `[]`).
  5. Trong `POST /api/bookings`:
     - Gọi `parseEquipment(body.equipment)`; nếu không hợp lệ thì trả HTTP `400` với `{error: 'Thiết bị không hợp lệ'}` và không chèn dòng mới.
     - Nếu hợp lệ thì chèn thêm cột `equipment` vào bảng `bookings`.
  6. Trong `PATCH /api/bookings/:id/reschedule`:
     - Lấy thêm cột `equipment` từ dòng cũ (`existing`), và ghi nguyên giá trị `existing.equipment` sang dòng mới khi hủy dòng cũ + tạo dòng mới trong transaction.
- **Cách kiểm:**
  1. Khởi động server (`npm run server`) trên `server/data.db` đã có 3 lịch cũ.
  2. Gọi `GET /api/bookings`: 3 lịch cũ vẫn trả về bình thường và mỗi lịch có `equipment: []`.
  3. Gọi `POST /api/bookings` chọn `["Micro", "Máy chiếu"]` (ngược thứ tự): trả `201`, sau đó gọi `GET /api/bookings` thấy `equipment` là `["Máy chiếu", "Micro"]` (đúng thứ tự spec).
  4. Gọi `POST /api/bookings` không gửi `equipment` (và thử `[]`): trả `201`, `GET /api/bookings` trả `equipment: []`.
  5. Gọi `POST /api/bookings` với `equipment: ["Tivi"]` (và thử `equipment: "Tivi"`): trả `400`, có thông báo lỗi tiếng Việt, kiểm tra `npm run show:bookings` xác nhận không có lịch mới nào được thêm.
  6. Gọi `PATCH /api/bookings/:id/reschedule` đổi giờ cho lịch ở bước 3: trả `200`, bản ghi mới vẫn giữ nguyên `equipment: ["Máy chiếu", "Micro"]`; `npm run show:bookings` xác nhận dòng cũ có `cancelled_at` và dòng mới giữ nguyên `equipment`.
  7. Chạy `npm run build` và mở ứng dụng web (`http://localhost:5190`) kiểm tra cả 3 màn cũ (`Phòng họp`, `Đặt phòng`, `Lịch của tôi`) vẫn tải và hoạt động bình thường, 3 lịch cũ vẫn hiển thị nguyên vẹn.

---

### Task 3: Màn hình Đặt phòng — Thêm 3 ô đánh dấu thiết bị *(chưa triển khai trong đợt này)*

- **File sửa:** `src/BookingForm.jsx`, `src/styles.css`
- **Thay đổi cụ thể:**
  1. Thêm nhóm 3 ô checkbox theo đúng thứ tự: `Máy chiếu`, `Micro`, `Bảng trắng`, mặc định không chọn ô nào.
  2. Gửi kèm `equipment` (mảng các mục đang chọn) trong payload `POST /api/bookings`.
  3. Đặt lại danh sách thiết bị về rỗng hoặc giữ trải nghiệm nhất quán sau khi đặt thành công; tuân thủ CSS/quy ước trong `AGENTS.md`.
- **Cách kiểm:**
  1. Mở màn "Đặt phòng": 3 ô đều chưa được tích.
  2. Tích "Micro" và "Máy chiếu", đặt phòng → payload gửi lên API chứa đủ 2 thiết bị và tạo lịch thành công.
  3. Không tích ô nào, đặt phòng → tạo lịch thành công.

---

### Task 4: Màn hình Lịch của tôi — Hiển thị dòng `"Cần: ..."` *(chưa triển khai trong đợt này)*

- **File sửa:** `src/MyBookings.jsx`, `src/styles.css`
- **Thay đổi cụ thể:**
  1. Trên thẻ lịch (`article.booking-card`), nếu `booking.equipment?.length > 0`, hiển thị dòng `Cần: {booking.equipment.join(', ')}` (đã đúng thứ tự `Máy chiếu, Micro, Bảng trắng`).
  2. Nếu không có thiết bị (mảng rỗng), không hiển thị dòng `"Cần"`.
  3. Đảm bảo sau khi "Đổi giờ" (`saveTimeChange`), thẻ cập nhật bằng `result.booking` vẫn giữ nguyên dòng `"Cần: ..."`.
- **Cách kiểm:**
  1. Thẻ lịch ở Tiêu chí 1 hiện đúng `"Cần: Máy chiếu, Micro"`.
  2. Thẻ lịch ở Tiêu chí 2 và các lịch cũ không có dòng `"Cần"`.
  3. Đổi giờ lịch ở Tiêu chí 1 → thẻ vẫn hiện `"Cần: Máy chiếu, Micro"`.

---

## Lịch sử duyệt plan (chỉnh sửa trước khi viết code)

1. **Sửa Task 1 (Migration cho `server/data.db` cũ):** Bản nháp ban đầu chỉ thêm `equipment TEXT` trong `CREATE TABLE IF NOT EXISTS bookings`. Khi duyệt đã phát hiện cách này sẽ không thêm cột nếu `server/data.db` đã tồn tại từ trước → đã sửa bắt buộc dùng `PRAGMA table_info(bookings)` + `ALTER TABLE bookings ADD COLUMN equipment TEXT` và bổ sung kịch bản kiểm tra trực tiếp trên `server/data.db` đã có sẵn 3 dòng cũ.
2. **Sửa Task 2 (Bảo toàn khi đổi giờ & chuẩn hóa thứ tự ở API):** Bản nháp ban đầu quên cập nhật `PATCH /api/bookings/:id/reschedule` để copy cột `equipment` sang dòng mới và chưa quy định chuẩn hóa thứ tự `['Máy chiếu', 'Micro', 'Bảng trắng']` khi client gửi ngược thứ tự (`['Micro', 'Máy chiếu']`) → đã bổ sung cả hai yêu cầu cùng kịch bản kiểm thử cụ thể vào Task 2 trước khi bắt đầu code.

## Điểm spec chưa nêu rõ (ghi lại để hỏi chị Linh, không sửa spec)

- Nếu API nhận danh sách có phần tử lặp lại (ví dụ `["Micro", "Micro"]`), nên tự khử trùng hay trả lỗi `400`? (Tạm thời trong Task 2 chọn khử trùng và chuẩn hóa thứ tự, chờ chị Linh xác nhận.)
- Nội dung câu báo lỗi cụ thể khi gửi thiết bị ngoài danh sách (ví dụ `"Tivi"`) chưa được spec ấn định chữ nguyên văn (tạm dùng `"Thiết bị không hợp lệ"` bằng tiếng Việt theo `AGENTS.md`).
