# Báo cáo Day 14 — Trần Phạm Hoàng Phong — 2A202603198

- Mã học viên dùng với `--student`: `2A202603198`
- `seed_tag` trong `frames_A.txt`: `393590736f`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: Kết hợp tăng cả score_thr (từ 0.1 lên khoảng 0.3 >) và min_points (>10).
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Trên 3 frame tập A, lượng box thừa nhiều hơn rất nhiều so với box sót (xóa 87 box chiếm 26.1 / 36.6 chi phí, trong khi thêm 5 box). Nhìn ảnh BEV và khi sửa tay trên CVAT, nhiều box thừa rơi vào vật thể ảo ở bụi cây, cột có score thấp và ít điểm LiDAR. Do đó kết hợp tăng score_thr (lọc box tin cậy thấp) và min_points (lọc box quá thưa điểm) kỳ vọng sẽ giảm mạnh số box cần xóa (0.3/box), nhưng chỉ nên tăng ở mức vừa phải để không lọc nhầm vật thật ở xa hoặc nhỏ làm tăng số box phải thêm (1.0/box).

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 87 | 5 | 11 | 36.6 |
| `best_config.json` | 12 | 13 | 7 | 20.1 |

- Tham số đã đổi trong `best_config.json`: `score_thr` từ `0.1` → `0.5` (giữ nguyên `min_points = 0`).
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra): 
 - s01f58: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 9.4 (tốt nhất có thể 9.3)
 - s02f42: cấu hình chọn {'score_thr': '0.4', 'min_points': '0'} → 8.0 (tốt nhất có thể 6.4)
 - s03f45: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 4.3 (tốt nhất có thể 4.2)
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: Cấu hình score_thr = 0.5, min_points = 0 khá ổn định trên 3 frame tập A: có 2/3 lượt leave-one-out (s01f58 và s03f45) đều chọn đúng score_thr = 0.5 và chỉ kém mức tốt nhất có thể 0.1 (9.4 vs 9.3 và 4.3 vs 4.2); lượt còn lại (s02f42) chọn mức sát kề score_thr = 0.4 (8.0 vs 6.4). Tôi vẫn chọn best_config.json vì nó giảm tổng chi phí trên tập A từ 36.6 xuống 20.1 (cắt mạnh box thừa cần xóa từ 87 xuống 12 và box cần sửa từ 11 xuống 7, bù vượt trội cho việc số box phải vẽ thêm tăng từ 5 lên 13). Tuy nhiên, do chỉ tune trên 3 frame nên tôi vẫn cẩn thận rà soát vật bị bỏ sót khi dùng cấu hình này cho tập B.

## 3. Trước/sau (bước 8)

![so sánh](../../d14_2A202603198/compare/s02f42.jpg)

- `scripts/pp_compare.py` báo giảm **45%** công sửa trên tập A (`36.6` → `20.1`).

- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: dDự đoán ở mục 1 đúng phần score_thr (tăng lên 0.5 giúp cắt xóa: 87 → 12, sửa: 11 → 7, bù cho thêm: 5 → 13, giảm 45% chi phí) và chưa đúng phần min_points (min_points = 0 giữ nguyên, ở score_thr >= 0.3 các mức 0, 5, 10 không đổi kết quả).

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202603198/frames_B.txt --config d14_2A202603198/best_config.json --gt d14_2A202603198/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 44 | 30 | 24 | 55.2 |

- Loại box tốn công sửa nhất ở tập B: Nhóm tốn công nhất là **vẽ thêm vật thể bị model bỏ sót** (`30` box, chiếm `30.0 / 55.2` tổng chi phí, tức hơn 54%), tập trung chủ yếu ở **`Pedestrian`** (sót `10` box), **`Truck`** (sót `7` box) và **`Bus`** (sót `5` box), ngoài ra còn `Car` (`5`) và `Cyclist` (`3`). Nguyên nhân là mô hình huấn luyện trên KITTI không có lớp `Truck`/`Bus`, yếu với `Pedestrian`, kết hợp ngưỡng `score_thr = 0.5` lọc khá chặt. Với nhóm **chỉnh sửa** (`24` box = `12.0` điểm), phần lớn là `Car` (`22` box) và `Cyclist` (`2` box); nhóm **xóa box thừa** (`44` box = `13.2` điểm) chủ yếu là `Car` (`25`), `Cyclist` (`17`) và `Pedestrian` (`2`).

## 5. Giới hạn
- Tập tune A chỉ có 3 frame nên kết quả sweep dễ overfit; `score_thr = 0.5` cũng nằm ở biên trên của lưới thử nghiệm và chưa thử thêm các tham số khác (như ngưỡng riêng theo từng lớp `thr_car`/`thr_cyc`/`thr_ped`).
- Mô hình PointPillars huấn luyện trên dữ liệu KITTI (LiDAR 64 tia, chỉ 3 lớp `Car`/`Cyclist`/`Pedestrian`) nên khi sang VF không nhận diện trực tiếp `Truck`/`Bus` và bỏ sót nhiều `Pedestrian` (10/11 người ở tập B).
- Công thức `0.3·xóa + 1.0·thêm + 0.5·sửa` chỉ là trọng số ước lượng trong bán kính 50 m (và không phạt lỗi ngược đầu 180°), chưa phản ánh đúng thời gian thao tác thực tế trên CVAT.
