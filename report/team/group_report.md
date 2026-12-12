# Báo cáo nhóm — Day 26

## 1. Thông tin nhóm

- Tên nhóm: P3riod
- Số thành viên: 4
- Thành viên, MSSV, khúc frame và vai trò: xem [TEAM.md](../../TEAM.md)

## 2. Quy trình phối hợp và hiệu chỉnh

- **Phân công và khởi tạo (CP1):** Nhóm 4 người chia 25 frame (`0–24`) thành 4 khúc gối nhau 1 frame tại các mốc `4`, `9`, `15`: STT 1 Hoàng Trọng Trà (`0–4`, Trưởng nhóm), STT 2 Dương Quốc Anh (`4–9`, Giữ guideline), STT 3 Đỗ Tuấn Long (`9–15`, Giữ sổ ID), STT 4 Hoàng Quốc Chung (`15–24`, QC kiêm viết báo cáo & kiểm hướng/kích thước). Toàn bộ kế hoạch 30 đầu việc được theo dõi song song trên Google Sheet và GitHub repo công khai.
- **Hiệu chỉnh frame 0 và frame 12 (CP2):** Cả 4 thành viên gán độc lập frame 0 và frame 12 rồi đặt cạnh nhau so số lượng vật, lớp, kích thước và hướng. Bất đồng ban đầu tập trung vào cách xếp lớp xe buýt cỡ lớn (ngoài 5 lớp chuẩn), người đi bộ bị che một phần/gần hết, cách đo ngưỡng 40 m và kích thước khối người đi bộ.
- **Quy ước chốt trong [QUYET_DINH.md](../../QUYET_DINH.md) (9 quyết định):**
  1. Người bị che gần hết nhưng vẫn thấy trong ảnh camera và có ≥ 10 điểm LiDAR: gán `Pedestrian` theo kích thước thật, `occlusion = 2`; không thấy trong ảnh thì không gán.
  2. Xe buýt lớn: gán `Truck`, `uncertain = có`, dài thống nhất `12.0 m` ở mọi khúc (không tạo lớp `Bus` mới).
  3. Xe màu xanh thân cao đi ngược chiều: chốt lớp `Van` (minibus nhỏ) xuyên suốt cả 4 khúc.
  4. Xe đen đỗ sau van tại `(32.0, 6.3)`: giữ kích thước thống nhất `4.12 × 1.78 × 1.33 m`, `occlusion = 1`, `uncertain = có`.
  5. `Pedestrian`: ôm sát khoảng `0.60–0.72 × 0.60 m`, chiều cao theo từng người.
  6. Phạm vi 40 m: bỏ `Car (40.0, 6.0)` cách `40.4 m`; giữ `Truck` ở frame `16–20` (mép gần ≤ 40 m) và gỡ ở frame `21–24` (mép gần `41.04–43.91 m`).
  7. Phân biệt rõ `truncated = có` (bị cắt mép ảnh, không bật `Q`) với `occlusion` (bị vật khác che).
  8. Vật vắng ở frame gối do dưới 10 điểm (như người `gid 12` ở frame 4 và 9): Phase 1 không vẽ khối, Phase 2 giữ cùng một `gid` xuyên suốt.
- **Kiểm chéo vòng tròn và bàn giao:** Thực hiện kiểm chéo theo vòng `1 → 2 → 3 → 4 → 1` và ghi đầy đủ vào [KIEM_CHEO.md](../../KIEM_CHEO.md); mỗi thành viên lưu nguyên bản gốc trước kiểm chéo trong `nop_bai/p1/goc/` và `nop_bai/p2/goc/`.

## 3. Số liệu bất đồng trước và sau xử lý

Số dòng trong `khac_biet_p1.csv` và `khac_biet_p2.csv` ở lần ghép đầu tiên và sau khi cả nhóm xử lý xong:

| Phase | Số dòng bất đồng ban đầu | Số dòng sau khi xử lý | Loại lỗi gặp nhiều nhất |
|---|---:|---:|---|
| Phase 1 (`khac_biet_p1.csv`) | 33 | 0 | Kích thước lệch quá 15% (20/33 dòng), chỉ một bên gán (12/33), khác lớp (1/33); 0 lỗi lệch hướng > 15° |
| Phase 2 (`khac_biet_p2.csv`) | 5 *(ghép 4 bản gốc `p2/goc/1..4.json`)* | 0 | Kích thước lệch quá 15% (4/5 dòng: `gid 15, 16, 17` ở frame 9 và `gid 3` ở frame 15) và `chỉ người 3 gán` (1/5 dòng: `gid 12` ở frame 9 do cờ `Q9`); **0 lỗi** thiếu/khác/trùng `gid` hay đổi lớp |

*Chi tiết tiến trình giảm bất đồng Phase 1:* Lần ghép đầu (33 dòng: 19 ở frame 4, 10 ở frame 9, 4 ở frame 15) → sau đồng bộ frame 4 còn 16 dòng → sau cập nhật STT 3 và STT 4 còn 5 dòng → còn 2 dòng → chốt về **0 dòng** với **280 khối** trên 25 frame tại commit `a401298 Phase 1`.

*Chi tiết Phase 2:* Ghép 4 bản gốc `nop_bai/p2/goc/1..4.json` phát sinh **5 dòng bất đồng ban đầu** (4 dòng tại frame 9, 1 dòng tại frame 15; sau khi STT 3 đồng bộ kích thước theo STT 2 phát sinh thêm 4 dòng lệch kích thước tạm thời tại frame 15 cho `gid 12, 15, 16, 17`). Sau khi STT 3 bỏ `Q9` cho `gid 12` và STT 4 đồng bộ 5 kích thước tại frame 15 trên `p2/4.json` (giữ nguyên toàn bộ `p2/goc/`), lần ghép cuối `ef8b388` đạt **0 dòng bất đồng**, đủ **18 Track**, **280 khối** trên 25 frame và khớp **18/18 dòng** trong [SO_ID.csv](../../SO_ID.csv).

## 4. Ba ca khó nhất

1. **Xe buýt lớn giữa đường (`gid 5`, frame `0–24`) — lớp ngoài guideline, kích thước và mốc 40 m:**
   - *Bất đồng:* Xe buýt cỡ lớn không có lớp `Bus` trong 5 lớp của `GUIDELINE.md`; ở lần gán đầu các thành viên vẽ chiều dài khác nhau (`7.05 m`, `8.82 m`, `12.0 m`), khác `uncertain`, và lúng túng khi tâm xe vượt 40 m từ frame 16 trong khi đuôi xe vẫn nằm trong 40 m.
   - *Cách chốt và lý do:* Nhóm thống nhất gán `Truck`, `uncertain = có`, dài `12.0 m` (giữ mặt đuôi khớp LiDAR) để không thêm nhãn mới làm lệch `tools/ghep.py` và rubric; tính khoảng cách theo phần gần nhất của khối nên giữ xe ở frame `15–20` (`≤ 39.74 m`) và gỡ ở frame `21–24` (`41.04–43.91 m`).
2. **Người đi bộ phía sau nhóm 5 bên phải (`gid 12`, quanh `x ≈ 20–23.5, y ≈ -9`, frame `0–15`) — đứt điểm ngay tại hai frame gối 4 và 9:**
   - *Bất đồng:* Ở đúng frame gối 4 (chỉ còn 5 điểm LiDAR) và frame gối 9 (chỉ còn 3 điểm LiDAR), người này không đủ ngưỡng ≥ 10 điểm nhưng lại hiện rõ ở `0–3`, `5–8` và `10–15`. Nếu chỉ đối chiếu các khối hiện tại frame gối thì rất dễ cấp nhầm `gid` mới cho cùng một người ở khúc sau.
   - *Cách chốt và lý do:* Phase 1 không gán ở frame 4 và 9 (tuân thủ ngưỡng ≥ 10 điểm); Phase 2 đối chiếu liên tục ảnh camera và quỹ đạo di chuyển, giữ nguyên một `gid 12` xuyên suốt cả 4 khúc (`0–15`) và ghi rõ trong tài liệu bàn giao giữa các thành viên.
3. **Xe van màu xanh (`gid 4`, frame `1–22`) và xe đen bị che phía sau (`gid 3`, frame `4–24`):**
   - *Bất đồng:* Ban đầu STT 2, STT 3 và STT 4 gán xe xanh là `Car` trong khi STT 1 gán `Van`; xe đen đỗ phía sau bị che một phần nên kích thước ước lượng chênh nhau (`4.12 m` so với `5.29 m`), bị nhầm giữa `truncated` và `occlusion` khi sát mép trái, và bị xe van che khuất hẳn ở frame `16–21` trước khi hiện lại ở `22–24`.
   - *Cách chốt và lý do:* Soi kỹ ảnh camera cho thấy xe xanh có thân cao và cửa sổ dọc hông (minibus cỡ nhỏ) nên chốt `Van` cho cả 4 khúc; thống nhất kích thước xe đen theo khung thấy rõ (`4.12 × 1.78 × 1.33 m`, `occlusion = 1`, `uncertain = có`); đặt riêng `truncated = có` cho các frame bị cắt mép ảnh và nối chung một Track **`gid 3`** qua đoạn bị che ở `16–21`.

## 5. Tổng hợp đóng góp

Chi tiết đóng góp và bằng chứng của từng thành viên nằm trong [TEAM.md](../../TEAM.md) và 4 báo cáo cá nhân:
- STT 1 — Hoàng Trọng Trà (`0–4`, Trưởng nhóm): [2A202603342_HoangTrongTra.md](2A202603342_HoangTrongTra.md)
- STT 2 — Dương Quốc Anh (`4–9`, Giữ guideline): [2A202603286_DuongQuocAnh.md](2A202603286_DuongQuocAnh.md)
- STT 3 — Đỗ Tuấn Long (`9–15`, Giữ sổ ID): [2A202604066_DoTuanLong.md](2A202604066_DoTuanLong.md)
- STT 4 — Hoàng Quốc Chung (`15–24`, QC & Báo cáo): [2A202604039_HoangQuocChung.md](2A202604039_HoangQuocChung.md)

## 6. Nếu làm lại (đề xuất bổ sung guideline)

1. **Quy định rõ cách đo mốc 40 m cho vật lớn:** Nêu rõ đo theo tâm khối hay theo cạnh gần nhất của cuboid để tránh bất đồng với các xe dài như xe buýt/xe tải ở vùng 38–44 m.
2. **Bổ sung quy ước xe buýt cỡ lớn và kích thước mẫu cho `Pedestrian`:** Ghi rõ xử lý phương tiện công cộng ngoài 5 lớp (ví dụ `Bus` → `Truck + uncertain = có`) và khóa biên độ kích thước dài/rộng tham khảo cho người đi bộ (`~0.6–0.75 m`) ngay từ đầu để tránh 20/33 lỗi lệch kích thước > 15% như ở Phase 1.
3. **Nhấn mạnh phân biệt `truncated` (cắt mép ảnh), `occlusion` (che bởi vật khác) và `Occluded (Q)` (che hẳn 0 điểm ở Phase 2):** Có ví dụ minh họa để tránh bật nhầm `Q` khi vẽ Shape ở Phase 1 hoặc dùng `occlusion` thay cho `truncated`.
4. **Quy ước bàn giao cả "vật vừa khuất" quanh frame gối:** Bảng bàn giao giữa hai khúc kề nhau nên liệt kê cả vật tạm vắng ở đúng frame gối (như `gid 12` ở frame 4 và 9) để Phase 2 không bị gãy Track hoặc cấp trùng ID.
