# Biên bản kiểm chéo

| Phase | Người kiểm → chủ khúc | Frame | Vật | Vấn đề | Đã sửa |
|---|---|---|---|---|---|
| P1 | STT 2 ↔ STT 1 (frame gối) | 4 | Xe tại x≈37.7, y≈3.5 | Khác lớp: STT 1 gán Van (dài 4.76, cao 1.98), STT 2 gán Car (dài 3.54, cao 1.53). Xem lại ảnh camera để chốt một lớp | Đã sửa (chốt Van theo ảnh camera; cập nhật STT 2 khung 4–9 sang Van 4.76×1.94×1.98 m) |
| P1 | STT 1 → STT 2 (frame gối) | 4 | Xe buýt/Truck tại x≈30–32, y≈0.3 | Cùng một xe nhưng STT 2 vẽ dài 7.05 m, cao 2.47 m (STT 1: 12.0 m, 2.98 m), tâm lệch ~2.5 m. Xe buýt lớn: kéo dài khối, kiểm tra uncertain = có | Đã sửa (cập nhật STT 2 khung 4–9 dài 12.0×2.55×2.98 m, giữ mặt đuôi khớp LiDAR, uncertain = có) |
| P1 | STT 1 → STT 2 (frame gối) | 4 | Car tại x≈32.0, y≈6.3 | STT 2 thiếu khối (STT 1 có, 4.12 × 1.78 m). Kiểm tra lại cả frame 4–9 | Đã sửa (bổ sung Car 4.12×1.78×1.33 m cho STT 2 ở frame 4–9; đồng thời căn lại Car 15.95 và 23.97) |
| P1 | STT 2 → STT 1 (frame gối) | 4 | Car tại x≈40.0, y≈6.0 | Cách xe ghi hình ~40.4 m, vượt ngưỡng 40 m của GUIDELINE: không gán | Đã sửa (gỡ khối Car r≈40.44–40.47 m khỏi `nop_bai/p1/1.json` ở frame 1–4) |
| P1 | STT 1 → STT 2 (frame gối) | 4–9 | Pedestrian (hầu hết) | Khối STT 2 dài 1.00 × rộng 0.78 m, lệch > 15% so với STT 1 (~0.7 × 0.6) và chuẩn 0.6 × 0.6: thu lại cho ôm sát | Đã sửa (thu gọn khối Pedestrian của STT 2 khung 4–9 về ~0.72×0.60 m, khớp STT 1 tại frame 4) |
| P1 | STT 1 → STT 2 (frame gối) | 4–9 | Cyclist tại x≈22–25, y≈4.2 | STT 2 vẽ 1.19 × 0.85 × 1.22 m (thiếu dài, thiếu cao; STT 1: 1.98 × 0.68 × 1.72), kích thước không đồng nhất giữa các frame | Đã sửa (đồng bộ Cyclist của STT 2 khung 4–9 thành 1.98×0.68×1.72 m) |
| P1 | STT 3 ↔ STT 4 (đối chiếu camera/PCD) | 15 | Car tại (31.99, 6.76) | Có trong 4.json, thiếu trong bản Long; camera thấy xe sau van bị che một phần, khối Chung có 79 điểm. Long bổ sung đúng vật | Chưa |
| P1 | STT 3 ↔ STT 4 (đối chiếu camera/PCD) | 15 | Pedestrian tại (23.47, -8.69) của Long | Camera thấy người bị cắt mép phải; khối Long có 163 điểm, Chung thiếu. Long cần Q=false và kiểm truncated=có, occlusion riêng; Chung bổ sung | Chưa |
| P1 | STT 3 ↔ STT 4 (đối chiếu kỹ thuật) | 15 | Pedestrian tại (31.13, -4.24) của Chung | Ứng viên Long–Chung lệch rộng 19.7%, vượt 15%; tâm cách 0.047 m. Cần soi và thống nhất kích thước | Chưa |
| P1 | STT 3 ↔ STT 4 (đối chiếu kỹ thuật) | 15 | Pedestrian tại (30.78, -3.47) của Chung | Ứng viên Long–Chung lệch dài 50.1%, vượt 15%; tâm cách 0.222 m. Cần soi và thống nhất kích thước | Chưa |
| P1 | STT 3 ↔ STT 4 (đối chiếu thuộc tính) | 15 | Truck/xe buýt lớn | Bản Chung uncertain=có, bản Long uncertain=không; kích thước/hướng của hai ứng viên trong ngưỡng. Cần đồng bộ quyết định nhóm | Chưa |
| P1 | STT 3 → STT 4 (đối chiếu kỹ thuật, chờ chủ khúc sửa) | 21–24 | Truck/xe buýt lớn | Khoảng cách XY tới phần gần nhất của khối lần lượt 41.04/41.51/42.90/43.91 m, vượt 40 m. Kiểm phạm vi gán theo guideline | Chưa |
| P1 | STT 3 tự rà soát (camera/PCD) | 9–13 | Nhóm ba Pedestrian phía trước bên phải | Camera thấy ba người; cloud frame 9 có ba cụm tại x≈33 m, các vùng kiểm có 54/44/32 điểm. Long mới có Track từ 14; cần gán bổ sung 9–13 | Chưa |
| P1 | STT 3 tự rà soát (PCD) | 9 | Pedestrian tại (22.055, -9.185) | Khối đang vẽ chỉ chứa 3 điểm; kiểm lại vị trí/kích thước và vật tương ứng trước khi quyết định có gán | Chưa |
| P1 | STT 3 ↔ STT 4 (đề xuất từ camera, chờ nhóm chốt) | 15 và khúc tiếp theo | Xe xanh tại (27.37, 3.73) | Ảnh thấy van/minibus thân cao, cửa sổ dọc hông; đề xuất Van theo guideline, thay Car ở hai bản. Quốc Anh ghi quyết định nhóm khi chốt | Chưa |
| P1 | STT 3 → STT 4 (camera) | 20–22 | Xe van màu xanh sát mép trái | Bị cắt mép ảnh nhưng truncated vẫn không; cần chủ khúc cập nhật có ở frame bị cắt | Chưa |
| P1 | STT 3 → STT 4 (camera) | 16–19 | Sedan đen đỗ trước van | Cần rà truncated: xe bị cắt mép trái ở phần này nhưng bản Chung đang không. Phân biệt với occlusion khi van che xe | Chưa |
| P1 | STT 2 ↔ STT 3 (đối chiếu kỹ thuật/camera/PCD) | 9 | 5 Pedestrian ở vỉa hè trái và phía trước bên phải | Bản Anh có hai người gần (23.1, 8.6)/(23.1, 8.0) và ba người gần x=33, y=-3.8 đến -5.3; Long thiếu. Khối Anh có 92/71/33/45/54 điểm; Long cần tự gán bổ sung | Chưa |
| P1 | STT 3 ↔ STT 4 (camera/PCD, rà bổ sung) | 15 | Hai người đứng vỉa hè trái, quanh x=24–25, y=8–9 | Cả hai bản đều bỏ sót; camera nhìn thấy hai người, vùng cloud tương ứng có 85/108 điểm. Danh sách kiểm frame 15 cập nhật từ hợp 8 vật lên 10 vật dự kiến | Chưa |
| P1 | STT 2 ↔ STT 3 (đối chiếu kích thước) | 9 | Pedestrian, Cyclist và hai xe gần các vị trí đã ghi trong tài liệu | Có 4 cặp vượt 15%: chiều cao người 18.8%, dài/cao Cyclist 37.6%/15.6%, cao Car 15.8%, dài/cao xe xanh 42.0%/44.2%. Hai chủ khúc đối chiếu và sửa | Chưa |

Chi tiết nguồn và giới hạn kiểm tra: [Đối chiếu frame 15 và khúc 15–24](docs/DOI_CHIEU_FRAME15.md). Long đã cho phép trợ lý kiểm trực quan camera/point cloud; các dòng ghi rõ phương pháp, mọi vấn đề vẫn ở trạng thái chưa sửa vào nhãn.
