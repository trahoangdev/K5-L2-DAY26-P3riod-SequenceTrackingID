# Bàn giao Phase 2 của Long — khúc 9–15

Nguồn gid 1–17: SO_ID.csv do Trà cấp tại `6c36693`. Đã pull và kiểm chéo với bản P2 của Quốc Anh tại `b86cf35`. Long không phát sinh gid mới trong khúc 9–15.

Task P2: http://localhost:8080/tasks/16/jobs/16. Bản làm việc sau kiểm chéo: `nop_bai/p2/3.json`; bản độc lập trước kiểm chéo: `nop_bai/p2/goc/3.json` (giữ nguyên). Toàn bộ P1 đã khóa.

## Nhận từ Quốc Anh tại frame 9

13 vật hiện tại frame 9.

| gid | Lớp | Tâm XY (m) | Dài × rộng × cao (m) |
| ---: | --- | --- | --- |
| 1 | Car | (15.95, 6.15) | 4.12 × 1.71 × 1.42 |
| 2 | Car | (23.97, 6.07) | 4.23 × 1.76 × 1.61 |
| 3 | Car | (32.01, 6.26) | 4.12 × 1.78 × 1.33 |
| 4 | Van | (33.15, 3.53) | 4.76 × 1.94 × 1.98 |
| 5 | Truck | (35.51, 0.38) | 12.00 × 2.55 × 2.98 |
| 6 | Cyclist | (20.35, 4.07) | 1.98 × 0.68 × 1.72 |
| 8 | Pedestrian | (14.71, -6.07) | 0.72 × 0.60 × 1.71 |
| 11 | Pedestrian | (15.09, -4.96) | 0.72 × 0.60 × 1.84 |
| 13 | Pedestrian | (23.10, 7.98) | 0.72 × 0.60 × 1.71 |
| 14 | Pedestrian | (23.11, 8.61) | 0.72 × 0.60 × 1.71 |
| 15 | Pedestrian | (33.02, -3.80) | 0.72 × 0.60 × 1.71 |
| 16 | Pedestrian | (33.17, -5.25) | 0.72 × 0.60 × 1.71 |
| 17 | Pedestrian | (33.36, -4.65) | 0.72 × 0.60 × 1.71 |

## Giao cho Quốc Chung tại frame 15

10 vật hiện tại frame 15.

| gid | Lớp | Tâm XY (m) | Dài × rộng × cao (m) |
| ---: | --- | --- | --- |
| 2 | Car | (23.52, 6.23) | 4.23 × 1.76 × 1.61 |
| 3 | Car | (31.99, 6.76) | 4.12 × 1.78 × 1.33 |
| 4 | Van | (27.35, 3.67) | 4.76 × 1.94 × 1.98 |
| 5 | Truck | (41.22, 0.48) | 12.00 × 2.55 × 2.98 |
| 12 | Pedestrian | (23.46, -8.85) | 0.72 × 0.60 × 1.85 |
| 13 | Pedestrian | (24.48, 8.31) | 0.72 × 0.60 × 1.71 |
| 14 | Pedestrian | (24.52, 8.84) | 0.72 × 0.60 × 1.71 |
| 15 | Pedestrian | (30.78, -3.47) | 0.72 × 0.60 × 1.71 |
| 16 | Pedestrian | (31.01, -5.09) | 0.72 × 0.60 × 1.71 |
| 17 | Pedestrian | (31.13, -4.24) | 0.72 × 0.60 × 1.71 |

## Kiểm chéo và lưu ý

- Frame 9 đã đối chiếu trực tiếp `p2/2.json` với `p2/3.json`: 13 gid, cùng lớp, tâm XY lệch dưới 0.25 m, kích thước khớp. Công cụ so sánh không còn dòng bất đồng.
- Bản độc lập ban đầu của Long có kích thước khác ở gid 15/16/17 và có thêm Q cho gid 12 tại frame 9. Bản làm việc đã đồng bộ kích thước theo bản Anh, giữ kích thước ổn định trong Track, và bỏ keyframe Q9 tự thêm.
- Gid 12 vắng ở frame 9, hiện lại từ frame 10 trong cùng danh tính đã có từ khúc trước. Long giữ nguyên **gid 12**, không cấp số mới; Track của Long bắt đầu ở 10 và hiện đến 15.
- Frame 15 giao 10 gid: **2, 3, 4, 5, 12, 13, 14, 15, 16, 17**. Chung cần giữ các mã và đối chiếu kích thước theo bảng, không dùng lại kích thước P1 khác nhau giữa các khung cho cùng một Track P2.
- Gid 8 chỉ có một frame trong khúc Long nên giữ Shape có gid=8; các vật còn lại là 13 Track. Các Track có Outside ở keyframe kế sau đoạn gán để không kéo dài sang khúc chưa nối.
- Đã ghi **gid 18** cho Car mới của STT 4 tại frame 19–24 trong SO_ID.csv. Mã này không thuộc phần gán của Long.
- Bản `goc/3.json` P2 là ảnh chụp trước kiểm chéo, SHA256 `7c5c8cef52edffd7b2a7b22607ee1da1775bbbc70cb16dae3cd01d8e6c5ad2cd`; khác với bản làm việc sau sửa là chủ ý của quy trình giữ bản gốc.
- Chưa kết luận cả nhóm đã hoàn tất P2; còn cần bản của STT 1/4 và ghép kiểm tra toàn chuỗi.
