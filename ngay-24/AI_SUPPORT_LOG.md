# Nhật ký hỗ trợ AI

Ghi rõ việc AI làm, bạn làm, và bạn đã kiểm lại thế nào. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/08-nhiem-vu-5-trinh-bay-va-nop.md#ai-log).

| Việc | AI làm gì? | Bạn làm gì? | Đã kiểm lại và sửa thế nào? |
|---|---|---|---|
| Phần A · ba báo cáo tài chính | Claude Code (Claude Opus 5.5) lập báo cáo kết quả, cân đối, lưu chuyển tiền tệ và nháp câu 1–4, Bài 5 | Giao việc cho AI; đọc lại từng giao dịch ở dòng 7–17 | Mọi ô tự kiểm cột G dòng 23–72 báo "Đạt"; tự cộng lại tiền thật tháng 2 (vào 80, ra 168) để kiểm câu 1 |
| NV1–NV3 · nhập số Đề bài 1 (SổSạch) | Chép số của Đề bài 1 vào sheet 1, 2, 3 và nháp cột nguồn / lý do | Chọn Đề bài 1 cho cả bài | Đối chiếu giá Claude Haiku 4.5 (1 và 5 USD) và tỷ giá 26.170 với sheet 9; chạy `tom_tat.py` xem B24 = 704 đồng, B18, B19, B21, B22 đều Đạt |
| NV4 · 5 câu quyết định | Nháp 5 câu ở sheet 7 từ số trong file | Đọc lại, đối chiếu từng số với `tom_tat.py` | Kiểm luật xử lý đủ NẾU – TRONG – THÌ – KHÔNG THÌ, ngưỡng lấy từ mức hoà vốn tự tính (3.713.926 đồng), không lấy số bản mẫu |
| NV5 · 3 slide | Nháp `slide-trinh-bay.md` | Đọc lại, tập nói dưới 3 phút | Chạy `kiem_nop_bai.py`: số Slide 2 khớp file Excel |
