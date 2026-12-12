# Báo cáo cá nhân — Dương Quốc Anh - 2A202603286

## 1. Thông tin thành viên

- Họ tên: Dương Quốc Anh
- MSSV: 2A202603286
- Email: qanhanh06@gmail.com
- STT trong nhóm (khớp `2.json`): 2
- Khúc phụ trách (frame): 4–9
- Vai trò trong nhóm: Giữ guideline

## 2. Phần việc phụ trách

Giữ và cập nhật `QUYET_DINH.md` từ buổi hiệu chỉnh frame `0` & `12` và các ca khó xuyên suốt 2 phase, gán nhãn và tracking khúc frame `4–9` (gối frame `4` với STT 1 và frame `9` với STT 3), nhận/bàn giao `gid`, kiểm chéo khúc `9–15` của STT 3.

## 3. Đóng góp cụ thể

### Hiệu chỉnh (frame 0 và 12) và giữ guideline

Quốc Anh gán độc lập frame 0 (16 vật) và frame 12 (12 vật) rồi so với cả nhóm. Từ buổi hiệu chỉnh và các ca khó trong lúc kiểm chéo, Quốc Anh ghi 9 quyết định vào [QUYET_DINH.md](../../QUYET_DINH.md). Các quyết định gồm người bị che gần hết vẫn gán với `occlusion = 2`, xe buýt lớn gán `Truck` dài 12 m với `uncertain = có`, xe xanh thân cao gán `Van`, cách phân biệt `truncated` với `occlusion` và cách xử lý vật ở rìa 40 m.

### Phase 1 (cuboid)

Bản gốc [goc/2.json](../../nop_bai/p1/goc/2.json) có 85 khối trong khúc 4–9, từ 12 đến 15 vật mỗi frame. Sau kiểm chéo, bản làm việc [2.json](../../nop_bai/p1/2.json) có 91 khối, từ 13 đến 16 vật mỗi frame.

| Frame | Car | Van | Truck | Cyclist | Pedestrian | Tổng |
|---|---:|---:|---:|---:|---:|---:|
| 4 | 3 | 1 | 1 | 1 | 10 | 16 |
| 5 | 3 | 1 | 1 | 1 | 10 | 16 |
| 6 | 3 | 1 | 1 | 1 | 10 | 16 |
| 7 | 3 | 1 | 1 | 1 | 9 | 15 |
| 8 | 3 | 1 | 1 | 1 | 9 | 15 |
| 9 | 3 | 1 | 1 | 1 | 7 | 13 |
| **Khúc 4–9** | **18** | **6** | **6** | **6** | **55** | **91** |

### Kiểm chéo và sửa lỗi

Tại frame gối 4, STT 1 và STT 2 ghi 6 điểm lệch vào [KIEM_CHEO.md](../../KIEM_CHEO.md). Quốc Anh đã sửa hết trong khúc 4–9:

- đổi xe xanh từ `Car` sang `Van` (4.76 × 1.94 × 1.98 m);
- kéo xe buýt lên dài 12.0 m, đặt `uncertain = có`;
- bổ sung xe đen bị che ở (32.0, 6.3);
- thu khối người đi bộ từ 1.00 × 0.78 m về khoảng 0.72 × 0.60 m;
- đồng bộ khối Cyclist về 1.98 × 0.68 × 1.72 m.

Quốc Anh cũng đề nghị STT 1 gỡ xe cách 40.4 m. Tại frame gối 9, khối của Quốc Anh được dùng làm mốc để STT 3 bổ sung 5 người đi bộ và thống nhất kích thước xe đen. Bản ghép Phase 1 (`a401298`) có 280 khối và 0 dòng bất đồng.

### Phase 2 (tracking và `gid`)

Đã chuẩn bị [docs/BAN_GIAO_QUOCANH.md](../../docs/BAN_GIAO_QUOCANH.md). Khúc 4–9 có 17 vật, cả 17 đều đã xuất hiện trong khúc 0–4, nên STT 2 nhận lại `gid` của STT 1 và không phải cấp số mới. Có 13 vật còn ở frame 9, khớp với danh sách nhận của STT 3. Người đi bộ ở (21.0, -9.0) mất ở frame 4 và hiện lại từ frame 5: giữ chung `gid` với STT 1.

Task `P2` được tạo từ bản ghép Phase 1 (280 khối). Trong khúc 4–9, 91 khối được gộp thành 17 Track với `gid` 1–17 theo [SO_ID.csv](../../SO_ID.csv) do STT 1 cấp. Khúc này không cấp `gid` mới.

- 13 Track đi liền từ frame 4 đến 9 và được giao cho STT 3 ở frame 9.
- Bốn người rời vùng được đặt Outside: `gid` 7 ở frame 5, `gid` 10 ở frame 7, `gid` 9 và 12 ở frame 9.
- Người `gid` 12 vắng ở frame 4 và 9 (dưới 10 điểm) vẫn giữ cùng `gid` theo [QUYET_DINH.md](../../QUYET_DINH.md) dòng 9.
- Đã tắt Occluded (`Q`) ở 14 khối bị bật nhầm từ Phase 1.

Tự kiểm bản [2.json](../../nop_bai/p2/2.json): mỗi frame 4–9 có đủ vật (16/16/16/15/15/13), không thiếu `gid`, không trùng `gid` trong một frame, lớp khớp với sổ ID. Bản [goc/2.json](../../nop_bai/p2/goc/2.json) giống hệt bản xuất từ CVAT (SHA-256 `3a8acedf…a5ef5e`).

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/2.json`, `nop_bai/p2/goc/2.json` (xuất từ task CVAT `P2`)
- Bản sau sửa: `nop_bai/p1/2.json`, `nop_bai/p2/2.json`
- Ghi nhận khác (nếu có): `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md`

## 5. Tự đánh giá và bài học rút ra

Khi đếm lại điểm LiDAR trong khúc 4–9 sau mốc Phase 1, có ba điểm cần rút kinh nghiệm:

- 14 khối người đi bộ bị bật nhầm Occluded (`Q`) dù `occlusion = 0`. Phase 1 chỉ vẽ Shape, không nên dùng `Q`.
- Hai khối ở frame 7, gồm người ở (21.3, -9.0) và xe đen, chỉ chứa 8 điểm, dưới ngưỡng 10 điểm.
- Bảy người ở frame 9 bị đặt chung chiều cao 1.71 m sau khi đồng bộ kích thước hàng loạt, trong khi ở frame 4 họ cao 1.68–1.86 m.

Phase 1 đã khóa nên các lỗi này chỉ được ghi nhận. Riêng cờ `Q` sẽ được tắt khi tạo Track ở Phase 2.

Bài học: khi sửa kích thước theo kiểm chéo, chỉ sửa chiều bị lệch, giữ chiều cao riêng của từng người, và đếm lại số điểm ở mọi frame chứ không chỉ ở frame gối.
