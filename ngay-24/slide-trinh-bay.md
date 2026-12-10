# Ba slide trình bày · Nhiệm vụ 5

Tự viết bằng lời của bạn, kể cả khi nhóm chiếu chung một bộ slide: trên lớp ai cũng có thể bị bốc thăm trình bày. Mọi số lấy từ file Excel của bạn; chạy `python3 scripts/tom_tat.py` (Windows: `py scripts/tom_tat.py`) để xem số. Cách viết: [docs/08](../docs/08-nhiem-vu-5-trinh-bay-va-nop.md).

## Slide 1 · Kết luận

Đề xuất Thử nghiệm nhỏ SổSạch 3 tháng với 12 văn phòng kế toán, giá 1.990.000 đồng/tháng gồm 1.000 hoá đơn (vượt thì 2.200 đồng/hoá đơn), vì kịch bản cơ sở có NPV 24 tháng +935,5 triệu nhưng kịch bản xấu hết tiền ngay tháng 7.

- Mở rộng khi sau 3 tháng: doanh thu bình quân ≥ 3.970.000 đồng/văn phòng và rời bỏ ≤ 3%/tháng.
- Nếu số đi theo kịch bản xấu: từ tháng 4 cắt chi phí cố định từ 200 xuống dưới 150 triệu/tháng (hoãn tuyển, dừng quảng cáo).
- Trả lời 3 câu của đề: (1) tiền gọi AI 254 đồng/hoá đơn, nhỉnh hơn người kiểm tra 250 đồng, nhưng phần ngoài token vẫn gấp 1,77 lần tiền AI; (2) văn phòng lớn trả 107,4% lương một nhân viên nhập liệu, có lý do bỏ đi nếu một người gõ kịp 4.000 hoá đơn; (3) kịch bản xấu hết tiền tháng 7, nên chỉ thử nghiệm nhỏ.

## Slide 2 · Bằng chứng

Số của kịch bản cơ sở, trừ dòng ghi "xấu". Giữ nguyên chữ ở cột "Con số" để script đối chiếu được.

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí mỗi việc | 704 đồng / hoá đơn | Sheet 1, B24 |
| Biên lợi nhuận gộp | 68,8% | Sheet 4, C7 |
| LTV ÷ CAC | 10,1 lần | Sheet 4, C11 |
| LTV ÷ CAC, kịch bản xấu | 2,6 lần | Sheet 4, D11 |
| Hoàn vốn CAC (tháng) | 3,3 | Sheet 4, C12 |
| Hoàn vốn CAC (tháng), kịch bản xấu | 8,0 | Sheet 4, D12 |
| NPV 24 tháng | 935,5 triệu | Sheet 5, C44 |
| NPV 24 tháng, kịch bản xấu | −5.001,5 triệu | Sheet 5, D44 |
| Tháng hết tiền, kịch bản xấu | 7 | Sheet 5, D47 |

## Slide 3 · Rủi ro

- **Biến nguy hiểm nhất: doanh thu bình quân giảm.** Giảm 20% thì NPV từ +935,5 xuống −1.965,1 triệu và hết tiền tháng 8. Dễ xảy ra vì 64,9% doanh thu đến từ 30% văn phòng lớn; nếu nhóm này bỏ đi, NPV còn −3.827,4 triệu.
- **Luật xử lý:** NẾU doanh thu bình quân dưới 3.714.000 đồng/văn phòng/tháng TRONG 2 tháng liên tiếp, trên ít nhất 10 văn phòng đang trả tiền, THÌ dừng ký văn phòng mới, hoãn tuyển và thiết kế lại gói cho văn phòng lớn trong 30 ngày. KHÔNG THÌ không hạ phí vượt 2.200 đồng xuống dưới giá sàn 2.113 đồng.
- **Mức cảnh báo theo dõi hằng tuần (sheet 5, dòng 72–77):** doanh thu bình quân ≥ 3.713.926 đồng · biên gộp ≥ 62,3% · CAC ≤ 11.097.587 đồng · khách mới tháng đầu ≥ 11 văn phòng · chi phí cố định ≤ 245,4 triệu/tháng.

## Link slide của nhóm (nếu có)

<!-- Dán link Google Slides / Canva / PDF ở chế độ ai có link cũng xem được. Không có thì để trống. -->
