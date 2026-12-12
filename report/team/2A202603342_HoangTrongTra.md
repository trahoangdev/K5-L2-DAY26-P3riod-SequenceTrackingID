# Báo cáo cá nhân — Hoàng Trọng Trà - 2A202603342

## 1. Thông tin thành viên

- Họ tên: Hoàng Trọng Trà
- MSSV: 2A202603342
- Email: trahoangdev@gmail.com
- STT trong nhóm (khớp `1.json`): 1
- Khúc phụ trách (frame): 0–4
- Vai trò trong nhóm: Trưởng nhóm

## 2. Phần việc phụ trách

Quản lý repo nhóm, `TEAM.md`, ghép tệp Phase 1 & Phase 2 (`tools/ghep.py`), tự kiểm (`tools/kiem_tra.py`), nộp Form Phase 1, gán nhãn và tracking khúc frame `0–4` (gối frame `4` với STT 2), cấp `gid` khởi đầu, kiểm chéo khúc `4–9` của STT 2.

## 3. Đóng góp cụ thể

### Chuẩn bị và hiệu chỉnh

Repo nhóm đã công khai và cả bốn tài khoản đều có quyền ghi. Bảng phân công trong [TEAM.md](../../TEAM.md) liên kết STT, MSSV, khúc frame và tệp của từng người. Trà xác nhận quy ước của nhóm về xe buýt lớn. Cả sáu frame trong bản cá nhân đều gán xe này vào `Truck` và đánh dấu `uncertain = có`.

### Kết quả Phase 1

Codex hỗ trợ vẽ mới từng cuboid bằng Shape trong giao diện CVAT, chỉnh vị trí, hướng và kích thước rồi kiểm tra bản xuất với đám mây điểm. Bản cuối có 102 Shape với `source = manual`, không có Track và tất cả `gid` đều trống. Số liệu dưới đây tính theo lượt xuất hiện của vật trong mỗi frame.

| Frame | Car | Van | Truck | Cyclist | Pedestrian | Tổng | `uncertain = có` |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 | 3 | 0 | 1 | 1 | 11 | 16 | 2 |
| 1 | 4 | 1 | 1 | 1 | 11 | 18 | 4 |
| 2 | 4 | 1 | 1 | 1 | 11 | 18 | 3 |
| 3 | 4 | 1 | 1 | 1 | 11 | 18 | 4 |
| 4 | 4 | 1 | 1 | 1 | 10 | 17 | 4 |
| **Khúc 0–4** | **19** | **4** | **5** | **5** | **54** | **87** | **17** |
| 12 (hiệu chỉnh) | 3 | 1 | 1 | 1 | 9 | 15 | 5 |

Frame 0 vừa dùng để hiệu chỉnh vừa thuộc khúc của Trà nên chỉ tính một lần. Khi ghép theo bảng chia bốn người, `tools/ghep.py` lấy frame 4 của STT 1 và frame 12 của STT 3.

### Tự kiểm và kiểm chéo

Mỗi cuboid trong bản xuất chứa ít nhất 10 điểm LiDAR. Hai xe bị che ở frame 2 có 12 điểm mỗi xe. Ở frame 12, một người đi bộ ở xa bên trái chỉ có 10 điểm. Các trường hợp này cần được đối chiếu với ảnh camera khi duyệt.

Trà phụ trách kiểm chéo khúc 4–9 của STT 2. Cần có `nop_bai/p1/2.json` để so 17 vật ở frame 4 và rà các frame tiếp theo. Chưa có kết quả kiểm chéo hoặc số liệu bất đồng của bản ghép.

### Chuẩn bị Phase 2

Khúc 0–4 có 18 vật dự kiến cần theo dõi, trong đó 17 vật có Shape ở frame 4. Riêng người đi bộ phía sau nhóm bên phải có 83 điểm ở frame 3. Vùng dự kiến của người này chỉ còn 5 điểm ở frame 4 và có 66 điểm ở frame 5. Cần cùng STT 2 kiểm tra lại ảnh và hướng di chuyển trước khi quyết định nối Track qua chỗ gối. Chưa gán `gid` chính thức.

## 4. Bằng chứng

- [Bản gốc trước kiểm chéo](../../nop_bai/p1/goc/1.json) và [bản làm việc](../../nop_bai/p1/1.json) cùng lấy từ `annotations.json` của Task 54, Job 62. Hai bản giống nhau từng byte tại thời điểm xuất.
- [Bảng phân công và phạm vi đóng góp](../../TEAM.md) xác định khúc 0–4 và trách nhiệm kiểm chéo của STT 1.

## 5. Tự đánh giá và bài học rút ra

Khi đặt khối từ góc nhìn phối cảnh, CVAT có thể bắt vào điểm cao phía trước vật. Ở frame 2, khối xe cuối dãy ban đầu chỉ chứa 8 điểm. Sau khi chỉnh tâm theo hình chiếu hông và trước, khối chứa 12 điểm mà vẫn giữ kích thước xe. Vì vậy, cần kiểm tra đáy và hướng của từng khối trong cả ba hình chiếu trước khi kết luận vật có đủ điểm.

Khi bàn giao frame gối, nên ghi cả vật vừa khuất ở frame trước. Chỉ so những khối đang hiện ở frame 4 có thể khiến cùng một người nhận hai ID khi xuất hiện lại ở frame 5.
