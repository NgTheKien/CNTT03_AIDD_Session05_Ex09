# CNTT03 - AIDD Session 05 - Ex09: Đổi phòng qua hai hội thoại

## 1. Tổng quan quy trình hai hội thoại

- **Hội thoại 1 (Dựng UI, chưa lưu):** Bổ sung nút **"Đổi phòng"** và form nội tuyến chọn phòng mới ngay trên mỗi thẻ lịch trong `app/src/MyBookings.jsx` (lọc bỏ phòng hiện tại, giữ nguyên ngày/giờ, chưa gọi API lưu). Bằng chứng: [session1-change-room-ui.png](evidence/session1-change-room-ui.png).
- **Bản bàn giao:** [app/docs/handoff.md](app/docs/handoff.md) — ghi rõ phần đã xong kèm các bước đã thử nghiệm thực tế, đầy đủ 2 quy tắc nghiệp vụ bắt buộc và hợp đồng kỹ thuật cho Hội thoại 2.
- **Hội thoại 2 (Đọc `docs/handoff.md` và làm tiếp):** Cài đặt endpoint `PATCH /api/bookings/:id/change-room` trong `app/server/index.js` và nối `saveRoomChange` trong `app/src/MyBookings.jsx`.

## 2. Kết quả kiểm thử hai trường hợp & dữ liệu

| Trường hợp | Thao tác kiểm thử | Kết quả UI & API | Bằng chứng |
|---|---|---|---|
| **Thành công** | Đổi *"Demo cho khách"* (`id=2`, `Phòng Mai`, `2026-12-15`, `14:00–15:30`) sang `Phòng Trúc` | `PATCH /api/bookings/2/change-room` → `200 OK`; thẻ cập nhật sang `Phòng Trúc`; DB đánh dấu `cancelled_at` ở `id=2` và tạo dòng mới `id=4` | [session2-change-room-success.png](evidence/session2-change-room-success.png), [session2-show-bookings.txt](evidence/session2-show-bookings.txt) |
| **Trùng phòng đích** | Đổi *"Họp chuẩn bị"* (`id=5`, `Phòng Sen`, `2026-12-14`, `13:30–14:30`) sang `Phòng Trúc` (trùng lịch *"Phỏng vấn"* `id=3` của Hà) | `PATCH /api/bookings/5/change-room` → `409 Conflict`; hiện lỗi `"Phòng đã có người đặt trong giờ này"`; lịch cũ `id=5` giữ nguyên `Phòng Sen` (`cancelled_at = null`) | [session2-change-room-clash.png](evidence/session2-change-room-clash.png), [session2-show-bookings.txt](evidence/session2-show-bookings.txt) |

### Dữ liệu `npm run show:bookings` sau cả hai bài kiểm thử
```text
┌─────────┬────┬─────────┬───────┬──────────────────┬──────────────┬────────────┬──────────┬────────────────────────────┐
│ (index) │ id │ room_id │ owner │ title            │ date         │ start_time │ end_time │ cancelled_at               │
├─────────┼────┼─────────┼───────┼──────────────────┼──────────────┼────────────┼──────────┼────────────────────────────┤
│ 0       │ 1  │ 1       │ 'Nam' │ 'Họp nhóm tuần'  │ '2026-12-14' │ '09:00'    │ '10:00'  │ null                       │
│ 1       │ 2  │ 3       │ 'Nam' │ 'Demo cho khách' │ '2026-12-15' │ '14:00'    │ '15:30'  │ '2026-12-11T08:25:08.836Z' │
│ 2       │ 3  │ 2       │ 'Hà'  │ 'Phỏng vấn'      │ '2026-12-14' │ '13:30'    │ '14:30'  │ null                       │
│ 3       │ 4  │ 2       │ 'Nam' │ 'Demo cho khách' │ '2026-12-15' │ '14:00'    │ '15:30'  │ null                       │
│ 4       │ 5  │ 1       │ 'Nam' │ 'Họp chuẩn bị'   │ '2026-12-14' │ '13:30'    │ '14:30'  │ null                       │
└─────────┴────┴─────────┴───────┴──────────────────┴──────────────┴────────────┴──────────┴────────────────────────────┘
```

## 3. Cấu trúc thư mục

- `app/` — Sản phẩm đã hoàn thiện (gồm `app/docs/handoff.md`).
- `ai-log.md` — Nhật ký giao việc theo mẫu.
- `evidence/` — Ảnh chụp màn hình Hội thoại 1, Hội thoại 2 (thành công & trùng) và đầu ra `show:bookings`.
