# Báo cáo Day 14 — Hoàng Minh Hải — 2A202603275

- Mã học viên dùng với `--student`: `2A202603275`
- `seed_tag` trong `frames_A.txt`: `82ac3100fd`

## 1. Dự đoán trước sweep (bước 5b)

Được soạn với hỗ trợ AI theo yêu cầu học viên, trước khi chạy sweep. Đây là giả thuyết dựa trên ảnh và số đo tập A, chưa phải kết quả thử cấu hình. Học viên chưa tự viết hoặc xác nhận lập luận này, do đó mục này có thể không đáp ứng quy định dùng AI trong RULES.md.

- Tham số dự đoán giảm công sửa nhiều nhất là `score_thr`. Dự đoán tăng từ 0,1 lên khoảng 0,4 sẽ giảm nhiều hộp thừa, đặc biệt các hộp chiếu lên cây và hàng rào. Cấu hình gốc cần xóa 59 hộp, thêm 2 và sửa 1, chi phí 20,2 trên bản nhãn A có AI hỗ trợ.
- Dự đoán `min_points=10` có thể giúp loại một số hộp rất ít điểm. Tác dụng có thể nhỏ hơn tăng `score_thr` vì nhiều hộp nhận nhầm cây vẫn chứa nhiều điểm LiDAR.
- Tăng ngưỡng cũng có thể bỏ vật thật ở xa. Chi phí thêm một hộp là 1,0, cao hơn chi phí xóa một hộp 0,3. Vì vậy dự đoán chỉ đúng nếu mức giảm hộp thừa đủ bù số vật thật bị bỏ sót. Cần kiểm cả tổng chi phí và leave-one-out trước khi chọn cấu hình.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | | | | |
| `best_config.json` | | | | |

- Tham số đã đổi trong `best_config.json`: ...
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra): ...
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: ...

## 3. Trước/sau (bước 8)

![so sánh](../../d14_2A202603275/compare/<frame>.jpg)

- `scripts/pp_compare.py` báo giảm (hoặc tăng) ...% công sửa trên tập A.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: ...

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202603275/frames_B.txt --config d14_2A202603275/best_config.json --gt d14_2A202603275/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| | | | |

- Loại box tốn công sửa nhất ở tập B: ...

## 5. Giới hạn

- Nêu ít nhất 2 giới hạn (ví dụ: chỉ 3 frame tune; model KITTI không có Truck/Bus; chi phí là công thức, chưa phải thời gian sửa thật): ...

## Hỗ trợ AI và trạng thái rà nhãn tập A

Codex đã trực tiếp rà ảnh 7 camera, BEV, các lát Top/Side/Front của point cloud và cập nhật cuboid Shape trên CVAT theo yêu cầu học viên. Các sửa đổi do AI thực hiện, học viên chưa tự xác nhận nhãn.

| Frame | Pre-label gốc | Shape đã lưu |
|---|---:|---:|
| s02f30 | 20 | 12 |
| s03f49 | 44 | 7 |
| s05f14 | 24 | 12 |
| Tổng | 88 | 31 |

- Xóa 58 dự đoán nhận nhầm cây, hàng rào, xe gắn LiDAR hoặc trùng cùng vật. Thêm một Shape Truck ở s05f14.
- Đổi hộp pp_id 23 ở s03f49 từ Car thành Bus và căn lại tâm, yaw, kích thước theo cụm điểm xe buýt. Bật occluded vì bị dải phân cách che phần thân dưới. Kích thước 10,60 × 2,65 × 2,90 m, tâm (15,72; −41,95; −0,20) m, yaw 1,46 rad.
- Thêm Truck ở s05f14 với kích thước 7,00 × 2,90 × 3,50 m, tâm (−1,55; 34,10; −0,02) m, yaw 4,7124 rad. Chiều rộng bao gồm phần nhô ra được quan sát ở mặt trước.
- Giữ một Cyclist cho mỗi người đang đi xe ở s03f49. Hộp pp_id 8 được đổi từ Pedestrian sang Cyclist, dài 1,90 m và căn yaw 4,7124 rad. Hộp pp_id 31 được xóa trong lần rà cuối vì nhận nhầm nền phía sau cùng người đi xe. Hộp pp_id 10 cũng được xóa do trùng hướng nhìn nhưng nằm trên nền phía sau người đi xe.
- Phần đuôi Bus và Truck bị che, chiều dài được ước lượng từ thân xe nhìn thấy, kích thước tham chiếu và point cloud. Đây là giới hạn của nhãn có AI hỗ trợ.
- Đã đọc lại dữ liệu lưu từ CVAT job 28. Có 31 cuboid Shape và 0 Track. File `ref_A.json` khớp toàn bộ hình học, lớp và occluded ở độ chính xác 0,0001 m/rad, fingerprint `83ee3d5b`.
- Ảnh kiểm sau sửa nằm tại `d14_2A202603275/review_A/`. Tệp này là ảnh chiếu nhãn đã sửa, phục vụ kiểm nhãn.

Số đo cấu hình gốc so với bản nhãn A có AI hỗ trợ từ `pp_prelabel.py --gt ref_A.json`

| Frame | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| s02f30 | 8 | 0 | 0 | 2,4 |
| s03f49 | 38 | 1 | 1 | 12,9 |
| s05f14 | 13 | 1 | 0 | 4,9 |
| Tổng | 59 | 2 | 1 | 20,2 |

Số ghép đo chi phí có thể khác số thao tác thực tế vì script ghép hộp theo BEV IoU ≥ 0,3. Chi phí là `0.3 × xóa + 1.0 × thêm + 0.5 × sửa`, chưa phải thời gian lao động.
