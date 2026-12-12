# Báo cáo cá nhân — Đỗ Tuấn Long - 2A202604066

> Bản nháp để Long duyệt, ngày 12/12/2026. Số liệu lấy từ các tệp trong repo; phần tự đánh giá và các điểm cần xác nhận ở cuối chưa được coi là nội dung đã chốt.

## 1. Thông tin thành viên

- Họ tên: Đỗ Tuấn Long
- MSSV: 2A202604066
- Email: itslongforwork@gmail.com
- STT trong nhóm (khớp `3.json`): 3
- Khúc phụ trách (frame): 9–15
- Vai trò trong nhóm: Giữ sổ ID

## 2. Phần việc phụ trách

Long là STT 3, phụ trách gán nhãn và tracking frame **9–15**, gồm frame gối **9** với Quốc Anh và **15** với Quốc Chung. Vai trò chính là giữ [SO_ID.csv](../../SO_ID.csv) đúng 6 cột, nhận và bàn giao `gid`, soát trùng ID hoặc đổi lớp, đồng thời kiểm chéo khúc **15–24** của Chung.

Long đã thao tác trên toàn chuỗi 0–24; phần đóng góp trực tiếp của Long vào bản ghép là frame 10–15.

## 3. Đóng góp cụ thể

### Hiệu chỉnh và thống nhất guideline

Thực hiện theo các quy ước trong [QUYET_DINH.md](../../QUYET_DINH.md): xe xanh thân cao thuộc `Van`; xe buýt lớn thuộc `Truck`, dài 12 m và `uncertain=có`; chỉ gán vật đáp ứng điều kiện camera, phạm vi 40 m và số điểm LiDAR. Phân biệt thuộc tính `occlusion=0/1/2`, nút Occluded (`Q`), Outside (`O`) và `truncated`.

### Phase 1 — cuboid

Bản gốc [goc/3.json](../../nop_bai/p1/goc/3.json) có **48 lượt khối** trong khúc 9–15. Sau kiểm chéo, bản làm việc [3.json](../../nop_bai/p1/3.json) có **83 lượt khối**. Một vật xuất hiện ở nhiều frame được tính một lượt ở mỗi frame, nên các số này không phải số vật duy nhất.

| Frame | Car | Van | Truck | Cyclist | Pedestrian | Tổng |
|---|---:|---:|---:|---:|---:|---:|
| 9 | 3 | 1 | 1 | 1 | 7 | 13 |
| 10 | 3 | 1 | 1 | 1 | 7 | 13 |
| 11 | 3 | 1 | 1 | 1 | 7 | 13 |
| 12 | 3 | 1 | 1 | 1 | 7 | 13 |
| 13 | 2 | 1 | 1 | 1 | 6 | 11 |
| 14 | 2 | 1 | 1 | 0 | 6 | 10 |
| 15 | 2 | 1 | 1 | 0 | 6 | 10 |
| **Khúc 9–15** | **18** | **7** | **7** | **5** | **46** | **83** |

Các sửa đổi chính trong bản làm việc:

- Bổ sung ba người đi bộ phía trước bên phải ở frame 9–13, hai người trên vỉa hè trái và Car đen bị che sau van trong khúc 9–15.
- Đổi xe xanh từ `Car` sang `Van`; kéo xe buýt dài 12 m và đặt `uncertain=có`.
- Thu gọn khối người đi bộ và Cyclist; đối chiếu kích thước ở hai frame gối.
- Chốt Car frame 9 theo bản Anh: **4.12 × 1.78 × 1.33 m**; người áo sáng frame 15 theo bản nhóm: **0.89 × 0.884 × 2.014 m**.
- Không cho hiện khối người gần (22.1, -9.2) ở frame 9 trong P1 vì chỉ bắt được khoảng 3 điểm; giữ bản gốc trước sửa.

Bản ghép nhóm chốt tại commit [a401298 — Phase 1](https://github.com/trahoangdev/K5-L2-DAY26-P3riod-SequenceTrackingID/commit/a401298) có **280 khối và 0 dòng bất đồng** theo công cụ tại các frame gối. Sau mốc này, thư mục `nop_bai/p1/` được giữ nguyên.

### Kiểm chéo với Quốc Anh và Quốc Chung

Tại frame 9, nhận đối chiếu từ Anh để bổ sung vật thiếu và thống nhất lớp/kích thước. Tại frame 15, so với Chung về số vật, vị trí, hướng, kích thước và thuộc tính; ghi các vấn đề vào [KIEM_CHEO.md](../../KIEM_CHEO.md).

Khi kiểm khúc 15–24 của Chung, đã ghi nhận:

- hai bên đếm cùng tổng số vật ở frame 15 nhưng bỏ sót các vật khác nhau; sau rà camera/PCD còn phát hiện hai người bên trái bị cả hai bản bỏ sót;
- Car sau van và người sát mép phải cần đối chiếu riêng, không chỉ so tổng số khối;
- xe xanh cần thống nhất lớp `Van`; người/xe bị cắt mép ảnh cần kiểm `truncated`;
- Truck ở frame 21–24 nằm ngoài phạm vi 40 m theo khối đang vẽ, cần chủ khúc xử lý;
- hai Pedestrian gần (30.8, -3.5) và (31.1, -4.2) lệch kích thước quá 15% giữa hai bản.

Các kết quả và giới hạn kiểm tra được ghi trong [tài liệu đối chiếu](../../docs/DOI_CHIEU_FRAME15.md).

### Phase 2 — tracking và bàn giao `gid`

P2 được tạo từ bản ghép P1 đã chốt. Trong khúc 9–15 có **14 danh tính vật**, gồm **13 Track** và **1 Shape một frame mang gid 8**. Các mã dùng là **1, 2, 3, 4, 5, 6, 8, 11, 12, 13, 14, 15, 16, 17**.

- Nhận mã theo sổ do Trà cấp và bảng bàn giao của Anh; giữ `gid 12` cho người vắng ở frame 9 rồi xuất hiện lại từ frame 10.
- Sau kiểm chéo với bản P2 của Anh tại `b86cf35`, đồng bộ kích thước theo từng `gid`, giữ kích thước ổn định trong khúc; frame gối 9 có **13 vật khớp ID, lớp và kích thước**, không còn dòng bất đồng theo công cụ.
- Bản làm việc hiện có **83 lượt khối** trong 9–15, không thiếu hoặc trùng `gid` trong cùng một frame, lớp khớp sổ ID. Độ dịch chuyển tâm XY lớn nhất giữa hai frame liên tiếp của cùng vật khoảng **1.17 m**.
- Bàn giao cho Chung tại frame 15 đủ **10 gid: 2, 3, 4, 5, 12, 13, 14, 15, 16, 17**, kèm vị trí và kích thước trong [BAN_GIAO_LONG.md](../../docs/BAN_GIAO_LONG.md).

Bản [goc/3.json P2](../../nop_bai/p2/goc/3.json) lưu trước kiểm chéo và được giữ nguyên. Bản [3.json P2](../../nop_bai/p2/3.json) là bản làm việc sau sửa.

### Giữ sổ ID và trạng thái còn lại

Đã đối chiếu mã với sổ 17 gid do Trà cấp; ghi **gid 18** cho Car mới của Chung ở frame 19–24, người cấp STT 4. Đã cập nhật `frame_cuoi` của **gid 3 thành 24** vì xe xuất hiện tiếp ở khúc cuối.

## 4. Bằng chứng

- P1: [bản gốc trước kiểm chéo](../../nop_bai/p1/goc/3.json), [bản làm việc đã chốt](../../nop_bai/p1/3.json).
- P2: [bản gốc trước kiểm chéo](../../nop_bai/p2/goc/3.json), [bản làm việc sau sửa](../../nop_bai/p2/3.json).
- Hồ sơ phối hợp: [SO_ID.csv](../../SO_ID.csv), [QUYET_DINH.md](../../QUYET_DINH.md), [KIEM_CHEO.md](../../KIEM_CHEO.md), [bảng bàn giao của Long](../../docs/BAN_GIAO_LONG.md).
- Mốc đóng góp: `e1b376b` (bản gán độc lập P1), `c542d56` (chốt hai frame gối), `1ba32c1` (bản P2 và kiểm chéo), `d00f070` (cập nhật frame cuối gid 3).
- SHA256 bản gốc P1: `4395089b…57c1`; bản gốc P2: `7c5c8cef…d2cd`.

## 5. Tự đánh giá và bài học rút ra

- Bản ban đầu còn thiếu vật và có khối rộng/cao quá mức; cần rà số vật theo từng frame trước khi chỉ tập trung chỉnh độ khít của từng khối.
- Hai bản cùng có 7 vật ở frame 15 vẫn có thể bỏ sót các vật khác nhau. Kiểm chéo cần so từng vật theo vị trí và đối chiếu camera/point cloud, không chỉ so tổng số.
- Kích thước gán độc lập theo từng frame ở P1 không tự bảo đảm ổn định khi nối thành Track P2; cần thống nhất theo `gid` trước khi bàn giao.
- Phải tách `truncated`, `occlusion`, `Q` và `Outside`; người mất điểm hoặc vắng một frame vẫn có thể là cùng vật đã có mã, không được tự cấp ID mới.
- Giữ nguyên các tệp `goc/`, sửa bản làm việc và ghi lịch sử kiểm chéo giúp phân biệt kết quả độc lập với kết quả sau đồng thuận.
