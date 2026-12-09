# 3 · Các mức tự động và cổng đánh giá

> Điền theo [Nhiệm vụ 3](../docs/06-nhiem-vu-3-muc-tu-dong.md). Mức được định nghĩa theo **người làm gì**, không theo độ "thông minh" của AI. Cổng đánh giá đủ 4 phần: **chỉ số, ngưỡng, cỡ mẫu, người xác nhận**.
>
> *Việc chính áp dụng 4 mức tự động:* **Việc 1 · Gợi ý đối chiếu chứng từ và tính mức chi trả theo bảng quyền lợi ngoại trú** (việc AI trực tiếp làm có hạng cao nhất chọn `Tự làm`, vì hạng 1 là việc chìm xây bộ đề và hạng 2 OCR chọn `Mua`).

## A · Bốn mức tự động của sản phẩm

Cột "% việc có người duyệt" ghi số phần trăm, ví dụ `25%`. Mức 0 là điểm xuất phát nên không cần cổng.

| Mức | AI làm gì | Người làm gì | Cổng để lên mức này | Điều kiện cần: dữ liệu, hạ tầng, tuân thủ, con người | % việc có người duyệt | Ai duyệt |
|---|---|---|---|---|---|---|
| Mức 0 · Gợi ý | Trích xuất chứng từ qua API OCR, gợi ý bảng đối chiếu điều khoản loại trừ và mức chi trả dự kiến cho mọi hồ sơ ngoại trú | Đọc toàn bộ chứng từ, đối chiếu lại điều khoản, tự sửa và ra quyết định sơ thẩm cho 100% hồ sơ | Không cần: điểm xuất phát | Dữ liệu: bảng quyền lợi số hóa và bộ đề chuẩn 250 hồ sơ đã ẩn danh; Hạ tầng: API OCR, nhật ký truy vết điều khoản và giao diện hàng chờ duyệt; Tuân thủ: hiển thị thông báo đang dùng AI ngay từ Mức 0 (Luật Trí tuệ nhân tạo, Điều 11) và thỏa thuận xử lý dữ liệu y tế (Nghị định 13/2023/NĐ-CP); Con người: đào tạo 3 thẩm định viên thử nghiệm và quy định người có quyền dừng hệ thống | 100% | Thẩm định viên ngoại trú |
| Mức 1 · Hỗ trợ có duyệt | Tự lập phiếu sơ thẩm cho hồ sơ ngoại trú tiêu chuẩn giá trị dưới 2 triệu đồng; gắn cờ chuyển người mọi ca AI không chắc hoặc có điều khoản loại trừ | Duyệt mẫu ngẫu nhiên 20% hồ sơ tiêu chuẩn và duyệt toàn bộ ~10% ca AI gắn cờ không chắc; phản hồi lỗi để cập nhật bộ đề | Tỷ lệ thẩm định viên phải sửa < 15% trên ≥ 500 hồ sơ chạy thử, 0 lỗi chi trả vượt quyền lợi trên ≥ 500 hồ sơ (chứng minh lỗi thật < 0,6%), tỷ lệ khiếu nại nội bộ < 1%; Trưởng bộ phận thẩm định TPA xác nhận (đường lùi: về Mức 0 nếu có ≥ 1 lỗi chi trả vượt quyền lợi) | Dữ liệu: bộ đề 250 hồ sơ đạt đồng thuận ≥ 92% và hoàn tất che ẩn định danh (0 ca lọt trên 500 trang); Hạ tầng: hệ thống tự động định tuyến ca không chắc vào hàng chờ ưu tiên và lưu vết 100% lượt xử lý; Tuân thủ: hoàn thành văn bản phân loại rủi ro AI trước ngày 45; Con người: cài sẵn 5% ca bẫy đã biết sai vào hàng chờ duyệt để kiểm tra thiên lệch tự động | 30% | Thẩm định viên ngoại trú và thẩm định viên kiểm soát chất lượng |
| Mức 2 · Tự động một phần | Tự động hoàn tất sơ thẩm cho 3 nhóm quyền lợi ngoại trú phổ biến (khám bệnh, xét nghiệm cơ bản, thuốc kê đơn dưới 3 triệu đồng); tự chuyển người khi phát hiện bất thường hoặc chẩn đoán ngoài danh mục | Chỉ xử lý ~7% ca hệ thống chuyển lên và kiểm tra ngẫu nhiên 5% hồ sơ đã sơ thẩm tự động để giữ chuẩn kiểm toán | Độ chính xác đối chiếu điều khoản ≥ 97% trên ≥ 500 hồ sơ bộ đề chuẩn, 0 lỗi chi trả vượt quyền lợi trên ≥ 1.000 hồ sơ thực tế (chứng minh lỗi thật < 0,3%), tỷ lệ khiếu nại khách hàng < 1%; Trưởng bộ phận thẩm định và Trưởng pháp chế cùng xác nhận (đường lùi: về Mức 1 ngay khi khiếu nại > 1,5%) | Dữ liệu: mở rộng bộ đề lên ≥ 500 hồ sơ kèm tập kiểm tra giữ kín theo từng loại hợp đồng; Hạ tầng: bảng giám sát sai lệch và thời gian thực, cảnh báo tự động khi tỷ lệ chuyển lên vượt ngưỡng; Tuân thủ: hoàn tất hồ sơ phân loại rủi ro (Luật Trí tuệ nhân tạo, Điều 9) và kiểm toán nhật ký dữ liệu y tế; Con người: lịch trực ca chuyển lên cam kết xử lý trong ≤ 2 giờ và luân phiên thẩm định thủ công để giữ kỹ năng | 12% | Thẩm định viên cao cấp (xử lý ca chuyển lên và kiểm mẫu) |
| Mức 3 · Tự động có giám sát | Sơ thẩm trọn quy trình và chuyển lệnh duyệt chi cho hồ sơ ngoại trú giá trị nhỏ dưới 1 triệu đồng nằm trong danh mục chuẩn | Theo dõi bảng chỉ số vận hành theo ngày, xử lý các ca ngoại lệ (~2%) và kiểm toán mẫu ngẫu nhiên (~3%) hàng tuần | Độ chính xác đối chiếu ≥ 98% và tỷ lệ khiếu nại khách hàng < 0,5% trên ≥ 1.000 hồ sơ đối chứng A/B không kém hơn nhóm thủ công, 0 lỗi chi trả sai hợp đồng trên ≥ 3.000 hồ sơ (chứng minh lỗi thật < 0,1%); Giám đốc vận hành và Trưởng pháp chế cùng xác nhận (đường lùi: về Mức 2 ngay khi phát hiện lỗi nghiêm trọng) | Dữ liệu: ≥ 10.000 hồ sơ vận hành sạch đã chuẩn hóa và cập nhật tự động bảng danh mục thuốc mới; Hạ tầng: cơ chế ngắt khẩn cấp (kill-switch) theo từng hợp đồng và đối chiếu tài chính tự động cuối ngày; Tuân thủ: báo cáo đánh giá tác động rủi ro định kỳ hàng quý và lưu hồ sơ kiểm toán đủ 5 năm; Con người: tổ giám sát rủi ro độc lập kiểm tra mẫu 3% và duy trì diễn tập xử lý sự cố hàng quý | 5% | Tổ kiểm soát chất lượng và giám sát rủi ro |

## B · Số đầu vào để tính chi phí mỗi việc

Ghi số, đơn vị đồng (hoặc đổi tất cả sang cùng một đơn vị). Viết `80.000`, `80k` hoặc `80 nghìn`; đừng viết `80` khi ý là 80 nghìn. "Việc" là một đơn vị công việc AI xử lý, ví dụ một hội thoại, một hồ sơ.

- Chi phí mô hình mỗi việc: 1.200 đ
- Chi phí hạ tầng, công cụ khác mỗi việc: 800 đ
- Số phút mỗi lần duyệt: 5
- Chi phí một giờ của người duyệt: 120.000 đ
- Doanh thu hoặc giá trị mỗi việc: 11.000 đ
- Nguồn các số trên: ước lượng có lập luận (chưa có CS9): 1 việc = 1 hồ sơ ngoại trú (3–4 trang chứng từ); chi phí mô hình 1.200 đ cho ~4.000 token đầu vào và 800 token đầu ra; hạ tầng 800 đ gồm API OCR mua ngoài, lưu trữ mã hóa và nhật ký truy vết; người duyệt tốn 5 phút/lần với đơn giá 120.000 đ/giờ (lương + phúc lợi thẩm định viên ~20 triệu/tháng ÷ 168 giờ); giá trị mỗi hồ sơ 11.000 đ tương đương tiết kiệm 5,5 phút so với quy trình thủ công 10,5–12 phút × 120.000 đ/giờ (giả định chi phí thời gian duyệt được tính chung trong kinh tế vận hành dự án).

## C · Chi phí mỗi việc và biên lợi nhuận theo mức

Để trống: chạy `python3 scripts/tinh_diem.py --ghi`. Công thức: chi phí = mô hình + hạ tầng + % duyệt × (phút ÷ 60 × chi phí giờ); biên = 1 − chi phí ÷ doanh thu.

| Mức | % duyệt | Chi phí mỗi việc | Biên lợi nhuận |
|---|---|---|---|
| Mức 0 | 100% | 12.000 | -9% |
| Mức 1 | 30% | 5.000 | 55% |
| Mức 2 | 12% | 3.200 | 71% |
| Mức 3 | 5% | 2.500 | 77% |

- Kết luận từ bảng C: Biên lợi nhuận chỉ vượt ngưỡng mục tiêu ≥ 60% kể từ **Mức 2 (biên 71%, chi phí 3.200 đ/hồ sơ)**, trong khi Mức 0 đang lỗ −9% (12.000 đ/hồ sơ) và Mức 1 mới đạt biên 55% (5.000 đ/hồ sơ). Vì vậy, **Mức 0 và Mức 1 phải giữ thật ngắn và chỉ chạy thử ở quy mô nhỏ** (1 TPA, tối đa 1.000 hồ sơ trong 90 ngày) để gom bằng chứng qua cổng, lấy **Mức 2 làm đích mở rộng thương mại**.
