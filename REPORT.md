# Báo cáo Day 18

Giữ đúng bốn mục dưới đây. Mỗi mục cần ít nhất 80 ký tự văn xuôi. Bảng, tiêu đề và dòng gợi ý không được tính. Thay các dấu `…` ở chỗ cần điền.

Mã số: 2A202603166
Link fork GitHub: https://github.com/ThaiCoder2003/K5-L2-Lab-DangQuocThai-2A202603166-Day18-DomainGap-Augmentation
Nơi train và thiết bị (CPU/GPU): GPU, CUDA device 0; log kết quả không lưu tên nền tảng train.

## 1. Dữ liệu và rà nhãn

> Ghi số box giữ, chỉnh, thêm và xóa từ lệnh `labels`. Nêu lỗi gán nhãn và một trường hợp khó quyết định. Dẫn ít nhất hai tên ảnh.

Chạy `python scripts/lab.py labels` và so với prelabel: tập test giữ 140 box, chỉnh 0, thêm 1, xóa 3; tập train giữ 149, chỉnh 0, thêm 3, xóa 28. Lỗi thường gặp là box `car` giả sát mép dưới, bao vùng đường hoặc nắp capo xe ghi hình thay vì xe; đã xóa ở `r019.jpg`, `r030.jpg` (test) và nhiều ảnh train như `r047.jpg`. Trường hợp khó là `r057.jpg`: xe ở xa rất nhỏ (box khoảng 16×9 px), dễ bỏ sót hoặc nhầm nền; đã giữ sau khi kiểm tra ảnh gốc. Tổng số liệu gộp: giữ 289, chỉnh 0, thêm 4, xóa 31.

## 2. Baseline và domain gap

> Lấy số liệu từ hàng `synth_only` trong `compare`. Điền AP50 synth trừ AP50 thật vào dòng dưới, làm tròn đến một chữ số thập phân. Dẫn tên ảnh có vật bị bỏ sót và nêu một khác biệt giữa ảnh thật với ảnh mô phỏng.

Domain gap (điểm AP50): 54.0

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 51.2 | 63.1 | 39.4 | 73.7 |
| synth_only | 46 | 50.7 | 41.4 | 100 |

Ở `r028.jpg`, mô hình `synth_only` bỏ sót nhiều ô tô ở xa (box viền đỏ trong `synth_only_misses.jpg`). Ảnh thật có bóng đổ, che khuất và chi tiết giao thông tự nhiên; ảnh mô phỏng có hình khối, bề mặt và ánh sáng sạch, đồng nhất hơn. AP50 synth là 100, cao hơn AP50 thật 46 đúng 54.0 điểm, cho thấy khả năng trên ảnh mô phỏng không chuyển hoàn toàn sang ảnh đời thực.

## 3. Quá trình thử nghiệm

> Với mỗi lượt, ghi giả thuyết, thay đổi, kết quả và quyết định cho lượt sau. Nêu cách lọc và số ảnh mô phỏng đã dùng. Dẫn ảnh để nhận xét vật thể và box sau biến đổi.

Các lượt dùng seed 0, không bật điều kiện lọc theo thời tiết/số vật thể và không dùng tệp loại ảnh; ảnh mô phỏng được lấy từ pool 448 ảnh. `thu1` thêm 200 ảnh, AP50 thật đạt 59.8 (+8.6 so với `real_only`), nên giảm lượng synthetic để kiểm tra liệu ít ảnh hơn có giữ được cải thiện. `thu2` dùng 100 ảnh, AP50 58.4 (+7.2), nên giữ số lượng này và thử augmentation đơn giản. `thu3` bật lật ngang (`fliplr=1`), AP50 tăng lên 66.6 (+8.2 so với `thu2`); kết quả ủng hộ giữ lật ngang và thử augmentation nâng cao. `thu4` thay lật bằng mosaic (`mosaic=1`), AP50 đạt 67.2 (+0.6 so với `thu3`) và là cấu hình tốt nhất. Mỗi lượt dùng 30 ảnh thật, 400 bước, imgsz 480, freeze 10; `thu1` dùng 200 ảnh mô phỏng, các lượt còn lại mỗi lượt 100 ảnh. Trong [thu3_batch.jpg](results/thu3_batch.jpg), vật thể vẫn có box bám quanh xe/người sau lật; [thu4_batch.jpg](results/thu4_batch.jpg) cho thấy các ô mosaic ghép cảnh, có vật thể sát mép crop và box tương ứng. Ở [thu1_misses.jpg](results/thu1_misses.jpg), `r028` còn nhiều xe xa bị bỏ sót.

## 4. Kết quả và kết luận

> Dán bảng từ `python scripts/lab.py compare`. Ghi cấu hình đã chọn, chênh lệch AP50 so với `real_only` và một giới hạn của việc chọn cấu hình trên cùng 24 ảnh thật.

| Thử nghiệm | Thật+Synth+Aug | Bước | imgsz | freeze | AP50 thật | car | person | Recall | Precision | AP50 synth |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| real_only | 30+0+0 | 400 | 480 | 10 | 51.2 | 63.1 | 39.4 | 49.6 | 75.3 | 73.7 |
| synth_only | 0+448+0 | 400 | 480 | 10 | 46.0 | 50.7 | 41.4 | 36.2 | 92.7 | 100.0 |
| thu4 | 30+100+0 | 400 | 480 | 10 | 67.2 | 68.3 | 66.2 | 58.9 | 84.7 | 100.0 |
| thu3 | 30+100+0 | 400 | 480 | 10 | 66.6 | 66.7 | 66.4 | 58.9 | 76.9 | 100.0 |
| thu1 | 30+200+0 | 400 | 480 | 10 | 59.8 | 66.8 | 52.8 | 56.0 | 78.2 | 97.8 |
| thu2 | 30+100+0 | 400 | 480 | 10 | 58.4 | 67.4 | 49.4 | 54.6 | 80.2 | 99.8 |

Chọn `thu4`: 30 ảnh thật + 100 ảnh mô phỏng, mosaic 1, AP50 thật 67.2, cao hơn `real_only` 16.0 điểm (67.2 − 51.2). Kết quả AP50 synth 100.0 không bảo đảm khái quát hóa ra đường thật. Việc chọn cấu hình chỉ dựa trên cùng 24 ảnh thật khiến kết quả nhạy với mẫu nhỏ và có nguy cơ chọn quá khớp tập đánh giá; cần kiểm chứng thêm trên dữ liệu thật độc lập.
