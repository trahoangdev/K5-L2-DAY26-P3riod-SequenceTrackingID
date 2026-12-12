# Đối chiếu kỹ thuật frame 15 và khúc 15–24

Ngày kiểm tra: 12/12/2026. Gồm đối chiếu số học và bước kiểm trực quan camera/point cloud đã được Long cho phép. Các vấn đề ghi nhận chưa được sửa vào nhãn, chưa coi là quyết định đồng thuận của nhóm.

## Nguồn

- Repo đã pull fast-forward đến `afebac1`: bản Chung `nop_bai/p1/4.json` và bản gốc `nop_bai/p1/goc/4.json` có cùng SHA256 khi kiểm tra. Không sửa hai tệp này.
- Bản Long đã push tại `e1b376b`: `nop_bai/p1/3.json` và `nop_bai/p1/goc/3.json`, giữ nguyên bản xuất CVAT gồm 35 Shape và 12 Track trên toàn chuỗi; công cụ ghép lọc khúc 9–15. Bước kiểm trực quan dùng chính bản đã push này, không sửa bản gốc.
- Phương pháp: dùng quy tắc ghép gần nhất một-một, tâm XY cách không quá 2 m của `tools/ghep.py`; sai khác kích thước chia cho kích thước nhỏ hơn như công cụ của đề. Cặp gần nhau là ứng viên tương ứng, cần người gán xác nhận danh tính.
- Các cuboid của Chung có 16 giá trị points; 7 giá trị sau chỉ số 8 đều bằng 0. Phép tính ở đây dùng tâm, yaw và kích thước tại chỉ số 0–8 đúng như công cụ hiện có, không cắt hoặc sửa dữ liệu nguồn.

## Frame 15

| Bản | Car | Pedestrian | Truck | Tổng |
| --- | ---: | ---: | ---: | ---: |
| Long trên CVAT | 2 | 4 | 1 | 7 |
| Chung trong repo | 3 | 3 | 1 | 7 |

Hai bản có cùng tổng số vật nhưng khác thành phần, chưa khớp hoàn toàn.

| Ứng viên cùng vật (tọa độ gần đúng của Chung) | Lệch tâm XY (m) | Lệch dài / rộng / cao | Lệch yaw | Kết quả số học |
| --- | ---: | --- | ---: | --- |
| Car (23.44, 6.28) | 0.207 | 1.0% / 0.8% / 4.3% | 0.16° | Trong ngưỡng |
| Car lớn (27.37, 3.73) | 0.063 | 0.8% / 0.4% / 4.7% | 0.63° | Trong ngưỡng; lớp cần xem ảnh |
| Truck (39.81, 0.19) | 0.642 | 10.0% / 5.1% / 7.4% | 3.77° | Trong ngưỡng |
| Pedestrian (31.06, -4.95) | 0.150 | 8.0% / 4.8% / 12.1% | 10.51° | Trong ngưỡng |
| Pedestrian (31.13, -4.24) | 0.047 | 13.0% / 19.7% / 3.6% | 0.46° | Rộng lệch quá 15% |
| Pedestrian (30.78, -3.47) | 0.222 | 50.1% / 4.8% / 8.3% | 1.23° | Dài lệch quá 15% |

Các bất đồng cần người gán đối chiếu:

1. Car (31.99, 6.76) của Chung không có ứng viên trong bản Long ở bán kính 2 m. Kích thước 5.29 × 1.76 × 1.87 m, occlusion=1. Camera cho thấy xe đỗ phía sau van bị che một phần; khối Chung chứa 79 điểm. Cần Long gán bổ sung sau khi đối chiếu đúng vật.
2. Pedestrian (23.47, -8.69) của Long không có ứng viên trong bản Chung. Camera cho thấy người mặc sáng màu bị cắt ở mép phải frame 15; khối Long chứa 163 điểm, không phải bị che hoàn toàn. Cần Chung bổ sung; Long tắt Q và kiểm truncated=có. Không dùng occlusion=1 chỉ để biểu diễn việc bị cắt bởi mép ảnh; nếu không bị vật khác che thì occlusion=0.
3. Hai Pedestrian lệch kích thước ở bảng trên: soi ba hình chiếu, thống nhất khối ôm sát; không tự lấy trung bình hai bản.
4. Truck của Chung có uncertain=có, còn Truck của Long đang uncertain=không theo giá trị trong nguồn. Cần đồng bộ quyết định đã chốt của nhóm cho xe buýt lớn; không suy ra lớp từ kích thước đơn thuần.
5. Xe lớn (27.37, 3.73): Chung gán Car, 4.99 × 2.20 × 2.10 m; Long cũng gán Car, khoảng 5.03 × 2.21 × 2.20 m. Camera frame 15 và các frame 16–21 cho thấy xe van/minibus màu xanh, thân cao và cửa sổ dọc hông. Theo guideline minibus nhỏ thuộc Van: đề xuất đổi thành Van nhất quán hai khúc; Quốc Anh cần ghi quyết định nhóm trước khi chốt. Đây là kết luận đề xuất từ quan sát, không suy từ kích thước đơn thuần.

Hợp các vật đã có trong hai bản cho 8 ứng viên ở frame 15. Lần rà tiếp camera và PCD vỉa hè trái phát hiện thêm hai người bị cả hai bản bỏ sót; danh sách cần đối chiếu vì vậy là 10 vật dự kiến: 3 xe nhỏ (trong đó xe xanh đề xuất Van), 6 Pedestrian và 1 Truck. Đây là cập nhật so với kết luận 8 vật trước đó; không coi hợp hai bộ nhãn là kiểm tra đầy đủ vật.

## Khúc Chung 15–24

- 63 cuboid Shape: 23 Car, 30 Pedestrian, 10 Truck. Đủ cả 10 frame có dữ liệu; không thấy tọa độ NaN/vô hạn, kích thước không dương, tên lớp ngoài guideline hoặc occlusion ngoài 0/1/2.
- gid đều trống: phù hợp dữ liệu Phase 1, chưa đánh giá tracking.
- Car ở (31.99, 6.76), frame 15, có occlusion=1 đúng như lời bàn giao.
- Truck có uncertain=có ở cả 15–24 đúng như lời bàn giao.

| Frame | Car | Pedestrian | Truck | Tổng |
| --- | ---: | ---: | ---: | ---: |
| 15 | 3 | 3 | 1 | 7 |
| 16 | 2 | 3 | 1 | 6 |
| 17 | 2 | 3 | 1 | 6 |
| 18 | 2 | 3 | 1 | 6 |
| 19 | 3 | 3 | 1 | 7 |
| 20 | 2 | 3 | 1 | 6 |
| 21 | 2 | 3 | 1 | 6 |
| 22 | 3 | 3 | 1 | 7 |
| 23 | 2 | 3 | 1 | 6 |
| 24 | 2 | 3 | 1 | 6 |

### Phạm vi 40 m cần xử lý

Tâm XY Truck vượt 40 m từ frame 16 (40.32 m) đến 24 (48.34 m). Tâm vượt ngưỡng chưa đủ kết luận toàn vật đã ra ngoài, vì xe dài.

Ước lượng khoảng cách XY nhỏ nhất từ gốc LiDAR đến hình chữ nhật khối theo yaw. Truck ở 16–24 có roll/pitch nhỏ; sai số hình học do bỏ qua chúng được chặn dưới 0.08 m, nên các số sau là xấp xỉ:

| Frame | Khoảng cách gần nhất (m) |
| --- | ---: |
| 20 | 39.74 |
| 21 | 41.04 |
| 22 | 41.51 |
| 23 | 42.90 |
| 24 | 43.91 |

Từ frame 21–24, ngay cả phần gần nhất của khối đang vẽ cũng vượt 40 m trong mặt phẳng XY, kể cả khi trừ biên sai số 0.08 m. Cần Chung đối chiếu dữ liệu và sửa phạm vi gán theo guideline; chưa tự xóa khối hoặc chọn mốc Outside thay chủ khúc.

## Trạng thái

Chưa sửa annotation của Long/Chung, chưa sửa bản goc/, chưa tự chốt đồng thuận Car/Van, chưa đánh dấu các vấn đề là đã sửa. Quốc Anh ghi quyết định lớp vào QUYET_DINH.md khi nhóm đã chốt.

## Kiểm trực quan bổ sung khúc 9–15 và 15–24

Đã xem camera của tất cả frame 9–24 trong backup gốc. Đã vẽ hình chiếu từ point cloud gốc để đối chiếu các vùng nghi vấn; đây chỉ là hình kiểm tra với khối hiện có, không tạo nhãn bằng mô hình hoặc nhãn từ nguồn ngoài.

### Long: nhóm ba người đi bộ bị bỏ sót ở 9–13

Ba người đi bộ phía trước trên vỉa hè bên phải nhìn thấy rõ từ frame 9 đến 13, nhưng trong bản Long các Track tương ứng chỉ có từ frame 14. Ở frame 9, vùng point cloud quanh x=32.5–34 m có ba cụm tách biệt theo y, nằm trong phạm vi 40 m:

| Vùng chẩn đoán ở frame 9 | Số điểm trong vùng |
| --- | ---: |
| y=-4.1 đến -3.4 m | 54 |
| y=-4.9 đến -4.3 m | 44 |
| y=-5.8 đến -5.1 m | 32 |

Các số này đếm trong vùng kiểm tra (x=32.5–34, z=-1.5–1.5 m), không phải khối gán mới và không thay thế việc kiểm điểm thuộc từng vật. Camera và ba hình chiếu cùng cho thấy cần Long bổ sung ba người ở 9–13 và nối đúng với các Track từ frame 14.

### Long: khối Pedestrian chỉ bắt được 3 điểm ở frame 9

Khối tại (22.055, -9.185), đang occlusion=1, chứa 3 điểm trong cuboid. Cần kiểm vị trí/kích thước và vật tương ứng; không đủ bằng chứng để tự xóa vật vì khối đặt lệch cũng có thể làm số điểm thấp.

### Cắt mép ảnh khác với che khuất

- Pedestrian ở mép phải frame 15 vẫn thấy một phần trong ảnh: cần truncated=có, Q=false; occlusion đánh giá riêng việc bị vật khác che.
- Van màu xanh ở frame 20–22 bị cắt mép trái camera; bản Chung vẫn truncated=không. Cần chủ khúc cập nhật thuộc tính này, đồng thời thống nhất lớp Van.
- Xe sedan đen đỗ phía trước van bắt đầu bị cắt mép trái trong phần 16–19; bản Chung vẫn truncated=không. Cần rà từng frame, không dùng occlusion thay cho truncated.

### Giới hạn của số điểm trong khối

Đã kiểm 111 cuboid-frame thuộc Long 9–15 và Chung 15–24. 102 khối không có roll/pitch được đếm theo khối quay yaw; 9 khối Truck của Chung ở 16–24 có roll/pitch nhỏ được kiểm bằng vùng yaw thu vào 0.1 m mỗi mặt, lớn hơn biên dịch chuyển do roll/pitch (<0.08 m), để lấy cận dưới bảo thủ. Cả 9 cận dưới đều lớn hơn 10 điểm. Chỉ khối Pedestrian nêu trên có dưới 10 điểm trong khối đã vẽ. Điểm nằm trong cuboid có thể lẫn mặt đường hoặc nền, nên con số lớn không tự chứng minh nhãn đúng hoặc mọi điểm đều thuộc vật.

Hình chẩn đoán và CSV số điểm chỉ giữ local ngoài repo trong `Day26_Long_local_backups/qc_media/`; không đưa ảnh camera hoặc point cloud đã tách lên Git. Bản gốc trong goc/ được giữ nguyên để chấm phần gán độc lập.

## Rà tiếp frame gối 9 và hai người bên trái

Tại frame 9, Quốc Anh có 12 vật, Long có 8. Ghép gần nhất theo công cụ của đề cho thấy 5 Pedestrian có trong bản Anh nhưng thiếu trong bản Long:

| Tọa độ trong bản Anh | Nhận diện qua camera | Số điểm trong khối hiện có |
| --- | --- | ---: |
| (23.11, 8.61) | Người đứng ở vỉa hè trái | 92 |
| (23.10, 7.98) | Người đứng ở vỉa hè trái | 71 |
| (33.17, -5.25) | Một trong ba người đi bộ phía trước bên phải | 33 |
| (33.36, -4.65) | Một trong ba người đi bộ phía trước bên phải | 45 |
| (33.02, -3.80) | Một trong ba người đi bộ phía trước bên phải | 54 |

Không chép các khối này thành bản gán độc lập của Long. Long dùng danh sách để đối chiếu vật, gán tay các frame còn thiếu rồi nối đúng danh tính.

Hai người đứng bên trái vẫn nhìn thấy ở camera frame 15. PCD frame 15 có hai cụm quanh x=24–25 m, y≈8.0–9.0 m; hai vùng kiểm z=-0.8–1.1 m và y=8.0–8.6 / 8.6–9.0 m chứa 85 / 108 điểm. Cả hai bản Long và Chung chưa có khối ở vị trí này. Cần bổ sung vào hai phía frame gối nếu chủ khúc xác nhận đúng vật và phạm vi.

Ở frame 9 còn 4 cặp vượt ngưỡng kích thước của công cụ:

| Cặp ứng viên | Lệch dài / rộng / cao |
| --- | --- |
| Pedestrian gần (14.71, -6.07) | 6.7% / 3.0% / 18.8% |
| Cyclist gần (20.35, 4.07) | 37.6% / 7.0% / 15.6% |
| Car gần (23.62, 6.16) | 14.0% / 2.0% / 15.8% |
| Xe xanh bản Anh gán Car gần (32.54, 3.53) | 42.0% / 6.0% / 44.2% |

Các tọa độ trong bảng lấy từ bản Anh. Cần hai chủ khúc so ba hình chiếu; không mặc định bản Anh hay Long luôn đúng chỉ từ sai khác số học.

## Bản ghép thử để QC

- Nguồn ghép: đủ 4 tệp P1, gồm bản STT 1 vừa được push tại `35ccac6`, STT 2, bản độc lập STT 3 tại `e1b376b` và STT 4.
- Chạy đúng `tools/ghep.py` với 4 tệp theo thứ tự STT: tạo 253 Shape trên 25 frame và 33 dòng bất đồng: frame 4 có 19, frame 9 có 10, frame 15 có 4.
- 33 dòng là lỗi do công cụ bắt được, không phải tổng mọi lỗi chất lượng. Ví dụ hai người cùng bị bỏ sót không xuất hiện trong CSV bất đồng.
- File ghép và CSV chỉ giữ local ngoài repo: `Day26_Long_local_backups/nhom_p1_qc.zip`, `nhom_p1_qc.json`, `khac_biet_p1_qc.csv`.
- Đã nhập bản ghép thành task riêng [P1-QC-Nhom-DRAFT — task 15](http://localhost:8080/tasks/15), [job 15](http://localhost:8080/tasks/15/jobs/15). API xác nhận 253 Shape, 0 Track. Task độc lập 14 không bị thay đổi.
- Chưa chép bản nháp vào `nop_bai/p1/nhom.json`, chưa tạo commit mốc `Phase 1`, chưa đánh dấu đã xử lý bất đồng. Tự kiểm P1 hiện còn 1 lỗi thiếu `nhom.json`; chỉ chốt tệp này sau khi chủ khúc sửa và nhóm xử lý xong QC.

### Thứ tự sửa khúc Long

1. Ở task độc lập 14, gán bổ sung hai người bên trái và ba người đi bộ bên phải trong các frame còn thiếu của 9–15; đối chiếu frame gối 9 với Anh.
2. Ở frame 15, bổ sung Car phía sau van gần (32.0, 6.8); giữ người sát mép phải và sửa Q/truncated theo quan sát.
3. Đồng bộ thuộc tính xe buýt lớn theo quyết định nhóm hiện có: Truck, uncertain=có. Đề xuất lớp Van cho xe xanh để Quốc Anh chốt.
4. So kích thước ở hai frame gối; sửa trên CVAT, lưu và xuất lại bản làm việc `nop_bai/p1/3.json`. Giữ nguyên `nop_bai/p1/goc/3.json`.
5. Trưởng nhóm ghép lại, kiểm cả CSV và camera/PCD; chỉ chốt Phase 1 khi các vấn đề đã được xử lý. Gid tiếp tục để trống trong Phase 1; chưa tự cấp số thay thứ tự bàn giao của nhóm.


## Tiến độ sau khi đồng bộ repo và xuất lại bản Long

- Repo nhóm đã cập nhật đến `dac12eb`: Trà/Quốc Anh đã xử lý frame gối 4; Chung đã đổi xe xanh sang Van, thêm người sát mép phải frame 15, sửa truncated và bỏ Truck ở 21–24.
- Long đã sửa trực tiếp task 14 theo yêu cầu: bổ sung ba người frame 9–13, giữ hai người bên trái đã gán, thêm Car frame 9–15; đổi xe xanh thành Van; kéo Truck dài 12 m, uncertain=có; thu gọn Pedestrian và Cyclist.
- Đã xuất lại bản native CVAT vào `nop_bai/p1/3.json`, gồm 35 Shape và 15 Track trên toàn task; công cụ ghép lọc đúng khúc 9–15. Không thay bản gốc `goc/3.json` (SHA256 vẫn `4395089b0672e5c0b38fdb1efa29b5c2dd6066f4ce5fbe6abf92366f993f57c1`).
- Ghép thử bản hiện tại cho 280 Shape, 6 dòng bất đồng: frame 4 không còn dòng nào, frame 9 còn 2, frame 15 còn 4. So với lần kiểm trước 253 Shape/33 dòng, thay đổi này là kết quả cập nhật của cả nhóm, không chỉ riêng Long.

| Frame | Bất đồng còn lại | Hướng xử lý |
| --- | --- | --- |
| 9 | Pedestrian (22.1, -9.2) chỉ Long có | Kiểm lại vị trí và điều kiện số điểm; khối trước sửa chỉ bắt 3 điểm |
| 9 | Car (32.0, 6.3) khác kích thước | Long đang dùng kích thước tham chiếu Chung 5.29×1.76×1.87 m, Anh dùng 4.12×1.78×1.33 m; cần soi lại và chốt chung |
| 15 | Hai Pedestrian bên trái chỉ Long có | Chung cần bổ sung hai vật quanh (24.5, 8.8) và (24.5, 8.3) |
| 15 | Pedestrian (23.5, -8.7) lệch kích thước | Long rà lại khối, Q/truncated và đối chiếu bản Chung đã bổ sung |
| 15 | Truck khác kích thước | Long đã dài 12 m theo chốt nhóm; Chung hiện dài 8.82 m |

Tổng 6 dòng tính cả hai Pedestrian bên trái thành hai dòng riêng. Bản ghép mới vẫn là nháp, chưa chốt `nop_bai/p1/nhom.json`. Phase 2 chưa có tệp nộp, SO_ID.csv mới có tiêu đề và báo cáo nhóm/cá nhân còn phần cần thành viên hoàn thiện.


### Rà tiếp sau lần push cập nhật Long

- Đã kiểm camera/PCD rộng quanh (22.1, -9.2): frame 9 không có cụm người đủ điểm, chỉ 3 điểm rời; frame 10–15 có cụm rõ. Bản P1 của Long đã không cho hiện khối tại 9, hiện lại ở 10; không xóa danh tính Track. Khi làm P2 phải rà lại occluded/ngoài vùng và gid theo chuỗi, không tự hiểu người này là vật mới ở frame 10.
- Người sát mép phải frame 15 đã căn lại theo cụm điểm, kích thước Long 0.72×0.60×1.83 m; Q=false, truncated=có, occlusion=0. Bản Chung đang 1.20×0.88×2.01 m nên vẫn cần chốt kích thước.
- Ghép thử hiện có 280 Shape và 5 dòng bất đồng: 1 ở frame 9 (Car), 4 ở frame 15 (hai người bên trái chỉ Long có, người sát mép phải khác kích thước, Truck khác kích thước). Frame 4 không còn bất đồng theo công cụ.
- Đã làm mới task QC 15 thành 280 Shape sau khi xác nhận nó vẫn đúng bản nháp cũ chưa có sửa tay, và giữ snapshot trước làm mới ở ngoài repo.
- Tự kiểm cấu trúc P1 hiện còn 1 lỗi: thiếu nhom.json. Chưa chốt bản nháp thành tệp nộp trong khi còn 5 bất đồng. P2 chưa có tệp nào, SO_ID.csv chưa có dòng dữ liệu. Báo cáo của Trà đã hết placeholder; báo cáo Anh/Long/Chung và báo cáo nhóm còn phần chưa hoàn thiện.
- Bảng chuẩn bị nhận/giao ID của Long: [BAN_GIAO_LONG.md](BAN_GIAO_LONG.md). Các ô chờ gid là việc chưa thực hiện, không phải số ID thật.


## Chốt kích thước theo xác nhận của Long

- Đã pull bản Chung tại `b834d1f`: Truck đã dài 12 m và hai Pedestrian bên trái đã được bổ sung.
- Long xác nhận chốt Car frame 9 theo Anh và người áo sáng frame 15 theo nhóm. Đã sửa trên CVAT, đọc lại API và xuất native vào bản làm việc `nop_bai/p1/3.json`.
- Car frame 9: 4.12×1.78×1.33 m; tâm và đáy theo bản Anh; occlusion=1, uncertain=có.
- Người áo sáng frame 15: 0.89×0.8838×2.0144 m; tâm và đáy theo bản Chung; Q=false, truncated=có, occlusion=0.
- Ghép thử bốn bản hiện tại: 280 Shape, 0 Track, 0 dòng bất đồng ở frame 4/9/15. Đây là kiểm tra frame gối của công cụ, không thay thế kiểm trực quan toàn chuỗi hoặc xác nhận đã nộp bài.
- Bản gốc `nop_bai/p1/goc/3.json` giữ nguyên SHA256 `4395089b0672e5c0b38fdb1efa29b5c2dd6066f4ce5fbe6abf92366f993f57c1`.
- Bản ghép/CSV vẫn ở thư mục local ngoài repo; chưa tạo commit mốc Phase 1 hoặc nộp form thay trưởng nhóm.
