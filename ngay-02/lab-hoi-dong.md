# Lab Ngày 2 · Phiên hội đồng · Nhóm TrinhNgocNinh

> Chép kết quả từ [trang lab](../docs/lab/lab-ngay-2.html) vào đây.

- Ngày họp: 1/12/2026
- Hồ sơ: MKT-07

## Phân vai

| Vai                       | Người giữ vai (tên GitHub) |
| ------------------------- | -------------------------- |
| Chủ tịch hội đồng         | ninhtrinhdev               |
| Trưởng Marketing          | ninhtrinhdev               |
| Trưởng khối Vận hành      | ninhtrinhdev               |
| Steward dữ liệu chuyến đi | ninhtrinhdev               |
| DPO                       | ninhtrinhdev               |
| Trưởng Data Engineering   | ninhtrinhdev               |
| Quan sát viên             | ninhtrinhdev               |

*Ghi chú: Bài làm cá nhân offline, đã được mentor đồng ý. Người học trực tiếp giữ vai Chủ tịch hội đồng và Quan sát viên; năm vai còn lại do trợ lý AI đóng, chỉ phát biểu theo nội dung thẻ vai.*

## RACI

R người làm · A người ký, **đúng một** mỗi dòng · C hỏi ý kiến trước · I báo sau · để trống nếu không liên quan. Ba dòng cuối dành cho quyết định nhóm tự tìm trong hồ sơ CaseCo (không bắt buộc; để trống cột đầu nếu không dùng).

| Quyết định | TGĐ | CT HĐ | TK VH | TK TC | MKT | Steward | DPO | DE |
|---|---|---|---|---|---|---|---|---|
| Đổi hệ số cước theo tuyến | I | C | A | C | R | C |  | C |
| Đổi đơn vị tiền hoặc cách tổng hợp doanh thu | I | A | C | R | R | C |  | C |
| Dùng số điện thoại hành khách cho SMS khuyến mãi | I | C | A | I | R | C | C | R |
| Chia sẻ dữ liệu chuyến đi cho đối tác ngoài | I | A | C | I | R | C | C | C |
| Mua công cụ catalog 2 tỷ đồng/năm | A | C | I | R | I | C | C | R |
| | | | | | | | | |
| | | | | | | | | |
| | | | | | | | | |

Ô để trống thì xóa dấu ba chấm đi, đừng để lại.

## Ghi chép của quan sát viên

Theo [phiếu quan sát](../docs/handouts/06-phieu-quan-sat.md).

- Tín hiệu leo thang được nêu (ai, lượt thứ mấy): Dữ liệu rời công ty – Trưởng Marketing, lượt 1; Rủi ro pháp lý – DPO, lượt 5; Cần ngân sách hoặc đổi ưu tiên – Trưởng Data Engineering, lượt 7 và Trưởng Marketing, lượt 8; Chạm hơn một owner – Trưởng khối Vận hành, lượt 6. Phiên chạy qua chat nên ghi theo lượt, không theo phút.
- Lúc hội đồng đổi hướng, và lý lẽ khiến đổi: Lượt 1 → 8: Marketing chuyển từ đề xuất duyệt cả Phần A và Phần B sang chấp nhận bỏ Phần B và lùi thời điểm triển khai Phần A. Sự thay đổi chủ yếu xuất phát từ lập luận của DPO ở lượt 5 về rủi ro pháp lý khi cung cấp dữ liệu cá nhân cho đối tác và khả năng giao dịch bị xem là mua bán dữ liệu. Trưởng khối Vận hành ở lượt 6 cũng khẳng định không nên triển khai khi chưa có các biện pháp kiểm soát. Tại lượt 8, Marketing nói: "tôi không muốn khối mình đứng tên một việc có thể bị xem là mua bán dữ liệu khách hàng".
- Điểm nháp trên trang lab (/10, chỉ để nhóm tự xem): 10/10 – Tầng 2, Người ký 2, Căn cứ 2, Điều kiện 2, RACI 2.

## Chữa bài

Một điều nhóm sửa sau phần chữa, và vì sao: Bổ sung tầng quyết định và người ký riêng cho từng phần A và B, thay vì chỉ ghi kết luận chung của Hội đồng. Phần A là sử dụng dữ liệu nội bộ, thuộc thẩm quyền owner dữ liệu; phần B là chia sẻ dữ liệu cho đối tác bên ngoài, thuộc thẩm quyền Hội đồng. Việc sửa giúp quyết định đúng thẩm quyền, xác định rõ trách nhiệm và tránh nhầm lẫn giữa người tham vấn với người có quyền ký.
