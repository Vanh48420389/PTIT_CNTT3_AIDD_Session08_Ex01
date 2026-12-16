# Session 08 — Bài 1: Từ plan đến bản 0.1 trên mạng (`v0.1`)

Tiếp nối repo Session 07 ([`docs/specs/equipment-request.md`](./docs/specs/equipment-request.md), [`docs/plans/equipment-request.md`](./docs/plans/equipment-request.md), [`AGENTS.md`](./AGENTS.md)), hoàn thiện toàn bộ 4 task theo từng commit độc lập, đóng gói chạy **1 tiến trình Node duy nhất** trên cổng `PORT`, viết hướng dẫn deploy + rollback và gắn tag `v0.1`.

## 1. Lịch sử triển khai theo từng task (commit riêng mỗi task)

- **Task 1 (Dữ liệu — `server/db.js`) & Task 2 (API — `server/index.js`):** Hoàn thành từ Session 07 (`77eb245`), hỗ trợ migration `equipment TEXT`, validate `['Máy chiếu', 'Micro', 'Bảng trắng']` và bảo toàn thiết bị khi đổi giờ.
- **Task 3 (Màn Đặt phòng — `src/BookingForm.jsx`, `src/styles.css`):** Commit `674be2f` — thêm 3 ô chọn thiết bị mặc định không tích, gửi `equipment` lên `POST /api/bookings` và đặt lại sau khi đặt thành công.
- **Task 4 (Màn Lịch của tôi — `src/MyBookings.jsx`, `src/styles.css`):** Commit `75453b6` — hiển thị dòng `Cần: ...` khi có thiết bị, ẩn khi không chọn, giữ nguyên sau khi đổi giờ.
- **Chuẩn bị bản chạy thật (`package.json`, `.node-version`, `server/index.js`, `src/main.jsx`, `docs/deploy.md`):** Commit `4e11006` — `npm run build` rồi `npm start` chạy cả giao diện tĩnh (`dist/`) lẫn API (`/api/*`) trên biến môi trường `PORT`, kèm lưu ý giới hạn dữ liệu SQLite ở chân trang và tài liệu triển khai/rollback.

## 2. Chạy thử bản sản phẩm 1 tiến trình ở máy

```bash
npm install
npm run build
PORT=4191 npm start
```

Mở `http://localhost:4191` để dùng cả giao diện và API.

## 3. Tài liệu nộp bài

- Spec đã duyệt: [`docs/specs/equipment-request.md`](./docs/specs/equipment-request.md)
- Plan triển khai: [`docs/plans/equipment-request.md`](./docs/plans/equipment-request.md)
- Hướng dẫn triển khai & rollback: [`docs/deploy.md`](./docs/deploy.md)
- Nhật ký bản 0.1 & bảng kiểm tiêu chí: [`release-log.md`](./release-log.md)
- Tag phát hành: `v0.1`
