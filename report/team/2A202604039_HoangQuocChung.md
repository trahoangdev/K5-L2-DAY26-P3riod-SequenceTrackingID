# Báo cáo cá nhân — Hoàng Quốc Chung - 2A202604039

## 1. Thông tin thành viên

- Họ tên: Hoàng Quốc Chung
- MSSV: 2A202604039
- Email: hoangquocchung2003@gmail.com
- STT trong nhóm (khớp `4.json`): 4
- Khúc phụ trách (frame): 15–24
- Vai trò trong nhóm: QC (kiêm viết báo cáo & kiểm hướng/kích thước)

## 2. Phần việc phụ trách

Điều phối kiểm chéo vòng tròn và giữ `KIEM_CHEO.md`, rà lệch kích thước (`> 15%`) và hướng (`> 15°`) tại các frame gối và trong `khac_biet_p1.csv`/`khac_biet_p2.csv`, gán nhãn và tracking khúc frame `15–24` (gối frame `15` với STT 3), tổng hợp báo cáo nhóm `report/team/group_report.md`, kiểm chéo khúc `0–4` của STT 1.

## 3. Đóng góp cụ thể

### Hiệu chỉnh (frame 0 và 12)

Chung gán độc lập frame 0 (8 khối) và frame 12 (12 khối) trong task `P1`, sau đó đặt cạnh bài của 3 thành viên để đối chiếu số lượng vật, lớp và kích thước. Qua buổi hiệu chỉnh, nhóm thống nhất các quy ước ghi trong [QUYET_DINH.md](../../QUYET_DINH.md), nổi bật là ca xe buýt lớn (gán `Truck`, `uncertain = có`), người bị che gần hết (`Pedestrian`, `occlusion = 2`) và tiêu chí nhìn thấy trong ảnh camera kết hợp phạm vi 40 m.

### Phase 1 (cuboid)

Bản gốc cá nhân [goc/4.json](../../nop_bai/p1/goc/4.json) (SHA-256 `af4e87f7d080`) có 63 cuboid chế độ Shape trong khúc 15–24 (`23 Car`, `10 Truck`, `30 Pedestrian`, 0 Track, toàn bộ `gid` trống). Sau kiểm chéo và đồng thuận với STT 3 tại frame gối 15, bản làm việc [4.json](../../nop_bai/p1/4.json) (SHA-256 `fa85a37df36f`) có 62 cuboid trong khúc 15–24:

| Frame | Car | Van | Truck | Cyclist | Pedestrian | Tổng |
|---|---:|---:|---:|---:|---:|---:|
| 15 | 2 | 1 | 1 | 0 | 6 | 10 |
| 16 | 1 | 1 | 1 | 0 | 3 | 6 |
| 17 | 1 | 1 | 1 | 0 | 3 | 6 |
| 18 | 1 | 1 | 1 | 0 | 3 | 6 |
| 19 | 2 | 1 | 1 | 0 | 3 | 7 |
| 20 | 1 | 1 | 1 | 0 | 3 | 6 |
| 21 | 1 | 1 | 0 | 0 | 3 | 5 |
| 22 | 2 | 1 | 0 | 0 | 3 | 6 |
| 23 | 2 | 0 | 0 | 0 | 3 | 5 |
| 24 | 2 | 0 | 0 | 0 | 3 | 5 |
| **Khúc 15–24** | **15** | **8** | **6** | **0** | **33** | **62** |

### Kiểm chéo & sửa lỗi (vai trò QC)

- **Kiểm chéo vòng tròn (`STT 4 → STT 1`):** Mở trực quan bản `nop_bai/p1/1.json` (khúc `0–4`) trên CVAT để soi độ khít, cao độ đáy, hướng mũi và phạm vi 40 m; xác nhận tổng thể đạt và cùng chốt gỡ `Car (40.0, 6.0)` vượt 40 m ở frame 1–4, giữ lớp `Van` cho xe xanh (ghi nhận vào [KIEM_CHEO.md](../../KIEM_CHEO.md)).
- **Theo dõi `khac_biet_p1.csv` qua các vòng ghép:** Chạy đối chiếu `tools/ghep.py` trên đủ 4 tệp để theo dõi số dòng bất đồng của cả nhóm giảm dần từ **33 dòng ban đầu** xuống **16**, **5**, **2** và về **0 dòng** ở commit chốt `Phase 1` (`a401298`, đủ 280 khối).
- **Sửa khúc `15–24` theo kiểm chéo của STT 3 trên `nop_bai/p1/4.json` (giữ nguyên `goc/4.json`):**
  - Đổi xe xanh thân cao ở frame `15–22` từ `Car` sang `Van` khớp chốt nhóm.
  - Gỡ khối `Truck` (xe buýt lớn) ở frame `21–24` do phần gần nhất đã vượt 40 m (`41.04–43.91 m`) và kéo dài khối `Truck` ở frame `15–20` lên `12.0 m` đồng bộ với các khúc trước.
  - Bổ sung 1 `Pedestrian` bị cắt mép phải tại `(23.5, -8.8)` (`truncated = có`, `occlusion = 0`) và 2 `Pedestrian` đứng vỉa hè trái tại `(24.5, 8.3)` và `(24.5, 8.8)` ở frame 15.
  - Cập nhật `truncated = có` cho `Van` xanh ở frame `20–22` và sedan đen ở frame `18–19`.

### Phase 2 (tracking & `gid`)

- Dựng task `P2` từ `nhom_p1.zip` (bản ghép `a401298`, 280 khối). Trong khúc `15–24`, gộp 62 cuboid thành **8 Track** (`gid` 2, 3, 4, 5, 15, 16, 17, 18) và giữ **3 Shape 1-frame** tại frame 15 (`gid` 12, 13, 14) có điền đủ `gid` trong `DETAILS`.
- Nhận bàn giao và khớp **10/10 `gid`** tại frame gối 15 với bản `nop_bai/p2/3.json` của STT 3 và [SO_ID.csv](../../SO_ID.csv); sử dụng **`gid 18`** cho xe `Car` mới xuất hiện ở frame `19–24`.
- Nối `Car` đen **`gid 3`** (hiện ở frame 15 tại `(32.0, 6.8)`, bị xe van che ở frame `16–21`, hiện lại ở frame `22–24` tại `(31.0, 7.1)`) thành 1 Track duy nhất; đặt `Outside` sạch cho các Track rời vùng trước frame 24 (`gid 2` ở F20, `gid 5` ở F21, `gid 4` ở F23).
- Tự kiểm trên CVAT bằng **Color by → Instance** và bằng script: đủ 62 khối trong khúc `15–24`, **0 thiếu `gid`**, **0 trùng `gid`**, **0 khối ma kéo dài**. Sau khi đối chiếu frame gối 15 với `nop_bai/p2/3.json`, đã đồng bộ lại kích thước 5 vật (`gid` 3, 12, 15, 16, 17) tại frame 15 trên `nop_bai/p2/4.json` (SHA-256 `397055da5006`) đưa bất đồng frame 15 về **0 lỗi**, đồng thời giữ nguyên bản gốc [goc/4.json](../../nop_bai/p2/goc/4.json) (SHA-256 `0b5d73ba840e`).
- **Kiểm chéo Phase 2 (`STT 4 → STT 1`) & tổng hợp báo cáo nhóm:** Kiểm tra khúc `0–4` của `nop_bai/p2/1.json` (đủ 17 Track `gid 1–17`, 83 khối, 0 thiếu/trùng `gid`, `Outside` chuẩn tại frame 4 cho `gid 12`) và đối chiếu bản ghép `nop_bai/p2/nhom.json` (18 Track, 280 khối, 0 bất đồng trong `khac_biet_p2.csv`, khớp 18/18 dòng `SO_ID.csv`), sau đó hoàn thiện [KIEM_CHEO.md](../../KIEM_CHEO.md) và [report/team/group_report.md](group_report.md).

## 4. Bằng chứng

- Bản gốc cá nhân: [nop_bai/p1/goc/4.json](../../nop_bai/p1/goc/4.json) (`af4e87f7d080`), [nop_bai/p2/goc/4.json](../../nop_bai/p2/goc/4.json) (`0b5d73ba840e`)
- Bản sau sửa: [nop_bai/p1/4.json](../../nop_bai/p1/4.json) (`fa85a37df36f`), [nop_bai/p2/4.json](../../nop_bai/p2/4.json) (`397055da5006`)
- Ghi nhận khác: [KIEM_CHEO.md](../../KIEM_CHEO.md), [report/team/group_report.md](group_report.md), [QUYET_DINH.md](../../QUYET_DINH.md), [SO_ID.csv](../../SO_ID.csv)

## 5. Tự đánh giá và bài học rút ra

- **Điểm tự đánh giá cần rút kinh nghiệm:** Ở bản gốc Phase 1, tôi bỏ sót 3 người đi bộ ở frame 15 (1 người cắt mép phải, 2 người vỉa hè trái), ban đầu đặt `occlusion = 0` cho nhiều vật và chưa tách bạch `truncated` ở các xe chạm mép trái ảnh, đồng thời giữ xe buýt vượt quá 40 m ở frame `21–24`. Sau khi kiểm chéo với STT 3, toàn bộ các lỗi này đã được sửa triệt để trên `nop_bai/p1/4.json` trong khi giữ nguyên bản gốc `goc/4.json`.
- **Bài học rút ra:**
  1. Phải đối chiếu song song ảnh camera 2D với 3 hình chiếu point cloud ở mọi mép ảnh để không sót vật bị cắt mép và không nhầm `truncated` với `occlusion`.
  2. Với vật dài (như xe buýt 12 m), cần kiểm khoảng cách đến **phần gần nhất của khối** thay vì chỉ nhìn tâm khối để xác định đúng mốc 40 m.
  3. Ở khúc cuối (`15–24`) trong Phase 2, luôn kiểm lại frame ngay sau frame cuối của từng Track và tua bằng **Color by → Instance** để tránh khối ma kéo dài tới frame 24 và đảm bảo nối đúng ID cho vật bị che tạm thời rồi hiện lại.
