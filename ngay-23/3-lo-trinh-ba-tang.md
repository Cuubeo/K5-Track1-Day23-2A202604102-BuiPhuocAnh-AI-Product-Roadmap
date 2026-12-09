# 4 · Bảng Bây giờ / Tiếp theo / Sau này

> Điền theo [Nhiệm vụ 4](../docs/07-nhiem-vu-4-lo-trinh.md). Mỗi tầng 1–2 việc lấy từ [danh sách việc](1-danh-sach-viec.md) và [các mức tự động](2-muc-tu-dong.md).
>
> - **Bây giờ (0–3 tháng):** cam kết, có ngày giao. Đủ **8/8 dòng**.
> - **Tiếp theo (3–6 tháng):** định hướng. Có giả thuyết, chỉ số và **ngày ra quyết định**; chưa hứa ngày giao.
> - **Sau này (6–12 tháng):** khám phá. Ít chi tiết, **không ghi ngày**; ghi điều kiện để xem lại hoặc bỏ.

Quy mô thử ở tầng Bây giờ: 5 nhóm dự án (5 leader), khoảng 20 đầu việc mỗi nhóm mỗi tuần. Ngày tính từ ngày 0 là ngày bắt đầu thử.

| Dòng | Bây giờ (0–3 tháng) | Tiếp theo (3–6 tháng) | Sau này (6–12 tháng) |
|---|---|---|---|
| 1. Việc chính | Việc 7 đồng ý ghi âm và phân loại rủi ro; việc 1 bộ đề ≥ 200 đầu việc; việc 4 màn duyệt rõ vai trò; việc 2 AI soạn danh sách đầu việc cho leader duyệt. Chép lời dùng sẵn của nền tảng họp (việc 6, Mua) | Việc 2 lên Mức 2 (AI tự gửi, chỉ chuyển leader dòng không chắc) cùng việc 5 người nhận xác nhận và nhắc trước hạn | Việc 3 nhắc chốt người, hạn ngay trong lúc họp; thử Mức 3 với việc 8 AI tự giao lại khi bị từ chối |
| 2. Giả thuyết | Bản nháp có câu gốc giúp leader gửi việc nhanh hơn mà không tăng giao nhầm, vì nút thắt nằm ở bước leader tổng hợp và chia việc sau họp (P3, P2 ở Day17) | Khi người nhận tự xác nhận và được nhắc tự động, leader không còn phải nhớ để nhắc từng người mà việc vẫn xong đúng hạn | Nếu chốt được người, hạn ngay trong họp thì phần lớn việc chia lại sau họp biến mất (Pain B) |
| 3. Chỉ số và ngưỡng | Trung vị thời gian hết họp đến gửi việc ≤ 15 phút; leader sửa < 15% đầu việc; trên ≥ 300 đầu việc | Trích đúng ≥ 95% trên ≥ 500 đầu việc; ≥ 70% đầu việc được xác nhận trong 24 giờ; leader nhắc tay giảm ≥ 50% | ≥ 80% đầu việc thiếu người hoặc hạn được chốt trước khi họp kết thúc, trên ≥ 30 cuộc họp (việc 3); việc bị từ chối được giao lại trong ≤ 2 giờ, bị phản đối < 5% (việc 8) |
| 4. Mức tự động | Mức 0 → Mức 1 | Mức 1 → Mức 2 | Mức 2, thử Mức 3 cho một số nhóm |
| 5. Cổng đánh giá | Lên Mức 1: leader sửa < 15%, AI bắt ≥ 90% đầu việc của đáp án, 0 giao nhầm người trên ≥ 300 đầu việc; quản lý sản phẩm ký | Lên Mức 2: đúng ≥ 95% trên ≥ 500 đầu việc, 0 giao nhầm trên ≥ 1.000, báo sai < 2% trong 4 tuần, leader bắt ≥ 4 trên 5 ca sai cài sẵn | Lên Mức 3: so với ≥ 10 nhóm không dùng trong 8 tuần, trễ hạn giảm ≥ 20%, 0 giao nhầm trên ≥ 3.000 đầu việc |
| 6. Điều kiện cần | Tuân thủ: đồng ý ghi âm của mọi người dự họp, báo đang dùng AI. Dữ liệu: ≥ 30 cuộc họp thật cho bộ đề. Hạ tầng: nhật ký lượt AI kèm câu gốc, hàng chờ duyệt, nút hoàn tác. Con người: 5 leader đồng ý thử, 2 người gán nhãn | Hồ sơ phân loại rủi ro được duyệt trước khi lên Mức 2; bộ đề ≥ 500 đầu việc; bot nhóm chat có nút xác nhận; người trực xử lý dòng chuyển lên | Chỉ xem lại khi Mức 2 chạy ổn định ≥ 2 tháng (báo sai < 2%); mô hình chạy được trong lúc họp; luật giao lại do từng nhóm đặt; nhóm đối chứng không dùng AI |
| 7. Căn cứ kinh tế | P3 họp 5–7 buổi tối mỗi tuần, họp chốt khoảng 2 tiếng (Day17), nên mỗi tuần leader có 5–7 lần tổng hợp, chia việc. Ước lượng giá trị 25.000 đ mỗi cuộc họp: Mức 0 biên 38%, Mức 1 biên 71%, nên Mức 0 chỉ giữ đến khi qua cổng | Mức 2 biên 81% (ước lượng): đây là mức đích; chi phí còn lại chủ yếu là 15% duyệt | Mức 3 biên 86%, chỉ hơn Mức 2 5 điểm phần trăm: chỉ làm nếu cổng chất lượng đạt, không làm vì tiền |
| 8. Điều kiện dừng | NẾU vào ngày 60 leader vẫn phải sửa ≥ 30% đầu việc AI soạn, hoặc trung vị thời gian từ hết họp đến gửi việc còn > 20 phút trên ≥ 20 cuộc họp, THÌ dừng mở rộng, giữ Mức 0 cho 5 nhóm hiện có và đổi hướng sang phương án A ở Day19 (chốt việc ngay trong họp theo mẫu, AI chỉ ghi lại) | NẾU người nhận báo "không phải việc của tôi" > 2% trong 2 tuần liên tiếp, THÌ lùi về Mức 1 | NẾU nền tảng họp đang dùng ra tính năng giao việc có xác nhận miễn phí, THÌ bỏ việc 3 và việc 8, chuyển sang Mua |

- Ngày giao của tầng Bây giờ: ngày 60 (5 nhóm thử chạy Mức 0 với màn duyệt mới, bộ đề 200 đầu việc xong từ ngày 30); quyết định lên Mức 1 tại rà soát ngày 90
- Ngày ra quyết định của tầng Tiếp theo: ngày 150 (lên Mức 2 hay giữ Mức 1, và có làm tiếp việc 5 không)
