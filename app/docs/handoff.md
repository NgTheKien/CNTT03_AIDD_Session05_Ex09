# Bản bàn giao tính năng Đổi phòng (Hội thoại 1 → Hội thoại 2)

## 1. Bối cảnh & Mục tiêu
Phòng Mai sắp sửa máy chiếu nên người dùng cần chuyển lịch đặt phòng hiện có sang phòng khác mà **giữ nguyên ngày và khung giờ**. Ở Hội thoại 1, ta đã dựng xong giao diện đổi phòng trên màn **"Lịch của tôi"** (chưa lưu dữ liệu). Hội thoại 2 sẽ nối backend + lưu dữ liệu theo đúng quy tắc nghiệp vụ bên dưới.

## 2. Đã xong (và đã thử những gì)
- **Tệp đã sửa:** `src/MyBookings.jsx`
  - Tải song song `/api/bookings?owner=Nam` và `/api/rooms` khi mở màn "Lịch của tôi".
  - Thêm nút **"Đổi phòng"** bên cạnh **"Đổi giờ"** và **"Hủy lịch"** trên mỗi thẻ lịch (`.booking-card`).
  - Khi bấm **"Đổi phòng"**, mở form nội tuyến (`.booking-edit-form`) ngay trên thẻ, gồm:
    - Nhãn hiển thị ngày & khung giờ giữ nguyên.
    - Dropdown `<select>` liệt kê các phòng khác phòng hiện tại (`rooms.filter(r => r.id !== booking.roomId)` kèm sức chứa).
    - Hai nút **"Lưu phòng"** (`.btn-primary`) và **"Đóng"** (`.btn-secondary`).
  - Hàm `saveRoomChange` hiện mới là stub cho Hội thoại 1 (chưa gọi API lưu, chỉ hiện thông báo tạm `roomNotice`).
- **Đã thử nghiệm thực tế:**
  1. Chạy `npm run build` → build sạch (`dist/` tạo thành công, 0 lỗi).
  2. Chạy `npm run server` (`:5191`) và `npm run dev` (`:5190`), mở màn **"Lịch của tôi"**.
  3. Bấm **"Đổi phòng"** trên thẻ *"Demo cho khách"* (`Phòng Mai`) → xác nhận dropdown chỉ hiện `Phòng Sen (6 người)` và `Phòng Trúc (10 người)` (không hiện `Phòng Mai`).
  4. Chọn `Phòng Trúc (10 người)` và bấm **"Lưu phòng"** → hiện thông báo tạm, kiểm tra Network có 0 request lưu mới gửi đi, dữ liệu không bị thay đổi.
  5. Bấm **"Đóng"** → form đóng gọn, khôi phục 3 nút hành động (`Đổi phòng`, `Đổi giờ`, `Hủy lịch`).

## 3. Quy tắc nghiệp vụ bắt buộc
1. **Đổi phòng không sửa dòng cũ:** đánh dấu hủy dòng cũ (`UPDATE bookings SET cancelled_at = ? WHERE id = ? AND cancelled_at IS NULL` với `new Date().toISOString()`) và tạo dòng lịch mới (`INSERT INTO bookings (room_id, owner, title, date, start_time, end_time) VALUES (?, ?, ?, ?, ?, ?)`) trong **cùng một transaction SQLite** (`BEGIN` / `COMMIT` / `ROLLBACK`). Lịch mới giữ nguyên `owner`, `title`, `date`, `start_time`, `end_time`, chỉ thay `room_id` sang phòng đích mới.
2. **Phòng đích đã có người trong giờ đó thì báo lỗi, lịch cũ giữ nguyên:** trước khi tạo transaction hủy-và-tạo-mới, phải kiểm tra xem phòng đích có lịch chưa hủy nào giao thời gian không (`WHERE room_id = ? AND date = ? AND cancelled_at IS NULL AND start_time < ? AND end_time > ?`). Nếu trùng, trả về HTTP `409` với `{ error: 'Phòng đã có người đặt trong giờ này' }` và **không** cập nhật `cancelled_at` của lịch cũ, **không** chèn dòng mới.

## 4. Phần cần làm tiếp ở Hội thoại 2

### 4.1. Backend (`server/index.js`)
Thêm endpoint `PATCH /api/bookings/:id/change-room` (tương tự cấu trúc `PATCH /api/bookings/:id/reschedule`):
- Đọc JSON `{ roomId }` (ép sang `Number(roomId)`).
- Validate:
  - `roomId` hợp lệ và tồn tại trong bảng `rooms` (`SELECT id FROM rooms WHERE id = ?`) → nếu không, trả `400 { error: 'Thông tin chưa hợp lệ' }`.
  - Lấy lịch hiện tại `SELECT id, room_id, owner, title, date, start_time, end_time FROM bookings WHERE id = ? AND cancelled_at IS NULL` → nếu không tìm thấy, trả `404 { error: 'Không tìm thấy' }`.
  - Nếu `roomId === existing.room_id` → trả `400 { error: 'Vui lòng chọn phòng khác phòng hiện tại' }`.
  - Kiểm tra trùng lịch tại phòng đích:
    ```sql
    SELECT id FROM bookings
    WHERE room_id = ? AND date = ? AND cancelled_at IS NULL
      AND start_time < ? AND end_time > ?
    ```
    với tham số `(roomId, existing.date, existing.end_time, existing.start_time)`. Nếu có → trả `409 { error: 'Phòng đã có người đặt trong giờ này' }`.
- Thực hiện transaction `BEGIN` → `UPDATE bookings SET cancelled_at = ? WHERE id = ? AND cancelled_at IS NULL` (nếu `changes === 0` thì `ROLLBACK` và trả `404`) → `INSERT INTO bookings (room_id, owner, title, date, start_time, end_time) VALUES (?, ?, ?, ?, ?, ?)` → `COMMIT`.
- Truy vấn lại bản ghi mới bằng `${BOOKING_SELECT} WHERE b.id = ?` và trả về `200 { ok: true, booking }`.

### 4.2. Frontend (`src/MyBookings.jsx`)
- Chuyển `saveRoomChange` thành `async (event, booking)`:
  - Gọi `PATCH /api/bookings/${booking.id}/change-room` với body `{ roomId: Number(selectedNewRoomId) }`.
  - Bật `savingRoomId` trong lúc gọi API để disable nút tránh bấm đúp.
  - Nếu `!response.ok`: hiển thị `result.error || 'Không thể đổi phòng'` vào `roomError`, giữ nguyên danh sách `bookings` và giữ form mở để người dùng chọn phòng khác hoặc bấm Đóng.
  - Nếu thành công: thay thế phần tử có `item.id === booking.id` trong `bookings` bằng `result.booking` (sắp xếp theo `date`, `startTime`) và đóng form (`setChangingRoomId(null)`).
  - Xóa state/thông báo tạm `roomNotice` của Hội thoại 1.

### 4.3. Kiểm tra hoàn tất
- Chạy `npm run build` sạch không lỗi.
- Kiểm tra cú pháp `node --check server/index.js`.
