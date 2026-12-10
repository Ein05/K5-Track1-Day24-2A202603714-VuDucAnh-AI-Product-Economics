# Ba slide trình bày · SổSạch

## Slide 1 · Kết luận

Thử nghiệm nhỏ SổSạch với 20 văn phòng trong 3 tháng, giá 1.990.000 đồng/tháng gồm 1.000 hóa đơn và 2.200 đồng/hóa đơn vượt, vì cơ sở có NPV +935,5 triệu nhưng xấu hết tiền tháng 7.

- Chưa giải ngân xây đầy đủ 900 triệu hay tuyển đội 6 người; giới hạn tính năng cho thử nghiệm.
- Giả định trần thử nghiệm **420 triệu**: 180 triệu thu hút 20 khách (CAC 9 triệu theo đề) + 120 triệu cho 2 kỹ sư × 20 triệu/tháng × 3 tháng (ước lượng, cần kiểm bằng báo giá) + 75 triệu giá vốn (20 × 3 × 1.239.695 ≈ 74,38 triệu, làm tròn dự phòng) + 45 triệu làm mẫu, công cụ và dự phòng (ước lượng vì phạm vi thu hẹp, cần duyệt dự toán trước chi). Không tính công bán hàng trùng với lương kỹ sư. Đây là đề xuất chưa được mô phỏng, khác dự án đầy đủ ở sheet 5.
- Chỉ mở rộng khi doanh thu ≥3,714 triệu/khách/tháng, churn ≤3%, CAC ≤9 triệu và tính lại dự báo xấu đủ tiền 12 tháng; thử nghiệm ngắn chưa chứng minh được churn dài hạn.

## Slide 2 · Bằng chứng

Số cơ sở, trừ dòng ghi xấu; LTV tính từ lợi nhuận gộp.

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí mỗi việc | 704 đồng | Sheet 1, B24 |
| Biên lợi nhuận gộp | 68,8% | Sheet 4, C7 |
| LTV | 91,0 triệu | Sheet 4, C9 |
| LTV, kịch bản xấu | 35,2 triệu | Sheet 4, D9 |
| LTV ÷ CAC | 10,1 lần | Sheet 4, C11 |
| LTV ÷ CAC, kịch bản xấu | 2,6 lần | Sheet 4, D11 |
| Hoàn vốn CAC (tháng) | 3,3 tháng | Sheet 4, C12 |
| Hoàn vốn CAC (tháng), kịch bản xấu | 8,0 tháng | Sheet 4, D12 |
| NPV 24 tháng | 935,5 triệu | Sheet 5, C44 |
| NPV 24 tháng, kịch bản xấu | -5.001,5 triệu | Sheet 5, D44 |
| Tháng hết tiền, kịch bản xấu | 7 | Sheet 5, D47 |

Tiền thấp nhất: cơ sở **173,3 triệu**, xấu **-3.088,7 triệu**; cơ sở không hết tiền trong 24 tháng và hoàn vốn dự án tháng 21. Lạc quan: NPV +10.833,9 triệu, đáy tiền 761,0 triệu, hoàn vốn dự án tháng 13. Tiền âm ở kịch bản xấu biểu thị thiếu vốn, không phải khoản vay đã có.

Tiền gọi AI **254,37 đồng** nhỉnh hơn công kiểm tra **250 đồng**; hạ tầng, đánh giá và khác **200 đồng**, tổng **704,37 đồng/việc**, phần chìm **176,9%** tiền gọi AI. Khách lớn trả **8,59 triệu = 107,4%** lương 8 triệu, vượt vùng neo 50–70%; giá vốn/doanh thu **32,8%** là đáng lo. Gói không giới hạn đẩy tỷ lệ này lên **141,6%**, gây lỗ; giữ gói kết hợp, kiểm chứng khách có cần hơn một nhân viên và có chịu trả giá này không. Biên sau chia đối tác 0% là **68,8%**.

## Slide 3 · Rủi ro

**Doanh thu bình quân giảm** là biến nguy hiểm nhất: giảm 20% làm NPV mất **2.900,6 triệu**, còn **−1.965,1 triệu**. Khách lớn chiếm **64,9% doanh thu**; nếu họ được thay bằng khách thường, NPV **−3.827,4 triệu**, hết tiền tháng 7. Phụ trách kinh doanh kiểm doanh thu thực trả, phí vượt, tỷ trọng khách lớn và lý do rời bỏ hằng tuần.

**NẾU** doanh thu bình quân <**3.713.926 đồng/khách/tháng**, **TRONG** 2 tháng liên tiếp trên ít nhất 20 khách trả tiền, **THÌ** dừng thu hút khách mới, phỏng vấn khách lớn và thiết kế lại gói; **KHÔNG THÌ** không giảm phí vượt dưới sàn **2.113 đồng** để kéo doanh số.

Ngưỡng nguy (từng biến, giữ các biến khác): doanh thu <3.713.926 đồng; biên <62,3232%; CAC >11.097.587 đồng; khách mới đầu kỳ <11; cố định >245.357.465 đồng/tháng; chia đối tác >6,4502%. Phụ trách kinh doanh cập nhật tuần và đối soát tháng. Đo mức sẵn lòng trả và khả năng giữ khách lớn trước khi đầu tư tiếp; giữ cảnh báo xấu hết tiền tháng 7, áp dụng kế hoạch hoãn tuyển/hoãn xây từ tháng 1.

Nguồn: [Đề bài 1 · SổSạch](../docs/02-ba-de-gia-dinh.md) và [CS9_Workshop.xlsx](CS9_Workshop.xlsx), sheet 1–5, 7. Số kinh doanh là giả định của đề; dự toán thử nghiệm ghi riêng ở Slide 1. Không có khảo sát hoặc hợp đồng thực tế trong repo.

Thời lượng gợi ý: Slide 1 45 giây (dự toán dùng khi hỏi), Slide 2 75 giây (đọc các số chính), Slide 3 60 giây.
