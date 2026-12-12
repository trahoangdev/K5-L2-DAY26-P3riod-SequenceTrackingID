# Bàn giao của Long — khúc 9–15

Nguồn: bản làm việc `nop_bai/p1/3.json` sau kiểm chéo ngày 12/12/2026.
Task cá nhân: http://localhost:8080/tasks/14/jobs/14. Task ghép QC: http://localhost:8080/tasks/15/jobs/15.

Đây là danh sách chuẩn bị đối chiếu, chưa cấp gid. Số thứ tự trong bảng, ID server và ID hiển thị CVAT đều không thay gid của nhóm.

## Nhận từ Quốc Anh tại frame 9

13 vật trong bản Long. Cần đối chiếu cùng một vật trên ảnh/point cloud trước khi nhận hoặc giao mã.

| Lớp | Tâm XY (m) | Dài × rộng × cao (m) | Gid |
| --- | --- | --- | --- |
| Car | (15.81, 6.11) | 3.69 × 1.62 × 1.39 | Chờ bàn giao |
| Car | (23.83, 6.13) | 4.04 × 1.89 × 1.77 | Chờ bàn giao |
| Car | (32.01, 6.26) | 5.29 × 1.76 × 1.87 | Chờ bàn giao |
| Cyclist | (20.41, 4.25) | 1.98 × 0.68 × 1.72 | Chờ bàn giao |
| Pedestrian | (14.72, -6.01) | 0.72 × 0.60 × 1.71 | Chờ bàn giao |
| Pedestrian | (15.05, -5.14) | 0.72 × 0.60 × 1.84 | Chờ bàn giao |
| Pedestrian | (23.02, 8.56) | 0.72 × 0.60 × 1.71 | Chờ bàn giao |
| Pedestrian | (23.17, 7.82) | 0.72 × 0.60 × 1.71 | Chờ bàn giao |
| Pedestrian | (33.02, -3.80) | 0.72 × 0.60 × 1.71 | Chờ bàn giao |
| Pedestrian | (33.17, -5.25) | 0.72 × 0.60 × 1.71 | Chờ bàn giao |
| Pedestrian | (33.36, -4.65) | 0.72 × 0.60 × 1.71 | Chờ bàn giao |
| Truck | (35.73, 0.42) | 12.00 × 2.80 × 2.60 | Chờ bàn giao |
| Van | (33.22, 3.50) | 5.03 × 2.21 × 2.20 | Chờ bàn giao |

## Giao cho Quốc Chung tại frame 15

10 vật trong bản Long. Cần đối chiếu cùng một vật trên ảnh/point cloud trước khi nhận hoặc giao mã.

| Lớp | Tâm XY (m) | Dài × rộng × cao (m) | Gid |
| --- | --- | --- | --- |
| Car | (23.52, 6.23) | 4.04 × 1.89 × 1.77 | Chờ bàn giao |
| Car | (31.99, 6.76) | 5.29 × 1.76 × 1.87 | Chờ bàn giao |
| Pedestrian | (23.46, -8.85) | 0.72 × 0.60 × 1.83 | Chờ bàn giao |
| Pedestrian | (24.48, 8.31) | 0.72 × 0.60 × 1.71 | Chờ bàn giao |
| Pedestrian | (24.52, 8.84) | 0.72 × 0.60 × 1.71 | Chờ bàn giao |
| Pedestrian | (30.78, -3.47) | 0.60 × 0.66 × 1.84 | Chờ bàn giao |
| Pedestrian | (31.01, -5.09) | 0.87 × 0.84 × 1.99 | Chờ bàn giao |
| Pedestrian | (31.13, -4.24) | 0.60 × 0.60 × 1.92 | Chờ bàn giao |
| Truck | (41.22, 0.48) | 12.00 × 2.80 × 2.60 | Chờ bàn giao |
| Van | (27.35, 3.67) | 5.03 × 2.21 × 2.20 | Chờ bàn giao |

## Các điểm cần thống nhất trước khi cấp ID

- Frame 9: kích thước Car đen gần (32.0, 6.3) còn khác giữa Anh và Long. Lớp Van, kích thước Cyclist và năm Pedestrian thiếu trước đây đã được đối chiếu.
- Frame 15: Chung còn thiếu hai người bên trái; kích thước người sát mép phải và Truck chưa thống nhất.
- Người sát mép phải không có khối P1 ở frame 9 vì chưa đủ điểm, nhưng có từ 10. Cần xem cả đoạn trước frame 9 để nhận ra vật đã có hay mới; không tự cấp gid mới chỉ vì nó vắng ở frame gối.
- Trà cấp số đầu tiên, Anh bàn giao cho Long, Long ghi sổ SO_ID.csv và giao cho Chung. Gid mới chỉ cấp sau khi đối chiếu sổ, không lấy số trong CVAT để điền tự động.
- Chưa tạo tệp P2 hoặc điền số giả vào SO_ID.csv. Sau khi nhóm chốt P1, dựng P2 từ bản ghép đã chốt và cập nhật sổ đúng 6 cột.
