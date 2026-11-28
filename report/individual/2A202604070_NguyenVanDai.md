# Báo cáo Day 14 — Nguyễn Văn Đại — 2A202604070

- Mã học viên dùng với `--student`: `2A202604070`
- `seed_tag` trong `frames_A.txt`: `82ac3100fd`

## 1. Dự đoán trước sweep

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: **`score_thr`, tăng từ 0.1 lên khoảng 0.3–0.4**. `min_points` chỉ đóng vai trò phụ.
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?):
  - Với cấu hình gốc, model ra 93 hộp trên 3 frame tập A. Sau khi sửa tay, chỉ 35 hộp khớp với nhãn của tôi. Tôi phải xóa 58 hộp, thêm 2 hộp và không phải sửa hộp nào. Chi phí là 19.4, trong đó 17.4 là chi phí xóa. Vấn đề chính ở tập A là hộp thừa, không phải hộp sót hay hộp sai.
  - Trong ảnh `png_A`, hộp thừa tập trung ở `s05f37` (xóa 36 trên 43 hộp, nhiều hộp xanh lá và đỏ nằm trên bụi và tán cây ven đường) và `s01f26` (xóa 15 trên 31 hộp, gồm hộp trên đảo giao thông và hàng xe đạp công cộng). `s04f36` khá sạch (xóa 7 trên 19 hộp). Ngưỡng gốc 0.1 rất thấp nên giữ lại cả những dự đoán mơ hồ này.
  - Tôi dự đoán các hộp thừa phần lớn có độ tin cậy thấp hơn xe thật, nên tăng `score_thr` lên 0.3–0.4 sẽ bỏ được phần lớn trong 58 hộp phải xóa (mỗi hộp 0.3). Ở buổi giảng, lọc `score_thr=0.4` kèm `min_points=5` cũng đã bỏ nhiều hộp thừa trên bụi cây ở `s01f39` và `s05f40`. Tôi nghĩ `min_points` kém hiệu quả hơn vì bụi và tán cây vẫn chứa nhiều điểm LiDAR trong hộp.
  - Rủi ro: nếu tăng quá cao (0.5), có thể mất xe ở xa hoặc người đi bộ có điểm tin cậy thấp. Mỗi vật thật mất đi phải thêm lại với giá 1.0, tương đương khoảng 3–4 hộp thừa. Vì vậy chỉ có lợi khi số hộp thừa được bỏ nhiều hơn hẳn số vật thật bị mất. Tăng ngưỡng cũng không thể tạo ra 2 hộp sót mà tôi đã phải thêm tay.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 58 | 2 | 0 | 19.4 |
| `best_config.json` | 14 | 3 | 0 | 7.2 |

Chi phí theo từng frame (xóa/thêm/sửa → chi phí):

| Frame | Gốc | `best_config.json` |
|---|---|---|
| `s01f26` | 15/0/0 → 4.5 | 5/0/0 → 1.5 |
| `s04f36` | 7/1/0 → 3.1 | 1/2/0 → 2.3 |
| `s05f37` | 36/1/0 → 11.8 | 8/1/0 → 3.4 |

- Tham số đã đổi trong `best_config.json`: chỉ `score_thr`, từ 0.1 lên **0.5**. `min_points` giữ 0 (mặc định), các tham số còn lại không đổi.
- Lưới đã quét: `score_thr` ∈ {0.1, 0.2, 0.3, 0.4, 0.5} × `min_points` ∈ {0, 5, 10}. Chi phí theo `score_thr` (với `min_points=0`): 0.1 và 0.2 → 19.4; 0.3 → 18.3; 0.4 → 10.2; 0.5 → 7.2. `min_points` ảnh hưởng nhỏ: ở `score_thr` thấp chỉ giảm 19.4 → 18.2 → 17.3 khi tăng 0 → 5 → 10, và từ `score_thr` 0.4 trở lên thì không còn tác dụng. Vì hòa nên script giữ `min_points=0`.
- Kết quả leave-one-out (dán nguyên văn các dòng `scripts/pp_sweep.py` in ra vào đây): 

  ```text
  Leave-one-out (chọn trên các frame còn lại, chấm trên frame bỏ ra):
    s01f26: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 1.5 (tốt nhất có thể 1.5)
    s04f36: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 2.3 (tốt nhất có thể 2.3)
    s05f37: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 3.4 (tốt nhất có thể 3.4)
  ```

  Cả 3 lượt (bỏ lần lượt `s01f26`, `s04f36`, `s05f37`) đều chọn lại đúng cấu hình `score_thr=0.5`, `min_points=0`. Chi phí trên frame bị bỏ ra là 1.5, 2.3 và 3.4, bằng đúng mức tốt nhất có thể của từng frame, nên độ hối tiếc (regret) bằng 0.
- Cấu hình có ổn định trên từng frame không? Có trên 3 frame này: không frame nào tệ đi (4.5 → 1.5, 3.1 → 2.3, 11.8 → 3.4). Mức cải thiện không đều. `s04f36` chỉ giảm 0.8 vì bỏ được 6 hộp thừa (−1.8) nhưng phải thêm lại 1 vật thật bị lọc mất (+1.0). Tôi vẫn chọn cấu hình này vì mức giảm lớn (63%), leave-one-out nhất quán, và mất chỉ 1 vật thật so với 44 hộp thừa được bỏ. Tôi chưa tin hoàn toàn vì hai lý do: (1) 0.5 nằm ở **biên của lưới** và chi phí vẫn còn giảm khi tăng ngưỡng, nên chưa biết giá trị tối ưu thật; (2) chỉ có 3 frame với đúng 1 vật thật bị mất, nên khó biết ngưỡng này có làm mất nhiều vật thật hơn ở cảnh khác hay không. Tập B (12 frame) là phép thử độc lập hơn.

## 3. Trước/sau (bước 8)

`s05f37` (thay đổi lớn nhất, 11.8 → 3.4). Trái: cấu hình gốc. Phải: `best_config.json`.

![so sánh s05f37](../../d14_2A202604070/compare/s05f37.jpg)

`s04f36` (frame duy nhất mất vật thật, 3.1 → 2.3):

![so sánh s04f36](../../d14_2A202604070/compare/s04f36.jpg)

- `scripts/pp_compare.py` báo giảm **63%** công sửa trên tập A (tổng 19.4 → 7.2; từng frame: 4.5 → 1.5, 3.1 → 2.3, 11.8 → 3.4).
- Nhìn ảnh `s05f37`: hộp đỏ (xóa) giảm từ 36 xuống 8. Phần lớn hộp đỏ bị bỏ nằm trên bụi cây và tán cây hai bên đường. Các hộp xanh lá (đúng) giữ nguyên. Còn lại 8 hộp đỏ có điểm tin cậy ≥ 0.5 nhưng vẫn sai, nằm trên cây bên lề và một hộp sát vị trí xe ego, nghĩa là lọc bằng `score_thr` không loại hết được.
- Nhìn ảnh `s04f36`: hộp xanh dương (thêm) tăng từ 1 lên 2. Hộp mới bị mất là một vật nhỏ ở mép trái (nhiều khả năng người đi bộ hoặc xe đạp, vì hộp nhỏ), có điểm tin cậy dưới 0.5 nên bị lọc. Một hộp xanh dương lớn ở phía trên-trái bị sót ở **cả hai** cấu hình (nhiều khả năng là xe tải/xe buýt mà model KITTI không có lớp này), nên không tune ngưỡng nào cứu được.
- Dự đoán ở mục 1 đúng hay sai? **Đúng một phần.**
  - Đúng về tham số chính: `score_thr` là tham số quyết định, và `min_points` chỉ đóng vai trò phụ (chỉ giảm được 19.4 → 17.3 ở ngưỡng thấp, không tác dụng từ `score_thr` ≥ 0.4). Đúng về hướng: số xóa giảm từ 58 xuống 14 (−44 hộp, tương ứng −13.2 chi phí), và xóa vẫn là phần chi phí lớn nhất.
  - Sai về độ lớn: tôi dự đoán 0.3–0.4 là đủ. Thực tế `score_thr=0.3` gần như không giúp gì (19.4 → 18.3), `0.4` giảm còn 10.2, và tốt nhất là **0.5**, mức mà tôi đã coi là rủi ro. Nghĩa là các hộp thừa trên cây có điểm tin cậy khá cao (0.3–0.5), cao hơn tôi nghĩ.
  - Rủi ro tôi nêu đã xảy ra nhưng nhỏ hơn lợi ích: tăng ngưỡng làm mất 1 vật thật (thêm 2 → 3, +1.0), đúng với ước tính 1 vật thật tương đương 3–4 hộp thừa. Được −13.2 mất +1.0 nên tổng giảm 12.2 (19.4 → 7.2). Sửa vẫn bằng 0, vì ngưỡng điểm không làm đổi vị trí hay kích thước hộp.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202604070/frames_B.txt --config d14_2A202604070/best_config.json --gt d14_2A202604070/ref_B.json`:

| Cấu hình | Dự đoán | Khớp | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|---:|---:|
| Gốc (`score_thr` 0.1) | 344 | 115 | 229 | 2 | 10 | 75.7 |
| `best_config.json` (`score_thr` 0.5) | 154 | 114 | 40 | 3 | 9 | **19.5** |

Cấu hình đã tune giảm công sửa tập B từ 75.7 xuống 19.5, tức giảm **74%** (cao hơn mức 63% trên tập A). Số liệu gốc lấy từ `scripts/pp_prelabel.py --frames d14_2A202604070/frames_B.txt --gt d14_2A202604070/ref_B.json` (không có `--config`).

Cấu hình `best_config.json` dự đoán 154 hộp cho 12 frame; nhãn của tôi có 117 hộp, khớp 114. Như vậy khoảng 74% hộp dự đoán được giữ lại (114/154) và 97% vật thật được phát hiện (114/117).

Chi phí theo frame (xóa/thêm/sửa → chi phí):

| Frame | Xóa | Thêm | Sửa | Chi phí đã tune | Chi phí gốc |
|---|---:|---:|---:|---:|---:|
| `s02f04` | 3 | 0 | 0 | 0.9 | 5.7 |
| `s02f24` | 3 | 0 | 0 | 0.9 | 8.4 |
| `s02f40` | 5 | 0 | 0 | 1.5 | 8.1 |
| `s03f03` | 2 | 2 | 0 | 2.6 | 4.8 |
| `s03f24` | 4 | 0 | 0 | 1.2 | 9.3 |
| `s03f56` | 4 | 1 | 0 | 2.2 | 9.4 |
| `s04f01` | 4 | 0 | 4 | 3.2 | 5.0 |
| `s04f17` | 2 | 0 | 2 | 1.6 | 2.5 |
| `s04f43` | 0 | 0 | 0 | 0.0 | 2.7 |
| `s05f03` | 7 | 0 | 1 | 2.6 | 6.8 |
| `s05f20` | 4 | 0 | 0 | 1.2 | 8.4 |
| `s05f43` | 2 | 0 | 2 | 1.6 | 4.6 |

Cấu hình đã tune tốt hơn gốc ở cả 12 frame. Các frame gốc tệ nhất (`s03f24`, `s03f56`, `s02f24`, `s05f20`, 8.4 đến 9.4) là những frame có nhiều Cyclist và Pedestrian dự đoán thừa (gốc dự đoán 34 đến 37 hộp so với 8 đến 12 hộp sau khi tune), nên ngưỡng 0.5 giúp nhiều nhất ở đó.

- Loại box tốn công sửa nhất ở tập B: **hộp thừa (phải xóa)**. 40 hộp xóa tốn 12.0, chiếm khoảng 62% tổng 19.5. Hộp phải sửa (9 hộp) tốn 4.5 (23%) và hộp phải thêm (3 hộp) tốn 3.0 (15%). Tính theo từng hộp thì hộp sót là đắt nhất (1.0 mỗi hộp so với 0.5 và 0.3), nhưng chỉ có 3 hộp. Frame tốn nhất là `s04f01` (3.2: xóa 4, sửa 4). Cả 9 hộp phải sửa nằm ở sequence 04 và 05 (`s04f01`: 4, `s04f17`: 2, `s05f43`: 2, `s05f03`: 1), còn sequence 02 và 03 không có hộp nào phải sửa. Báo cáo của script không cho biết hộp bị sửa vì sai vị trí, kích thước hay yaw, nên tôi chưa kết luận được nguyên nhân.
- Đối chiếu gốc và đã tune trên tập B: xóa giảm từ 229 xuống 40 (−189 hộp, −56.7), sửa giảm từ 10 xuống 9 (−0.5), thêm tăng từ 2 lên 3 (+1.0). Tổng giảm 56.2 (75.7 → 19.5). Số hộp khớp chỉ giảm từ 115 xuống 114, tức ngưỡng 0.5 chỉ làm mất thêm 1 vật thật trên 117, nên mối lo mất vật thật ở mục 2 chưa thành hiện thực nghiêm trọng trên tập B. Cấu hình này được chọn từ tập A rồi áp dụng nguyên vẹn lên tập B nên đây là phép kiểm tra ngoài mẫu (out-of-sample) cho kết luận ở mục 2.
- Cấu hình gốc ở tập B cũng sinh ra cảnh báo kích thước ở 3 frame (`s02f40`: 3, `s04f01`: 2, `s05f20`: 1); cấu hình đã tune không còn cảnh báo nào.

## 5. Giới hạn

- **Chỉ 3 frame để tune.** `score_thr=0.5` là giá trị lớn nhất trong lưới và chi phí vẫn đang giảm, nên tối ưu thật có thể cao hơn mà tôi chưa kiểm tra. Trên 3 frame chỉ có 1 vật thật bị mất do lọc (tập B mất thêm 1 trên 117), nên vẫn chưa đủ để biết ngưỡng này làm mất bao nhiêu vật thật ở cảnh khác (ví dụ xe xa, người đi bộ). Leave-one-out nhất quán nhưng cũng chỉ dựa trên 3 frame này.
- **Model KITTI không có lớp Truck/Bus.** Trong ảnh so sánh `s04f36` và `s05f37` có hộp lớn bị sót ở cả cấu hình gốc lẫn cấu hình đã tune (nhiều khả năng là xe tải/xe buýt, tôi đoán từ kích thước hộp trên ảnh). Các quy tắc đổi lớp theo kích thước trong cấu hình (`truck_l_min`, `bus_l_min`…) không được kích hoạt (cảnh báo kích thước = 0), và không tham số ngưỡng điểm nào cứu được những hộp này.
- **Tập B chỉ có 12 frame và cùng nguồn dữ liệu với tập A** (cùng cảm biến, cùng 5 sequence), do một người gán nhãn. Mức giảm 74% chưa chắc giữ được ở khu vực, thời tiết hay cảm biến khác. Ngưỡng 0.5 cũng chưa được thử trên loại cảnh có nhiều vật nhỏ ở xa.
- **Nhãn tham chiếu do tôi tự sửa từ pre-label.** `ref_B.json` bắt đầu từ hộp mô hình dự đoán, nên có thể thiên về giữ lại hộp gần đúng và đánh giá thấp công sửa thật. Một người khác sửa độc lập có thể cho nhãn khác.
- **Chi phí là công thức, không phải thời gian sửa thật.** Trọng số 0.3/1.0/0.5 là ước lượng. Phép đo chỉ tính trong 50 m, so khớp theo IoU BEV ≥ 0.3, bỏ qua chiều cao (z) và lật hướng 180°, nên hộp lệch độ cao hoặc ngược đầu vẫn có thể được tính là khớp.
- **Hộp thừa còn lại ở `score_thr=0.5`.** Ở `s05f37` vẫn còn 8 hộp sai có điểm cao (trên cây ven đường và một hộp sát xe ego), và ở tập B vẫn phải xóa 40 hộp. Ngưỡng điểm không phân biệt được các hộp này với vật thật.