# Sổ quyết định

| # | Frame, vật | Câu hỏi | Đã chốt | Người ghi |
|---|---|---|---|---|
| 1 | Frame 1, nhóm 5 người đi bộ | Người bị che gần hết, chỉ thấy đầu/vai trong ảnh, LiDAR vẫn ≥ 10 điểm: có gán không? | Gán `Pedestrian`, khối theo kích thước người thật (không co theo đám điểm), `occlusion = 2`. Vật có điểm LiDAR nhưng không thấy trong ảnh camera thì không gán (GUIDELINE mục 1). | STT 2 — Dương Quốc Anh |
| 2 | Xe buýt (frame: cần bổ sung) | Xe buýt không có trong 5 lớp; có thêm lớp Bus mới không? | Minibus nhỏ → `Van` (theo GUIDELINE). Xe buýt lớn → `Truck` + `uncertain = có`. Không thêm lớp mới (`tools/ghep.py` dùng 5 lớp của backup gốc). | STT 2 — Dương Quốc Anh |
