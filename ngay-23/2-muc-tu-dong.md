# 3 · Các mức tự động và cổng đánh giá

> Điền theo [Nhiệm vụ 3](../docs/06-nhiem-vu-3-muc-tu-dong.md). Mức được định nghĩa theo **người làm gì**, không theo độ "thông minh" của AI. Cổng đánh giá đủ 4 phần: **chỉ số, ngưỡng, cỡ mẫu, người xác nhận**.

Việc chính: **việc 2, AI soạn danh sách đầu việc ai–gì–hạn từ bản chép lời** (việc AI trực tiếp làm có hạng cao nhất; hạng 1–3 là việc chìm và việc giao diện). Bốn mức dưới đây khớp trục tự trị A → B → C của 3 prototype Day19: Mức 0 gần phương án B (AI soạn, leader duyệt), Mức 2–3 gần phương án C (AI giao, thành viên xác nhận).

## A · Bốn mức tự động của sản phẩm

Cột "% việc có người duyệt" ghi số phần trăm, ví dụ `25%`. Mức 0 là điểm xuất phát nên không cần cổng.

| Mức | AI làm gì | Người làm gì | Cổng để lên mức này | Điều kiện cần: dữ liệu, hạ tầng, tuân thủ, con người | % việc có người duyệt | Ai duyệt |
|---|---|---|---|---|---|---|
| Mức 0 · Gợi ý | Sau họp soạn nháp danh sách đầu việc ai–gì–hạn, mỗi dòng kèm câu gốc trong bản chép lời; không gửi gì | Leader đọc từng dòng, đối chiếu câu gốc, sửa người, hạn rồi tự bấm gửi vào nhóm chat | Không cần: điểm xuất phát | Tuân thủ: mọi người dự họp đồng ý ghi âm, màn hình báo đang dùng AI (Điều 11). Dữ liệu: bản chép lời từ nền tảng họp (việc 6). Con người: leader biết màn duyệt (việc 4) | 100% | Team leader của nhóm |
| Mức 1 · Hỗ trợ có duyệt | Tự gửi vào nhóm chat các đầu việc đủ người, hạn và câu gốc rõ, ở trạng thái "chờ người nhận xác nhận"; đánh dấu "không chắc" cho dòng thiếu người, thiếu hạn hoặc nhiều người cùng nói | Leader duyệt trước mọi dòng "không chắc" và một mẫu ngẫu nhiên 20% dòng còn lại; hoàn tác được mọi dòng đã gửi | Leader phải sửa người hoặc hạn < 15% đầu việc, AI bắt được ≥ 90% đầu việc của đáp án (không sót quá 10%, bằng mức biên bản ghi tay của P3 ở Day17), và 0 đầu việc giao nhầm người, đo trên ≥ 300 ca đầu việc (lỗi thật < 1% theo quy tắc ba). Người xác nhận: quản lý sản phẩm, ghi ngày và phiên bản bộ đề | Dữ liệu: bộ đề ≥ 200 đầu việc (việc 1). Hạ tầng: nhật ký từng lượt AI kèm câu gốc, hàng chờ duyệt, nút hoàn tác. Con người: leader nhận hướng dẫn duyệt 15 phút | 35% | Team leader (dòng không chắc và mẫu 20%) |
| Mức 2 · Tự động một phần | Tự gửi mọi đầu việc đủ người, hạn; tự chuyển cho leader dòng thiếu người, thiếu hạn hoặc mâu thuẫn; nhắc người nhận trước hạn 24 giờ | Leader chỉ xử lý dòng được chuyển lên; quản lý sản phẩm kiểm ngẫu nhiên 5% dòng đã gửi; thành viên bấm "không phải việc của tôi" nếu sai | Trích đúng đủ ai–gì–hạn ≥ 95% trên ≥ 500 ca đầu việc của bộ đề mở rộng; 0 giao nhầm người trên ≥ 1.000 ca đầu việc (lỗi thật < 0,3%); người nhận báo sai < 2% trong 4 tuần; leader bắt được ≥ 4 trên 5 ca sai cài sẵn trong hàng chờ. Người xác nhận: quản lý sản phẩm cùng 1 leader đại diện nhóm thử | Dữ liệu: bộ đề ≥ 500 đầu việc, cập nhật mỗi tháng. Tuân thủ: hồ sơ phân loại rủi ro được duyệt (Điều 9, việc 7). Hạ tầng: bảng giám sát tỷ lệ báo sai. Con người: người trực xử lý dòng chuyển lên trong 4 giờ | 15% | Leader (dòng chuyển lên) và quản lý sản phẩm (mẫu 5%) |
| Mức 3 · Tự động có giám sát | Làm trọn vòng việc: gửi, nhắc, cập nhật trạng thái, tự giao lại theo luật nhóm đặt khi người nhận từ chối | Leader xem bảng số liệu tuần và xử lý ngoại lệ; quản lý sản phẩm giữ quyền dừng hệ thống và lùi về Mức 2 | So với ≥ 10 nhóm không dùng trong 8 tuần (≥ 10 nhóm dùng): tỷ lệ đầu việc trễ hạn giảm ≥ 20% và điểm khảo sát leader (thang 5) ≥ 4; 0 giao nhầm người trên ≥ 3.000 ca đầu việc (lỗi thật < 0,1%). Người xác nhận: trưởng sản phẩm | Dữ liệu: nhóm đối chứng không dùng AI. Hạ tầng: cảnh báo tự động khi tỷ lệ báo sai vượt 2%, nút dừng. Con người: kế hoạch giữ kỹ năng chia việc tay cho leader, mỗi tháng 1 cuộc họp tự chia | 5% | Quản lý sản phẩm (ngoại lệ, kiểm mẫu) |

## B · Số đầu vào để tính chi phí mỗi việc

Ghi số, đơn vị đồng (hoặc đổi tất cả sang cùng một đơn vị). Viết `80.000`, `80k` hoặc `80 nghìn`; đừng viết `80` khi ý là 80 nghìn. "Việc" là một đơn vị công việc AI xử lý, ví dụ một hội thoại, một hồ sơ.

- Chi phí mô hình mỗi việc: 2.000
- Chi phí hạ tầng, công cụ khác mỗi việc: 1.000
- Số phút mỗi lần duyệt: 15
- Chi phí một giờ của người duyệt: 50.000
- Doanh thu hoặc giá trị mỗi việc: 25.000
- Nguồn các số trên: ước lượng của nhóm, tự tin 0,5, chưa có CS9. "Việc" ở đây là một cuộc họp chốt khoảng 2 tiếng (P3, notes Day17). Mô hình 2.000 đ: một lượt mô hình ngôn ngữ đọc bản chép lời 2 tiếng và trích đầu việc, chưa đo giá thật. Hạ tầng 1.000 đ: lưu nhật ký, bot nhóm chat; bản chép lời lấy từ nền tảng họp (việc 6, Mua) nên không tính. Duyệt 15 phút: leader đối chiếu khoảng 5 đến 10 đầu việc với câu gốc. Chi phí giờ 50.000 đ: giờ làm của một leader dự án sinh viên hoặc nhân viên mới. Sản phẩm chưa có doanh thu, nên giá trị = 30 phút leader hiện tự tổng hợp, chia việc và nhắc sau mỗi cuộc họp ÷ 60 × 50.000 đ; 30 phút là ước lượng, Day17 chỉ có câu P3 nói việc hỏi lại "tốn rất nhiều thời gian". Thời gian duyệt tính là chi phí vì leader là người dùng: sản phẩm chỉ có giá trị khi tiết kiệm thời gian ròng cho leader

## C · Chi phí mỗi việc và biên lợi nhuận theo mức

Để trống: chạy `python3 scripts/tinh_diem.py --ghi`. Công thức: chi phí = mô hình + hạ tầng + % duyệt × (phút ÷ 60 × chi phí giờ); biên = 1 − chi phí ÷ doanh thu.

| Mức | % duyệt | Chi phí mỗi việc | Biên lợi nhuận |
|---|---|---|---|
| Mức 0 | 100% | 15.500 | 38% |
| Mức 1 | 35% | 7.375 | 71% |
| Mức 2 | 15% | 4.875 | 81% |
| Mức 3 | 5% | 3.625 | 86% |

- Kết luận từ bảng C: Nhóm cần biên ≥ 60%, nghĩa là leader giữ lại ít nhất 60% thời gian đang mất sau họp. Mức 0 chỉ đạt 38% vì leader vẫn duyệt 100% (15 phút trên 30 phút tiết kiệm), nên Mức 0 phải ngắn, chỉ để gom dữ liệu cho bộ đề và qua cổng Mức 1. Từ Mức 1 (71%) biên đã đạt; Mức 2 (81%) là đích của 6 tháng. Mức 3 chỉ thêm 5 điểm phần trăm nên không phải lý do kinh tế để lên, chỉ lên khi cổng chất lượng đạt. Biến nhạy nhất là số phút duyệt: nếu leader duyệt mất trên 26 phút thay vì 15 thì Mức 0 âm (22.000 đ ÷ 50.000 đ × 60 ≈ 26 phút), nên ngày 30 phải đo số phút duyệt thật.
