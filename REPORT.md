# Báo cáo Day 18

Giữ đúng bốn mục dưới đây. Mỗi mục cần ít nhất 80 ký tự văn xuôi. Bảng, tiêu đề và dòng gợi ý không được tính. Thay các dấu `…` ở chỗ cần điền.

Mã số: tự điền trước khi nộp
Link fork GitHub: tự dán link fork trước khi nộp
Nơi train và thiết bị (CPU/GPU): Colab, GPU device 0 (kết quả không lưu tên model GPU)

## 1. Dữ liệu và rà nhãn

Đối chiếu nhãn đã rà với nhãn gán sẵn, tập test giữ 124 box, chỉnh 2, thêm 0 và xóa 17; tập train giữ 150, chỉnh 0, thêm 1 và xóa 27. Ở r014.jpg ảnh đường trống nhưng nhãn gán sẵn có một box car sát mép trái nên đã bỏ. Ở r054.jpg có box car sát mép dưới không khớp vật thể đường nhìn thấy và cũng bị bỏ. Trường hợp khó là r024.jpg: hai người đi bộ sát nhau, cần tách box theo phần nhìn thấy của từng người.

## 2. Baseline và domain gap

Domain gap (điểm AP50): 59.3

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 54.8 | 67.3 | 42.4 | 81.8 |
| synth_only | 36.2 | 42.0 | 30.5 | 95.5 |

Domain gap được tính từ synth_only: 95.5 − 36.2 = 59.3 điểm AP50. Ở r028.jpg, synth_only bỏ sót nhiều mục tiêu nhỏ và xe/người ở xa; đây là ảnh có nhiều box bị bỏ sót nhất trong ảnh bỏ sót được tạo. Ảnh thật có cảnh đường và ánh sáng tự nhiên, còn các ảnh mô phỏng trong batch có ánh sáng, sương/mưa và bề mặt dựng từ CARLA; mô hình chỉ train synthetic đạt AP50 cao trên synth nhưng thấp hơn rõ rệt trên ảnh thật.

## 3. Quá trình thử nghiệm

Các lượt dùng chung 30 ảnh thật, seed 0 và 400 iterations; synthetic được lấy theo số lượng cấu hình, không đặt bộ lọc map/thời tiết/vật thể. thu1 trộn 200 ảnh synthetic, không augmentation, giả thuyết trộn dữ liệu giúp chuyển miền; AP50 thật 66.8, cao nhất. thu2 giảm còn 100 ảnh để kiểm tra lượng trộn; AP50 thật 60.2, thấp hơn thu1 6.6 điểm. thu3 chỉ bật lật ngang fliplr=0.5; AP50 thật 57.0, tăng 2.2 điểm so với real_only. thu4 chỉ bật mosaic=0.5; AP50 thật 61.2, tăng 6.4 điểm. Các ảnh thu1_batch.jpg đến thu4_batch.jpg cho thấy xe và người vẫn nhận ra, box còn bám mục tiêu trong các ví dụ; vật ở xa vẫn rất nhỏ. Không dùng offline.copies nên không có ảnh *_augmented.jpg. Kết quả gợi ý giữ hướng trộn 200 ảnh ở lượt kế tiếp, nhưng cần thận trọng vì chỉ đánh giá trên 24 ảnh thật.

## 4. Kết quả và kết luận

| Thử nghiệm | Thật+Synth+Aug | Bước | imgsz | freeze | AP50 thật | car | person | Recall | Precision | AP50 synth |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| real_only | 30+0+0 | 400 | 480 | 10 | 54.8 | 67.3 | 42.4 | 56.3 | 76.3 | 81.8 |
| synth_only | 0+448+0 | 400 | 480 | 10 | 36.2 | 42.0 | 30.5 | 27.8 | 83.3 | 95.5 |
| thu1 | 30+200+0 | 400 | 480 | 10 | 66.8 | 71.3 | 62.4 | 57.1 | 80.0 | 99.8 |
| thu4 | 30+0+0 | 400 | 480 | 10 | 61.2 | 69.2 | 53.3 | 61.9 | 72.9 | 80.5 |
| thu2 | 30+100+0 | 400 | 480 | 10 | 60.2 | 69.0 | 51.5 | 57.9 | 82.0 | 100.0 |
| thu3 | 30+0+0 | 400 | 480 | 10 | 57.0 | 67.0 | 46.9 | 57.1 | 76.6 | 83.0 |

Chọn thu1 làm cấu hình tốt nhất trong các lượt đã chạy: trộn 30 ảnh thật và 200 ảnh synthetic, không augmentation; AP50 trên ảnh thật là 66.8, tăng 12.0 điểm so với real_only. Mosaic ở thu4 đạt 61.2, còn lật ngang ở thu3 đạt 57.0; cả hai thấp hơn thu1. Kết luận còn giới hạn vì chỉ dùng 24 ảnh thật để so nhiều cấu hình, nên kết quả có thể phụ thuộc tập kiểm tra và chưa chứng minh mức tăng sẽ giữ nguyên trên dữ liệu mới.
