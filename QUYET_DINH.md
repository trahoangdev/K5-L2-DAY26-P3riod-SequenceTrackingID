# Sổ quyết định

| # | Frame, vật | Câu hỏi | Đã chốt | Người ghi |
|---|---|---|---|---|
| 1 | Frame 1, nhóm 5 người đi bộ | Người bị che gần hết, chỉ thấy đầu/vai trong ảnh, LiDAR vẫn ≥ 10 điểm: có gán không? | Gán `Pedestrian`, khối theo kích thước người thật (không co theo đám điểm), `occlusion = 2`. Vật có điểm LiDAR nhưng không thấy trong ảnh camera thì không gán (GUIDELINE mục 1). | STT 2 — Dương Quốc Anh |
| 2 | Frame 0–20, xe buýt lớn | Có thêm lớp Bus cho xe buýt không? | Minibus nhỏ → `Van` (theo GUIDELINE). Xe buýt lớn → `Truck` + `uncertain = có`. Không thêm lớp mới (`tools/ghep.py` dùng 5 lớp của backup gốc). | STT 2 — Dương Quốc Anh |
| 3 | Frame 1–22, xe màu xanh thân cao đi ngược chiều | Car hay Van? | `Van`: ảnh camera thấy minibus thân cao, cửa sổ dọc hông (GUIDELINE: minibus cỡ nhỏ → Van). Cả bốn khúc đều gán `Van`. | STT 2 — Dương Quốc Anh |
| 4 | Frame 4–15, xe đen đỗ bên trái tại (32.0, 6.3), sau van | Kích thước và thuộc tính khi xe bị che một phần? | Giữ một kích thước 4.12 × 1.78 × 1.33 m ở mọi frame, `occlusion = 1`, `uncertain = có`. Frame gối 9 lấy theo bản STT 2. | STT 2 — Dương Quốc Anh |
| 5 | Xe buýt lớn, mọi frame | Kích thước dùng chung? | Dài 12.0 m ở mọi khúc, `uncertain = có` ở mọi frame (bổ sung cho dòng 2). | STT 2 — Dương Quốc Anh |
| 6 | Pedestrian, mọi frame | Kích thước dài × rộng khi điểm LiDAR loang? | Ôm sát khoảng 0.6–0.72 × 0.6 m (theo bản STT 1 tại frame 4); không vẽ rộng tới 1.0 × 0.78 m. Chiều cao theo từng người. | STT 2 — Dương Quốc Anh |
| 7 | Vật ở rìa 40 m: Car (40.0, 6.0) frame 1–4; Truck frame 16–24 | Tính khoảng cách 40 m thế nào? | Car (40.0, 6.0) cách 40.4 m: không gán. Truck: giữ ở frame 16–20 (phần gần nhất của khối còn trong 40 m dù tâm đã vượt), gỡ ở frame 21–24 (phần gần nhất cách 41.0–43.9 m). | STT 2 — Dương Quốc Anh |
| 8 | Frame 15 người mép phải; frame 18–19 sedan đen; frame 20–22 van xanh | Bị cắt mép ảnh thì ghi thuộc tính nào? | Bị cắt mép ảnh → `truncated = có`, không bật Occluded (`Q`). `occlusion` chỉ dùng khi bị vật khác che. | STT 2 — Dương Quốc Anh |
| 9 | Người vỉa hè phải quanh (20–22, -9.2), frame 0–15 | Frame 4 và 9 chỉ còn khoảng 3–5 điểm: có gán, có giữ ID không? | Phase 1: không vẽ khối ở frame dưới 10 điểm. Phase 2 (đề xuất, chờ STT 1 và STT 3 xác nhận): là cùng một người nên giữ một `gid` suốt frame 0–15; ở frame 4 và 9 bật `Q` cho khối nội suy theo GUIDELINE mục 4, hai bên frame gối làm giống nhau. | STT 2 — Dương Quốc Anh |
