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
| `best_config.json` | | | | |

- Tham số đã đổi trong `best_config.json`: ...
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra): ...
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: ...

## 3. Trước/sau (bước 8)

![so sánh](../../d14_2A202603198/compare/<frame>.jpg)

- `scripts/pp_compare.py` báo giảm (hoặc tăng) ...% công sửa trên tập A.

- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: ...

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202603198/frames_B.txt --config d14_2A202603198/best_config.json --gt d14_2A202603198/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| | | | |

- Loại box tốn công sửa nhất ở tập B: ...

## 5. Giới hạn
- Nêu ít nhất 2 giới hạn (ví dụ: chỉ 3 frame tune; model KITTI không có Truck/Bus; chi phí là công thức, chưa phải thời gian sửa thật): ...
