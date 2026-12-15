# Session 07 — Bài 08: Lập plan và làm hai task đầu

Triển khai theo quy trình Spec-driven development từ spec đã được chị Linh duyệt [`docs/specs/equipment-request.md`](./docs/specs/equipment-request.md) (giữ nguyên nguyên văn, không sửa trong lúc làm) và quy ước [`AGENTS.md`](./AGENTS.md).

## 1. Kế hoạch triển khai (`docs/plans/equipment-request.md`) & các điểm đã duyệt sửa trước khi code

Plan được lập theo đúng thứ tự **Dữ liệu (Task 1) → API (Task 2) → Màn hình (Task 3, Task 4)** và đã được duyệt, chỉnh sửa 2 chỗ quan trọng trước khi viết code:
1. **Task 1 — Migration an toàn cho `server/data.db` cũ:** Bổ sung kiểm tra `PRAGMA table_info(bookings)` + `ALTER TABLE bookings ADD COLUMN equipment TEXT` (thay vì chỉ sửa `CREATE TABLE IF NOT EXISTS`) và bổ sung kịch bản kiểm trực tiếp trên tệp `server/data.db` đã có sẵn 3 lịch cũ.
2. **Task 2 — Chuẩn hóa thứ tự & bảo toàn khi đổi giờ:** Bổ sung logic chuẩn hóa thứ tự về `['Máy chiếu', 'Micro', 'Bảng trắng']` khi client gửi ngược thứ tự (`['Micro', 'Máy chiếu']`), bổ sung copy cột `equipment` trong `PATCH /api/bookings/:id/reschedule`, và bổ sung đủ các kịch bản kiểm API trong mục *"Cách kiểm"*.

---

## 2. Kết quả triển khai và tự kiểm hai task đầu (kiểm đạt Task 1 mới làm Task 2)

| Task | Cách kiểm (trong plan) | Bạn đã làm gì | Thấy gì | Đạt? |
| --- | --- | --- | --- | --- |
| 1 — Dữ liệu (`server/db.js`) | Khởi tạo trước `server/data.db` có sẵn 3 lịch mẫu; áp dụng sửa `server/db.js`; chạy `npm run show:bookings` 2 lần trên chính DB cũ đó để kiểm cột `equipment`, giữ nguyên 3 dòng cũ và không lỗi trùng cột. | Chạy `node server/show-bookings.js` bản gốc để tạo sẵn `server/data.db` với 3 lịch cũ; sau đó sửa `server/db.js` thêm `equipment TEXT` + `PRAGMA table_info` / `ALTER TABLE`; chạy lại `npm run show:bookings` 2 lần liên tiếp (không xóa `data.db`). | Lần 1 thêm cột `equipment`, cả 3 lịch cũ (`Họp nhóm tuần`, `Demo cho khách`, `Phỏng vấn`) còn nguyên vẹn với `equipment: null`; lần 2 thoát mã 0 không báo lỗi trùng cột (ảnh `evidence/01-task1-db-migration-show-bookings.png`). | **Đạt** |
| 2 — API (`server/index.js`) | (1) `GET /api/bookings` trả 3 lịch cũ với `equipment: []`; (2) `POST` với `["Micro","Máy chiếu"]` trả `201` và chuẩn hóa `["Máy chiếu","Micro"]`; (3) `POST` không gửi `equipment` trả `201` và `[]`; (4) `POST` với `["Tivi"]` / `"Tivi"` trả `400`, không thêm dòng; (5) `PATCH /reschedule` giữ nguyên `equipment`; (6) `npm run build` và 3 màn cũ chạy bình thường. | Sau khi Task 1 đạt, sửa `server/index.js` thêm `ALLOWED_EQUIPMENT`, `parseEquipment`, lưu/đọc `equipment`, và copy `equipment` trong `reschedule`; chạy kiểm thử lần lượt toàn bộ 6 kịch bản API + `npm run show:bookings` + `npm run build` + mở kiểm tra cả 3 màn cũ trên `http://localhost:5190`. | Tất cả 6/6 kiểm tra đều PASS: 3 lịch cũ còn nguyên (`equipment: []`); lịch mới lưu đúng thứ tự `["Máy chiếu","Micro"]`; `"Tivi"` bị từ chối `400 {"error":"Thiết bị không hợp lệ"}` và không thêm dòng; `reschedule` tạo dòng `id=6` giữ nguyên `["Máy chiếu","Micro"]` và ghi `cancelled_at` cho dòng cũ `id=4`; `npm run build` thành công (1.10s) (ảnh `evidence/02-task2-api-verification-and-build.png`). | **Đạt** |

---

## 3. Kiểm tra dữ liệu cũ và 3 màn hình cũ

- **Dữ liệu cũ trong `server/data.db`:** 3 lịch ban đầu (`id=1` *Họp nhóm tuần*, `id=2` *Demo cho khách*, `id=3` *Phỏng vấn*) vẫn còn nguyên vẹn sau cả Task 1 và Task 2, API trả về bình thường với `equipment: []`.
- **3 màn cũ vẫn chạy bình thường** (chưa sửa UI vì mới triển khai 2 task đầu):
  - Màn **Phòng họp**: hiện đủ 3 thẻ phòng (ảnh `evidence/03-existing-screen-rooms.png`).
  - Màn **Đặt phòng**: tải form đầy đủ không lỗi (ảnh `evidence/04-existing-screen-booking-form.png`).
  - Màn **Lịch của tôi**: hiện đủ các lịch của Nam từ `server/data.db` (ảnh `evidence/05-existing-screen-my-bookings.png`).

---

## 4. Điểm spec chưa nêu rõ (ghi lại để hỏi chị Linh, không sửa spec)

- Nếu API nhận danh sách trùng phần tử (ví dụ `["Micro", "Micro"]`), nên tự khử trùng hay trả lỗi `400`?
- Câu thông báo lỗi tiếng Việt cụ thể khi từ chối thiết bị ngoài danh sách (hiện dùng `"Thiết bị không hợp lệ"`).

---

## 5. Bằng chứng trong `evidence/`

- `evidence/01-task1-db-migration-show-bookings.png`: Kiểm tra Task 1 — migration trực tiếp trên `server/data.db` cũ còn nguyên 3 lịch và chạy lại lần 2 không lỗi.
- `evidence/02-task2-api-verification-and-build.png`: Kiểm tra Task 2 — toàn bộ kiểm thử API (`GET`, `POST` hợp lệ/rỗng/không hợp lệ `"Tivi"`, `PATCH /reschedule`), `npm run show:bookings` và `npm run build`.
- `evidence/03-existing-screen-rooms.png`: Màn cũ "Phòng họp" chạy bình thường.
- `evidence/04-existing-screen-booking-form.png`: Màn cũ "Đặt phòng" chạy bình thường.
- `evidence/05-existing-screen-my-bookings.png`: Màn cũ "Lịch của tôi" hiển thị đúng dữ liệu cũ.
