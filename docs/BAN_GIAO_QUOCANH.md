# Bàn giao của Quốc Anh — khúc 4–9 (Phase 2)

Nguồn: `nop_bai/p1/nhom.json` (commit `a401298 Phase 1`). Frame 4 lấy theo STT 1, frame 5–9 theo bản STT 2. Các vật được nối với nhau bằng khối gần nhất cùng lớp (tâm lệch tối đa 2 m mỗi frame, như `tools/ghep.py`). Cần kiểm lại trên CVAT bằng **Color by → Instance** trước khi điền `gid`.

Cột `gid` theo [SO_ID.csv](../SO_ID.csv) do STT 1 cấp (commit `6c36693`): gid trùng số thứ tự trong bảng. Khúc 4–9 có **17 vật, cả 17 đều đã xuất hiện trong khúc 0–4**, nên dự kiến STT 2 **không cần cấp `gid` mới**, chỉ nhận lại `gid` của STT 1 rồi giao 13 vật còn ở frame 9 cho STT 3.

| # | Lớp | Tâm XY frame 4 (m) | Tâm XY frame 9 (m) | Có mặt trong khúc | Dài × rộng × cao (m) | gid | Việc cần làm |
| --: | --- | --- | --- | --- | --- | --- | --- |
| 1 | Car | (15.95, 6.15) | (15.95, 6.15) | 4–9 | 4.12 × 1.71 × 1.42 | 1 | Giao cho STT 3 ở frame 9 |
| 2 | Car | (23.97, 6.07) | (23.97, 6.07) | 4–9 | 4.23 × 1.76 × 1.61 | 2 | Giao cho STT 3 ở frame 9 |
| 3 | Car | (32.01, 6.26) | (32.01, 6.26) | 4–9 | 4.12 × 1.78 × 1.33 | 3 | Giao cho STT 3 ở frame 9 |
| 4 | Van | (37.67, 3.48) | (33.15, 3.53) | 4–9 | 4.76 × 1.94 × 1.98 | 4 | Giao cho STT 3 ở frame 9 |
| 5 | Truck | (31.75, 0.38) | (35.51, 0.38) | 4–9 | 12.00 × 2.55 × 2.98 | 5 | Giao cho STT 3 ở frame 9 |
| 6 | Cyclist | (25.56, 4.16) | (20.35, 4.07) | 4–9 | 1.98 × 0.68 × 1.72 | 6 | Giao cho STT 3 ở frame 9 |
| 7 | Pedestrian | (12.72, -8.25) | — | 4–4 | 0.74 × 0.60 × 1.76 | 7 | Rời vùng gán sau frame 4: đặt Outside (`O`) ở frame 5 |
| 8 | Pedestrian | (13.12, -6.03) | (14.71, -6.07) | 4–9 | 0.72 × 0.60 × 1.71 | 8 | Giao cho STT 3 ở frame 9. Đang bật `Q` ở frame 9: tắt nếu frame đó vẫn thấy rõ vật |
| 9 | Pedestrian | (13.17, -6.85) | — | 4–8 | 0.72 × 0.60 × 1.84 | 9 | Rời vùng gán sau frame 8: đặt Outside (`O`) ở frame 9. Đang bật `Q` ở frame 8: tắt nếu frame đó vẫn thấy rõ vật |
| 10 | Pedestrian | (13.20, -7.48) | — | 4–6 | 0.72 × 0.60 × 1.85 | 10 | Rời vùng gán sau frame 6: đặt Outside (`O`) ở frame 7. Đang bật `Q` ở frame 6: tắt nếu frame đó vẫn thấy rõ vật |
| 11 | Pedestrian | (13.35, -4.99) | (15.09, -4.96) | 4–9 | 0.72 × 0.60 × 1.84 | 11 | Giao cho STT 3 ở frame 9. Đang bật `Q` ở frame 9: tắt nếu frame đó vẫn thấy rõ vật |
| 12 | Pedestrian | — | — | 5–8 | 0.72 × 0.60 × 1.85 | 12 | Không có ở frame 4 (dưới 10 điểm), hiện lại frame 5 tại (20.99, -8.97); frame 3 của STT 1 tại (20.44, -9.25). Dùng lại gid STT 1 cấp cho người này. Đang bật `Q` ở frame 6, 7, 8: tắt nếu frame đó vẫn thấy rõ vật |
| 13 | Pedestrian | (21.98, 8.05) | (23.10, 7.98) | 4–9 | 0.72 × 0.60 × 1.71 | 13 | Giao cho STT 3 ở frame 9. Đang bật `Q` ở frame 9: tắt nếu frame đó vẫn thấy rõ vật |
| 14 | Pedestrian | (21.99, 8.62) | (23.11, 8.61) | 4–9 | 0.72 × 0.60 × 1.71 | 14 | Giao cho STT 3 ở frame 9 |
| 15 | Pedestrian | (34.67, -3.86) | (33.02, -3.80) | 4–9 | 0.72 × 0.60 × 1.71 | 15 | Giao cho STT 3 ở frame 9 |
| 16 | Pedestrian | (34.89, -5.24) | (33.17, -5.25) | 4–9 | 0.72 × 0.60 × 1.71 | 16 | Giao cho STT 3 ở frame 9 |
| 17 | Pedestrian | (34.91, -4.74) | (33.36, -4.65) | 4–9 | 0.72 × 0.60 × 1.71 | 17 | Giao cho STT 3 ở frame 9. Đang bật `Q` ở frame 5, 6, 7, 8, 9: tắt nếu frame đó vẫn thấy rõ vật |

## Đối chiếu với danh sách nhận của Long

Mười ba vật có mặt ở frame 9 trong bảng trên khớp với 13 vật trong [BAN_GIAO_LONG.md](BAN_GIAO_LONG.md) (cùng lớp, tâm lệch dưới 0.25 m). Khi STT 1 cấp `gid`, điền cùng số vào cột `Gid` của bảng "Nhận từ Quốc Anh tại frame 9" ở tệp của Long.

## Thứ tự làm trên CVAT (task P2)

1. `gid` đã có trong cột `gid` ở bảng trên (STT 1 cấp, commit `6c36693`).
2. Với từng vật: `M` → bấm khối ở frame 4, 5, …, frame cuối trong khúc → `M` để gộp thành Track.
3. Điền `gid` cho Track; vật rời vùng thì đặt Outside (`O`) ở frame đầu tiên không còn thấy.
4. Tắt `Q` ở các khối ghi trong cột "Việc cần làm" nếu vật vẫn thấy rõ (bản P1 bật `Q` nhầm khi `occlusion = 0`).
5. Bật **Color by → Instance**, tua frame 4–9, xem không vật nào đổi màu.
6. `Ctrl+S`, Backup Task, lấy `annotations.json` → `nop_bai/p2/2.json` và chép một bản y hệt vào `nop_bai/p2/goc/2.json`.
