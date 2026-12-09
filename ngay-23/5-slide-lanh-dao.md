# 5 · Slide lộ trình cho lãnh đạo (ở nhà)

> Điền theo [Nhiệm vụ 5](../docs/08-nhiem-vu-5-va-nop-bai.md). Năm ô theo đúng thứ tự, **mỗi ô tối đa 60 chữ**. Ý trên cùng là tóm tắt của các ý bên dưới: người nghe chỉ kịp nghe câu đầu vẫn biết phải quyết định gì.

## A · Năm ô của slide

| Ô | Nội dung |
|---|---|
| 1. Kết luận | 90 ngày tới, chạy thử ClaimCheck AI sơ thẩm hồ sơ bảo hiểm ngoại trú với 1 TPA (1.000 hồ sơ), mục tiêu duyệt ≤ 6 phút/hồ sơ và tỷ lệ sửa < 15%, để quyết định mở rộng lên Mức 2 (biên 71%) vào ngày 90. |
| 2. Ba việc chính | Bây giờ (0–3 tháng): xây bộ đề 250 hồ sơ, che ẩn dữ liệu y tế, chạy thử đối chiếu (Mức 0→1). Tiếp theo (3–6 tháng): tự nhắc thiếu chứng từ, lên Mức 2 (biên 71%). Sau này: xét Mức 3 và cảnh báo trục lợi khi đủ 10.000 hồ sơ. |
| 3. Cần gì | Ngân sách thử nghiệm tối đa 180 triệu đồng (API OCR, mô hình, hạ tầng mã hóa), 1 kỹ sư AI, 1 quản lý sản phẩm, 3 thẩm định viên TPA duyệt mẫu (10 giờ/tuần), 1 chuyên viên pháp chế và 1.000 hồ sơ ngoại trú đã ẩn danh. |
| 4. Rủi ro lớn nhất | AI đối chiếu sai điều khoản loại trừ gây chi trả vượt quyền lợi hoặc lọt dữ liệu y tế nhạy cảm. Kiểm chứng sớm: đạt 0 ca lọt định danh trên 500 trang trước ngày 45 và 0 lỗi chi trả vượt quyền lợi trên ≥ 500 hồ sơ trước khi lên Mức 1. |
| 5. Khi nào xem lại | Rà soát định kỳ vào ngày 30 (bộ đề, OCR), ngày 60 (bằng chứng 300 hồ sơ và tiến độ qua cổng), ngày 90 (đi tiếp hay dừng); rà soát đột xuất khi có mô hình mới, giá đổi ≥ 20%, đối thủ ra tính năng tương tự hoặc có quy định mới. |

## B · Slide

- Link hoặc file slide: [Slide lộ trình cho lãnh đạo (PDF)](slide-lanh-dao.pdf)

## C · Tập trả lời hai câu hỏi của lãnh đạo

| Câu hỏi | Câu trả lời của tôi |
|---|---|
| Bao giờ xong? | Tầng Bây giờ cam kết bàn giao Mức 1 vào ngày 90 (mốc trung gian: bộ đề 250 hồ sơ ngày 30, che ẩn dữ liệu và phân loại rủi ro ngày 45, báo cáo chạy thử 300 hồ sơ ngày 60). Tầng Tiếp theo (nhánh Mức 2 biên 71% và tự nhắc chứng từ) chưa hứa ngày giao, mà chốt ngày ra quyết định là ngày 90 dựa trên cổng Mức 1 (sửa < 15%, 0 lỗi chi trả vượt quyền lợi trên ≥ 500 hồ sơ). Tầng Sau này (Mức 3 và cảnh báo trục lợi) không hẹn ngày, chỉ kích hoạt khi Mức 2 giữ biên ≥ 60%, đạt 0 lỗi trên ≥ 3.000 hồ sơ và tích lũy đủ ≥ 10.000 hồ sơ sạch. |
| Nếu sai thì sao? | Ta đã khóa điều kiện dừng rõ ràng: nếu đến ngày 90 tỷ lệ sửa ≥ 25%, thời gian duyệt vẫn > 9 phút/hồ sơ hoặc có ≥ 1 lỗi chi trả vượt quyền lợi trên 500 hồ sơ thì dừng mở rộng sang TPA mới và lùi ngay về Mức 0 để sửa luật đối chiếu hoặc dừng dự án. Nếu có dấu hiệu không qua cổng, em sẽ báo sớm tại kỳ rà soát ngày 60 (khi đủ 300 hồ sơ). Mức lỗ vận hành ở Mức 0 được khống chế ≤ 5 triệu đồng và tổng chi phí thử nghiệm tối đa không vượt quá 180 triệu đồng. |
