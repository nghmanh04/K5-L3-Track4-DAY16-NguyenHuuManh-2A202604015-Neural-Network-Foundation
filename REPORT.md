# Báo cáo Day 16 · Buổi 1 Track 4

**MSSV** 2A202604015 · **Seed** 1583167550 · **Validation của final** 91,21% · **Số lượt chạy** 5

## Vì sao thí nghiệm A học chậm?

A đạt 52,60% train và 44,55% validation. Cả hai đường loss vẫn giảm ở epoch 10, phù hợp với underfit. Loss khởi tạo là 3,78, gần ln(43) = 3,76, nên phép kiểm chưa cho thấy bất thường lớn ở loss lúc khởi tạo. Trên cùng 16 ảnh train, loss cuối bước 199 là 1,7832 với A và 0,0162 khi bật chuẩn hóa. Mạng học thuộc batch sau khi chuẩn hóa, cho thấy vòng cập nhật có thể học trên mẫu nhỏ. Trung bình các cột HOG là 0,019–0,318 và các cột màu là 0,267–0,390. Độ lệch chuẩn tương ứng là 0,047–0,205 và 0,186–0,275. Chuẩn hóa theo thống kê train giúp validation tăng 44,44 điểm ở B.

## Các thí nghiệm

| Lượt | Tham chiếu | Thay đổi | Dự đoán val | Val thực tế | Quan sát |
|---|---|---|---:|---:|---|
| A | Khởi điểm | Cấu hình mặc định | 92,00% | 44,55% | Underfit. Dự đoán ngẫu nhiên cao hơn kết quả 47,45 điểm. |
| B | A | Bật chuẩn hóa | 44,50% | 88,99% | Validation ngay epoch đầu đạt 51,16%, vượt cuối lượt A. |
| C | B | Momentum 0,9 | 97,00% | 91,21% | Học nhanh hơn trong cùng 10 epoch. Kết quả tăng 2,22 điểm. |
| D | C | Giảm learning rate từ 0,01 xuống 0,001 | 95,00% | 88,79% | Validation ở epoch đầu giảm từ 88,17% xuống 49,69%. |
| final | C | Chạy lại cùng cấu hình và seed | 91,21% | 91,21% | Tái lập accuracy và dấu vân tay khởi tạo của C. |

### Ba hình trong notebook

- **Đường loss của A** cho thấy loss train và validation vẫn giảm ở cuối lượt. B kiểm tra tác động của chuẩn hóa lên tốc độ học.
- **Gradient của A** có tỉ số chuẩn gradient lớp đầu/lớp cuối khoảng 0,84, phù hợp với gradient ổn. Việc chuẩn hóa ở B kiểm tra thang đo đầu vào trong khi giữ kiến trúc.
- **So sánh A, B và C** cho thấy đường validation của B tăng mạnh sau chuẩn hóa. Thêm momentum ở C làm accuracy tăng nhanh hơn trong các epoch đầu.

## Cấu hình cuối và giới hạn

C có validation cao nhất trong các lượt thử. C dùng MLP một lớp ẩn 128 nơ-ron với ReLU, batch size 128 và 10 epoch như A. Chuẩn hóa và momentum 0,9 được giữ theo kết quả B và C. SGD dùng learning rate 0,01 theo so sánh với D. Các tùy chọn còn lại giữ mặc định. Ba lượt cao nhất là C và final (91,21%), rồi B (88,99%). Ba lượt thấp nhất là A (44,55%), D (88,79%) và B (88,99%).

Các so sánh dùng một seed và một tập validation cố định. Macro-F1 của final là 89,07%, với recall lớp 40 và 37 đều khoảng 0,27. Vì vậy, kết quả chung còn che khuất mức chênh lệch giữa các lớp.

## Thử nghiệm tiếp theo

Một giả thuyết để kiểm tra là giữ cấu hình C và chỉ tăng số epoch. Có thể thấy train loss giảm thêm trong khi validation accuracy tăng ít hoặc đi ngang. So sánh đường validation loss theo epoch sẽ giúp kiểm tra dấu hiệu overfit.
