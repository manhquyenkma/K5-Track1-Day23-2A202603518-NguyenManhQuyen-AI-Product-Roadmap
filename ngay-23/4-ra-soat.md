# 4 · Lịch rà soát và khám nghiệm trước

> Điền theo [Nhiệm vụ 4](../docs/07-nhiem-vu-4-lo-trinh.md#lịch-rà-soat). Mỗi lần rà soát ghi rõ: **nhìn chỉ số nào, ra quyết định gì, ai quyết**.

## A · Lịch rà soát

Trên lớp điền 3 dòng Ngày 30, 60, 90. Bốn dòng theo sự kiện và mục B hoàn thiện ở nhà, trước hạn nộp.

| Khi nào | Nhìn chỉ số nào, ngưỡng bao nhiêu | Quyết định có thể | Ai quyết |
|---|---|---|---|
| Ngày 30 | Tiến độ bộ đề chuẩn (≥ 250 hồ sơ, đồng thuận ≥ 92%); độ chính xác OCR trường số tiền và ngày khám (≥ 98%); tỷ lệ hồ sơ AI gợi ý đúng trên 100 ca đầu tiên (sửa < 25%) | Đi tiếp chạy thử Mức 0 sang giai đoạn gom 300 hồ sơ; hoặc đổi nhà cung cấp API OCR nếu độ chính xác < 98%; hoặc tạm dừng chỉnh lại bộ đề nếu đồng thuận < 92% | Quản lý sản phẩm và Kỹ sư AI trưởng |
| Ngày 60 | Kết quả bộ bằng chứng chạy thử trên ≥ 300 hồ sơ (100% có nhật ký truy vết); kiểm tra che ẩn định danh (0 ca lọt trên 500 trang); văn bản phân loại rủi ro đã duyệt; tỷ lệ sửa hiện tại (< 18%) và lỗi chi trả vượt quyền lợi (= 0) | Cho phép chạy đánh giá chính thức cổng Mức 1 đủ 500 hồ sơ; hoặc báo sớm cho lãnh đạo về nguy cơ không qua cổng ở ngày 90 và khóa mở rộng để sửa lỗi đối chiếu điều khoản | Quản lý sản phẩm và Trưởng bộ phận thẩm định TPA |
| Ngày 90 | Toàn bộ cổng Mức 1 trên ≥ 500 hồ sơ (sửa < 15%, thời gian duyệt ≤ 6 phút/hồ sơ, 0 lỗi chi trả vượt quyền lợi, khiếu nại nội bộ < 1%) và đối chiếu chi phí thực tế với mức ước lượng 5.000 đ/hồ sơ | Đi tiếp lên Mức 1 và khởi động tầng Tiếp theo (nhánh Mức 2); hoặc sửa luật đối chiếu kéo dài thử nghiệm thêm 30 ngày nếu sửa 15–24% và 0 lỗi nghiêm trọng; hoặc dừng mở rộng, lùi Mức 0 và dừng dự án nếu chạm điều kiện dừng (sửa ≥ 25%, duyệt > 9 phút hoặc ≥ 1 lỗi chi trả vượt quyền lợi) | Giám đốc vận hành TPA, Quản lý sản phẩm và Trưởng pháp chế |
| Có mô hình mới, hoặc mô hình đang dùng bị báo ngừng | Chạy lại bộ đề chuẩn 250–500 hồ sơ và tập giữ kín (độ chính xác phải ≥ ngưỡng hiện tại, không suy giảm > 1%); tính lại chi phí mỗi hồ sơ và biên ở bảng C (biên Mức 2 phải ≥ 60%); đánh giá lại rủi ro bị nuốt của danh sách việc | Chuyển sang mô hình mới nếu chất lượng đạt ngưỡng và biên tăng; cập nhật lại bảng ưu tiên nếu mô hình mới làm sẵn việc đang dự kiến tự xây; thông báo thẩm định viên và theo dõi khiếu nại sát trong 2 tuần đầu sau chuyển đổi | Kỹ sư AI trưởng và Quản lý sản phẩm |
| Giá mô hình thay đổi | Biến động chi phí mô hình mỗi hồ sơ (ngưỡng cảnh báo: tăng ≥ 20% lên > 1.440 đ/hồ sơ làm biên Mức 2 giảm dưới 60%, hoặc giảm ≥ 30% xuống < 840 đ/hồ sơ) | Nếu giá tăng làm biên < 60%: tối ưu rút gọn prompt, chuyển sang mô hình nhẹ hơn cho bước phân loại hoặc đàm phán lại giá gói B2B; nếu giá giảm ≥ 30%: cân nhắc hạ giá gói hoặc mở rộng phạm vi hồ sơ giá trị nhỏ sớm hơn | Quản lý sản phẩm và Giám đốc tài chính / vận hành |
| Đối thủ hoặc nền tảng lớn ra tính năng tương tự | Phần mềm lõi bảo hiểm hoặc nhà cung cấp OCR tung tính năng đối chiếu quyền lợi ngoại trú sẵn có với độ chính xác ≥ 95% trên bộ đề chuẩn và chi phí thấp hơn ≥ 30% so với chi phí tự vận hành | Chuyển hạng mục trùng lặp từ Tự làm sang Mua/tích hợp, bỏ các việc ở tầng Sau này bị nuốt (như cảnh báo trục lợi chuẩn hóa), tập trung nguồn lực vào bảng quy tắc loại trừ riêng và tích hợp sâu quy trình nội bộ TPA | Quản lý sản phẩm và Giám đốc sản phẩm / Ban lãnh đạo |
| Quy định mới hoặc hạn tuân thủ | Văn bản hướng dẫn mới của Luật Trí tuệ nhân tạo hoặc sửa đổi Nghị định 13/2023/NĐ-CP về dữ liệu sức khỏe có thời hạn bắt buộc áp dụng trong ≤ 90 ngày hoặc yêu cầu bổ sung kiểm định độc lập | Đẩy việc tuân thủ thành hạn cứng ở tầng Bây giờ bất kể điểm ưu tiên; tạm hoãn nâng lên Mức 2–3 nếu chưa đủ hồ sơ chứng minh tuân thủ; bổ sung lớp kiểm soát dữ liệu và nhật ký theo yêu cầu mới | Trưởng pháp chế và Giám đốc vận hành |

## B · Khám nghiệm trước (ở nhà)

Giả định 12 tháng sau dự án đã thất bại. Mỗi người tự viết lý do, rồi chọn 3 lý do đáng lo nhất. Cột "Xử lý" chọn một: `Điều kiện dừng`, `Việc tầng Bây giờ`, `Rủi ro theo dõi`.

| # | Lý do dự án có thể đã thất bại | Xử lý | Đã đưa vào đâu trong lộ trình |
|---|---|---|---|
| 1 | AI đối chiếu sai điều khoản loại trừ đặc thù gây chi trả vượt quyền lợi hoặc tỷ lệ thẩm định viên phải sửa quá cao khiến thời gian duyệt không giảm, TPA không chịu trả phí mở rộng | Điều kiện dừng | `3-lo-trinh-ba-tang.md`, dòng 8 tầng Bây giờ (nếu ngày 90 tỷ lệ sửa ≥ 25%, thời gian duyệt > 9 phút hoặc ≥ 1 lỗi chi trả vượt quyền lợi trên 500 hồ sơ thì dừng mở rộng và lùi về Mức 0) |
| 2 | Hồ sơ y tế chứa thông tin sức khỏe nhạy cảm bị lọt dữ liệu định danh cá nhân khi gửi qua API mô hình ngoài, dẫn đến vi phạm Nghị định 13/2023/NĐ-CP và bị pháp chế đình chỉ | Việc tầng Bây giờ | `3-lo-trinh-ba-tang.md`, dòng 1 và dòng 6 tầng Bây giờ (Việc 3: lớp che ẩn định danh đạt 0 ca lọt trên 500 trang và hoàn tất phân loại rủi ro AI trước ngày 45) |
| 3 | Nhà cung cấp API tăng giá mạnh hoặc phần mềm lõi bảo hiểm tích hợp sẵn tính năng đối chiếu quyền lợi miễn phí làm biên lợi nhuận tụt dưới 60% và mất lợi thế cạnh tranh | Rủi ro theo dõi | `4-ra-soat.md`, mục A dòng 5 và dòng 6 (rà soát ngay khi giá mô hình tăng ≥ 20% làm biên < 60% hoặc đối thủ/nền tảng ra tính năng độ chính xác ≥ 95% và rẻ hơn ≥ 30%) |
