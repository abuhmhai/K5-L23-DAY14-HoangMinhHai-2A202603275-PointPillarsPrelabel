# Báo cáo Day 14 — Hoàng Minh Hải — 2A202603275

- Mã học viên dùng với `--student`: `2A202603275`
- `seed_tag` trong `frames_A.txt`: `82ac3100fd`

## 1. Dự đoán trước sweep (bước 5b)


- Tham số dự đoán giảm công sửa nhiều nhất là `score_thr`. Dự đoán tăng từ 0,1 lên khoảng 0,4 sẽ giảm nhiều hộp thừa, đặc biệt các hộp chiếu lên cây và hàng rào. Cấu hình gốc cần xóa 59 hộp, thêm 2 và sửa 1, chi phí 20,2 trên bản nhãn A có AI hỗ trợ.
- Dự đoán `min_points=10` có thể giúp loại một số hộp rất ít điểm. Tác dụng có thể nhỏ hơn tăng `score_thr` vì nhiều hộp nhận nhầm cây vẫn chứa nhiều điểm LiDAR.
- Tăng ngưỡng cũng có thể bỏ vật thật ở xa. Chi phí thêm một hộp là 1,0, cao hơn chi phí xóa một hộp 0,3. Vì vậy dự đoán chỉ đúng nếu mức giảm hộp thừa đủ bù số vật thật bị bỏ sót. Cần kiểm cả tổng chi phí và leave-one-out trước khi chọn cấu hình.

## 2. Tập A: sửa tay và tune

Nhãn A được công cụ tự động ngoài pre-label của lab hỗ trợ sửa và lưu trên CVAT, chưa được học viên tự kiểm. Sweep thử 15 cấu hình trên đúng 3 frame A, với `score_thr=0.1,0.2,0.3,0.4,0.5` và `min_points=0,5,10`.

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 59 | 2 | 1 | 20,2 |
| `best_config.json` | 16 | 4 | 1 | 9,3 |

- Tham số đã đổi trong `best_config.json`: chỉ `score_thr` từ 0,1 lên 0,5. `min_points` giữ 0. Ở ngưỡng 0,5, cả ba giá trị `min_points` cùng đạt 9,3, nên chọn 0 để giữ cấu hình đơn giản. Không tune trên tập B và không thay cấu hình sau khi xem nhãn B.
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra):

```text
s02f30: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 1.6 (tốt nhất có thể 1.2)
s03f49: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 3.3 (tốt nhất có thể 3.3)
s05f14: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 4.4 (tốt nhất có thể 4.3)
```

- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: cả ba lượt đều chọn 0,5/0 trên hai frame còn lại. Cấu hình này ổn định trong phạm vi A, dù không đạt chi phí tốt nhất riêng cho s02f30 (1,6 so với 1,2) và s05f14 (4,4 so với 4,3). Tổng chi phí trên frame giữ lại là 9,3, cao hơn tổng tối ưu riêng từng frame là 8,8. Ba frame vẫn quá ít để bảo đảm khả năng tổng quát, nhưng chênh lệch với mức tốt nhất từng frame là nhỏ nên vẫn chọn cấu hình này. Log đầy đủ ở `d14_2A202603275/sweep.log`, các hàng cấu hình ở `sweep.csv`.

## 3. Trước/sau (bước 8)

![So sánh cấu hình gốc bên trái và cấu hình chọn bên phải trên s03f49](../../d14_2A202603275/compare/s03f49.jpg)

Ảnh so sánh dùng cùng nhãn tham chiếu. Đỏ là hộp thừa cần xóa, xanh dương là vật bị sót cần thêm, vàng là hộp cần sửa và xanh lá là hộp đạt tiêu chí ghép của script.

| Frame | Chi phí gốc | Chi phí cấu hình chọn |
|---|---:|---:|
| s02f30 | 2,4 | 1,6 |
| s03f49 | 12,9 | 3,3 |
| s05f14 | 4,9 | 4,4 |
| Tổng | 20,2 | 9,3 |

- `scripts/pp_compare.py` báo giảm 54% công sửa trên tập A, làm tròn từ `(20.2 - 9.3) / 20.2 × 100 = 53.96%`. Đây là mức giảm chi phí công thức trên A. Số đo không xác định thời gian lao động tiết kiệm được.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: giả thuyết tăng `score_thr` để giảm hộp thừa đúng về hướng. Số hộp cần xóa giảm 43, từ 59 còn 16. Số hộp cần thêm tăng từ 2 lên 4. Số hộp cần sửa vẫn là 1. Chi phí giảm từ 20,2 còn 9,3. Ngưỡng tốt nhất trong lưới là 0,5, lệch so với khoảng 0,4 đã đoán. Dự đoán `min_points=10` có lợi không được kết quả xác nhận tại ngưỡng chọn, vì ba giá trị đều bằng nhau. Ở ngưỡng gốc, `min_points=10` còn tăng chi phí từ 20,2 lên 20,3. Không chỉnh lại mục 1 sau sweep.

Phần đối chiếu này được sắp lại theo mẫu báo cáo từ số đo đã có. Commit bằng chứng thời điểm dự đoán là `df2532de446c6db6389f25b34420f7d82da4dbcf`, đã có trên origin trước khi chạy sweep. Mục 1 vẫn là bản đã push ở commit đó.

## 4. Tập B

Giữ nguyên `best_config.json` đã chọn trên A. Số đo từ `scripts/pp_prelabel.py --frames d14_2A202603275/frames_B.txt --config d14_2A202603275/best_config.json --gt d14_2A202603275/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 65 | 28 | 1 | 48,0 |

Có 159 pre-label, 122 cuboid tham chiếu và 94 cặp khớp. Công thức `65 × 0.3 + 28 × 1.0 + 1 × 0.5 = 48.0`, trung bình 4,0 đơn vị/frame. Log đo nằm ở `d14_2A202603275/metrics_B.log`.

| Frame | Pre-label | Nhãn đã lưu | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|---:|---:|
| s01f10 | 14 | 7 | 10 | 3 | 0 | 6.0 |
| s01f25 | 20 | 17 | 6 | 3 | 0 | 4.8 |
| s01f45 | 20 | 11 | 12 | 3 | 0 | 6.6 |
| s02f00 | 7 | 6 | 3 | 2 | 0 | 2.9 |
| s02f22 | 20 | 12 | 10 | 2 | 0 | 5.0 |
| s02f41 | 11 | 7 | 6 | 2 | 1 | 4.3 |
| s03f24 | 8 | 6 | 5 | 3 | 0 | 4.5 |
| s03f43 | 9 | 6 | 4 | 1 | 0 | 2.2 |
| s03f59 | 9 | 6 | 4 | 1 | 0 | 2.2 |
| s04f01 | 19 | 21 | 3 | 5 | 0 | 5.9 |
| s04f28 | 14 | 14 | 2 | 2 | 0 | 2.6 |
| s04f49 | 8 | 9 | 0 | 1 | 0 | 1.0 |

- Loại box tốn công sửa nhất ở tập B: hộp bị sót phải thêm, 28,0/48,0. Xóa hộp thừa chiếm 19,5 và sửa hộp ghép được chiếm 0,5. Các trường hợp khó gồm Bus bị bỏ sót, người đi bộ ở vạch qua đường, người đi xe bị nhầm lớp hoặc bị đặt tâm vào nền. Số ghép của script có thể tính một thay đổi lớn về lớp hoặc vị trí thành một lần xóa và một lần thêm.

Đã bổ sung 5 Bus ở s01f10, s01f25, s02f00, s03f59 và s04f28; thêm các Pedestrian bị sót ở s04f01; căn lại tâm người đi bộ s02f41 và người đi xe s02f22/s03f43 theo cụm điểm LiDAR có ảnh camera đối chiếu. Các Shape nhận nhầm cây, biển quảng cáo hoặc nền được loại bỏ. Nhãn được Codex hỗ trợ rà và cập nhật theo từng frame, có ghi chú AI trong CVAT. Học viên chưa tự kiểm toàn bộ.

Bản `ref_B.json` lấy từ tệp Datumaro 3D xuất sau khi lưu task 30, job 29. Đã đối chiếu 122 Shape, 0 Track với dữ liệu lưu trên CVAT, gồm lớp, tâm, kích thước, yaw và occluded. Fingerprint hình học `fa08f25d`. CVAT làm tròn tọa độ xuống độ chính xác 0,01 khi nhập/xuất. 12 ảnh chiếu nhãn cuối nằm ở `d14_2A202603275/review_B/`.

## 5. Giới hạn

- Chỉ có 3 frame A để tune. Leave-one-out nhất quán trên A vẫn chưa chứng minh hiệu quả trên cảnh khác. Không suy ra mức giảm 54% cho B vì chưa đo cấu hình gốc trên cùng nhãn B.
- Model được huấn luyện trên KITTI với lớp Car, Cyclist và Pedestrian. Truck/Bus được suy ra bằng kích thước nên vẫn dễ bị sót hoặc nhầm thành Car.
- Công thức 0,3/1,0/0,5 và ngưỡng BEV IoU 0,3 là quy ước của lab. Script không đo thời gian thao tác và không đánh giá đầy đủ sai lệch theo chiều cao.
- LiDAR thưa, vật ở xa, phần đuôi hoặc thân dưới bị che làm tâm, kích thước và yaw có bất định. Một số Bus, Truck và người đi xe dùng kích thước ước lượng. Nhãn có AI hỗ trợ có thể còn hộp thừa, sót hoặc sai kích thước.
- Các tệp kỹ thuật bắt buộc đã có. Phần dự đoán, đối chiếu và rà nhãn có AI thực hiện theo yêu cầu học viên. RULES.md yêu cầu học viên tự viết dự đoán/kết luận và người kiểm từng box, vì vậy chưa thể xác nhận bài đáp ứng các điều kiện này. Không ghi nhận phần việc AI là phần học viên tự làm.
- Không thực hiện điểm cộng telemetry hoặc Nuclio, không tạo số liệu thao tác giả.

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
