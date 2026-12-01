# Lab Ngày 2 · Phiên hội đồng · Nhóm Tập Đoàn Ba Chân

> Chép kết quả từ [trang lab](../docs/lab/lab-ngay-2.html) vào đây. Điền mọi chỗ "…". Hai biên bản nằm ở `capstone/quyet-dinh/0002-*.md` và `0003-*.md`.

- Ngày họp: 2026-12-01
- Hồ sơ: MKT-07

## Phân vai

| Vai | Người giữ vai (tên GitHub) |
|---|---|
| Chủ tịch hội đồng | @dihnhuonq130104 |
| Trưởng khối Marketing | @Jay-Gabriel |
| Trưởng khối Vận hành | @nghongsan |
| Steward dữ liệu chuyến đi | @laminh-h |
| DPO | @NguyenQuangDunghe161764 |
| Trưởng Data Engineering | @AnK17-UIT |
| Quan sát viên | @Hung-341 |

## RACI

R người làm · A người ký, **đúng một** mỗi dòng · C hỏi ý kiến trước · I báo sau · để trống nếu không liên quan. Ba dòng cuối dành cho quyết định nhóm tự tìm trong hồ sơ CaseCo (không bắt buộc; để trống cột đầu nếu không dùng).

| Quyết định | TGĐ | CT HĐ | TK VH | TK TC | MKT | Steward | DPO | DE |
|---|---|---|---|---|---|---|---|---|
| Đổi hệ số cước theo tuyến | | C | A | C | I | C | | R |
| Đổi đơn vị tiền hoặc cách tổng hợp doanh thu | I | A | C | C | C | R | | R |
| Dùng số điện thoại hành khách cho SMS khuyến mãi | | C | A | | R | C | C | R |
| Chia sẻ dữ liệu chuyến đi cho đối tác ngoài | I | A | C | | C | C | C | R |
| Mua công cụ catalog 2 tỷ đồng/năm | A | R | I | C | I | C | I | C |
| Chuẩn hoá số điện thoại sai định dạng về E.164 | | | I | | | A | | R |
| | | | | | | | | |
| | | | | | | | | |

TGĐ tổng giám đốc · CT HĐ chủ tịch hội đồng dữ liệu · TK VH, TK TC trưởng khối Vận hành, Tài chính · MKT trưởng Marketing · Steward steward dữ liệu chuyến đi · DE trưởng Data Engineering (custodian, không bao giờ là A).

Lý do chọn A cho từng dòng:

- **Hệ số cước theo tuyến:** hồ sơ CaseCo Ngày 1 ghi bảng giá cước do nhóm Định giá soạn, trưởng khối Vận hành phê duyệt, nên chỉ có một owner. Dữ liệu không rời công ty, không cần ngân sách. Tầng owner. Tài chính là C: được hỏi trước vì doanh thu bị ảnh hưởng, nhưng không giữ bảng giá nên không phải owner thứ hai. Nếu Tài chính phản đối và hai bên không thống nhất được thì mới chạm hơn một owner và lên hội đồng.
- **Đơn vị tiền / tổng hợp doanh thu:** định nghĩa doanh thu dùng chung cho Tài chính và Marketing, tức là chạm hơn một owner. Tầng hội đồng, chủ tịch hội đồng ký.
- **SMS khuyến mãi:** dùng trong công ty, một owner. Tầng owner, khớp biên bản 0002.
- **Chia sẻ cho đối tác ngoài:** dữ liệu rời công ty và có rủi ro pháp lý. Tầng hội đồng, khớp biên bản 0003.
- **Catalog 2 tỷ đồng/năm:** cần ngân sách. Tầng ban chỉ đạo, tổng giám đốc ký. Chủ tịch hội đồng là R: chủ trì đánh giá, chọn công cụ, lập tờ trình mua sắm. Tài chính (thẩm định ngân sách), Steward và DE (đánh giá kỹ thuật, là người dùng công cụ) là C. Vận hành, Marketing, DPO bị ảnh hưởng nhưng không có quyền với công cụ nên là I.
- **Chuẩn hoá E.164 (nhóm tự thêm):** làm theo quy tắc định dạng đã ban hành, không có tín hiệu leo thang nào. Tầng steward, như bản tốt ở handout 05.

## Ghi chép phiên họp

Ghi theo thứ tự lượt nói, từ ghi âm của quan sát viên.

- **Chủ tịch** (mở phiên): đọc quy chế. Dữ liệu đưa ra ngoài do hội đồng quyết; dữ liệu dùng trong công ty do owner quyết, hội đồng cho ý kiến; không chốt được hoặc cần ngân sách thì lên ban chỉ đạo. Mỗi lượt có giới hạn thời gian. Mời trưởng Marketing trình bày.
- **Trưởng Marketing** (trình bày): Phần A dùng điểm đón, điểm trả, giờ đi, số điện thoại để gửi SMS khuyến mãi cho khách đi tuyến lặp lại hằng ngày (đi học, đi làm), mục tiêu tăng 10% chuyến lặp lại quý I/2027. Phần B chia sẻ tên, số điện thoại, ngày đón của khách đi sân bay từ 2 lần/tháng cho đối tác bảo hiểm du lịch. Phần B lúc đầu bị trình bày nhầm thành đối tác gửi dữ liệu cho CaseCo và 15.000 đồng là khoản giảm cho khách. Theo hồ sơ thì ngược lại: CaseCo gửi dữ liệu, đối tác trả CaseCo 15.000 đồng mỗi khách. Mong hội đồng duyệt cả hai phần.
- **Trưởng Data Engineering** (kỹ thuật): là custodian, "không có quyền quyết định", chỉ thực thi quyết định đã ký. Không xuất bảng thô cho Marketing; tạo segment ngay trong công cụ SMS; lọc được chỉ khách đã bật đồng ý; khoảng 3 ngày kể từ khi có quyết định chính thức và tiêu chí rõ ràng.
- **Trưởng khối Vận hành** (owner): ủng hộ tăng trưởng nhưng "sẽ không thay thế Marketing để ký"; tháng trước có 40 khiếu nại về tin nhắn quảng cáo không mong muốn, mở rộng gửi thì con số sẽ tăng. Đề nghị tách hồ sơ làm hai phần. Đồng ý Phần A với hai điều kiện: Marketing chịu trách nhiệm thực hiện, DE chỉ làm theo; có nút từ chối một bước và danh sách loại trừ trước mỗi đợt gửi từ 15/12.
- **Chủ tịch hỏi Steward:** nếu chỉ gửi cho 55% khách đã đồng ý thì còn vấn đề gì không?
- **Steward:** rủi ro giảm đáng kể, nhưng vẫn cần xác minh đồng ý hợp lệ, xử lý số sai định dạng, giới hạn dữ liệu sử dụng, cập nhật trạng thái rút đồng ý. Đề xuất Phần A chấp thuận có điều kiện, có kiểm soát và đánh giá trước khi triển khai.
- **Chủ tịch hỏi lọc số sai định dạng; Data Engineering trả lời:** chuẩn hoá được bằng quy tắc hoặc một công cụ nhỏ, là một bước trong quy trình, vài giờ, nằm trong 3 ngày triển khai.
- **Chủ tịch hỏi lại owner; Trưởng khối Vận hành:** đồng ý; muốn theo dõi số khiếu nại hằng tuần, vượt mức tháng trước thì dừng chiến dịch.
- **DPO** (căn cứ pháp lý, Phần A): dùng điểm đón, điểm trả, giờ đi để chọn người nhận khuyến mãi là mục đích mới, cần thông báo và sự đồng ý của hành khách (Điều 9 khoản 2); cần hồ sơ đánh giá tác động (Điều 21); chưa xác định lịch sử chuyến đi có thuộc dữ liệu nhạy cảm theo Nghị định 356/2025, sẽ trả lời trước khi triển khai. Các ý này là căn cứ cho điều kiện 2, 3 của Phần A và khớp với ý Steward về xác minh đồng ý hợp lệ.
- **Trưởng khối Vận hành:** Phần B "sẽ không quyết định trong hôm nay mà cần DPO thẩm định", vì dữ liệu rời công ty, vượt quyền owner.
- **Chủ tịch chốt Phần A:** dùng trong nội bộ công ty, "thuộc tầng marketing, và tôi sẽ là người ký", chấp thuận có điều kiện theo các điều kiện vừa thảo luận. Mời thư ký đọc lại quyết định.
- **DPO** (Phần B): DPO là nhân sự tư vấn về luật, không phải người duyệt. Trả 15.000 đồng mỗi khách là mua bán dữ liệu cá nhân, bị cấm theo Điều 7 khoản 6. Không thu tiền thì tránh được lỗi này, nhưng vẫn cần sự đồng ý của khách để cung cấp cho bên khác (Điều 15 khoản 2 điểm b). "Chúng ta có cần trường đồng ý nào cho việc chia sẻ với bên thứ ba không?" Hiện chưa có trường đó, nên: "Đối với phần B thì tôi không đề xuất chia sẻ danh sách hành khách cho đối tác bảo hiểm ở thời điểm hiện tại."
- **Chủ tịch chốt Phần B:** hỏi còn ý kiến khác không; không có thì chốt, điều kiện như mọi người đã trình bày.

## Hai quyết định

- Phần A: `capstone/quyet-dinh/0002-sms-khuyen-mai-theo-tuyen.md`, người ký: Trưởng khối Vận hành
- Phần B: `capstone/quyet-dinh/0003-chia-se-doi-tac-bao-hiem.md`, người ký: Chủ tịch hội đồng dữ liệu

## Ghi chép của quan sát viên

Theo [phiếu quan sát](../docs/handouts/06-phieu-quan-sat.md). Ghi âm không có đồng hồ nên ghi theo thứ tự lượt nói thay cho phút.

**Ai đã nói (trong phần ghi âm có được)**

| Vai | Số lượt | Ý chính |
| --- | --- | --- |
| Chủ tịch hội đồng | 6 | Đọc quy chế; hỏi Steward về nhóm 55%; hỏi lọc số sai; hỏi lại owner; chốt Phần A; chốt Phần B |
| Trưởng khối Marketing | 1 | Trình bày hai phần, nhầm chiều dữ liệu và khoản 15.000 đồng ở Phần B |
| Trưởng khối Vận hành | 3 | Không ký thay Marketing; tách hai phần; nút từ chối và danh sách loại trừ; Phần B cần DPO thẩm định; theo dõi khiếu nại hằng tuần |
| Steward dữ liệu chuyến đi | 1 | Gửi cho 55% đã đồng ý thì rủi ro giảm, vẫn cần kiểm soát; đề xuất chấp thuận có điều kiện |
| DPO | 2 | Phần A: mục đích mới cần đồng ý, cần đánh giá tác động, câu hỏi dữ liệu nhạy cảm còn mở. Phần B: cấm mua bán (Điều 7 k.6), bỏ tiền vẫn cần đồng ý cho bên thứ ba, không chia sẻ lúc này |
| Trưởng Data Engineering | 2 | Không có quyền quyết; segment trong công cụ SMS, không xuất bảng thô; chuẩn hoá số trong vài giờ |

- Tín hiệu leo thang được nêu (ai, lượt nào):
  - **Dữ liệu rời công ty:** chủ tịch nêu ở lượt 1 khi đọc quy chế; trưởng khối Vận hành gắn vào Phần B khi đề nghị chờ DPO thẩm định.
  - **Rủi ro pháp lý:** DPO nêu cho cả hai phần (Điều 9, 21 cho Phần A; Điều 7 k.6, Điều 15 cho Phần B). Steward nhắc lại ở Phần A: xác minh đồng ý hợp lệ, cập nhật rút đồng ý.
  - **Cần ngân sách:** chủ tịch nêu ở lượt 1, không gắn vào phần nào vì hai phần đều không xin ngân sách.
  - **Chạm hơn một owner:** không ai nêu.
  - Khi chốt Phần A, chủ tịch không đối chiếu bốn tín hiệu.
- Lúc hội đồng đổi hướng, và lý lẽ khiến đổi:
  1. Lượt 4, trưởng khối Vận hành đề nghị tách hồ sơ làm hai phần và ra điều kiện cho Phần A, thay vì duyệt cả gói như Marketing mong muốn.
  2. Lượt 5–6, chủ tịch hỏi về nhóm 55% khách đã đồng ý; Steward trả lời: "Nếu marketing chỉ triển khai với nhóm 55% khách hàng đã đồng ý thì tôi cho rằng rủi ro có thể giảm đáng kể." Phần A chuyển sang hướng chấp thuận có điều kiện, chỉ gửi cho khách đã đồng ý.
  3. Lượt chốt, chủ tịch đặt Phần A ở "tầng marketing" và tự ký, lệch với quy chế chủ tịch đọc ở lượt 1 (dùng trong công ty do owner quyết). Khi viết biên bản, nhóm đối chiếu lại quy chế và ghi tầng owner, người ký trưởng khối Vận hành.
  4. Phần B, theo ý DPO: hội đồng chuyển từ "bỏ khoản thu tiền thì chia sẻ được" sang "không chia sẻ ở thời điểm hiện tại", vì bỏ tiền đi thì vẫn thiếu một trường đồng ý riêng cho việc chia sẻ với bên thứ ba.
- Điểm nháp trên trang lab (/10, chỉ để nhóm tự xem): 8/10

| Tiêu chí | Điểm | Ghi chú |
| --- | --- | --- |
| Tách đúng hai tầng | 1 | Biên bản ghi đúng (A owner, B hội đồng), nhưng trong phiên chủ tịch chốt Phần A sai tầng và không nêu tín hiệu |
| Mỗi quyết định một người ký | 1 | Biên bản đúng một chức danh mỗi phần; trong phiên chủ tịch tự nhận ký Phần A |
| Căn cứ pháp lý cho Phần B | 2 | Biên bản trích Điều 7 k.6, Điều 15 k.2 điểm b, Điều 9 k.2, có giải thích |
| Điều kiện cho Phần A | 2 | 6 điều kiện có người làm, ngưỡng, hạn, phần lớn do owner và Steward nêu trong phiên; xem lại 15/1/2027 |
| RACI 5 quyết định | 2 | 5/5 dòng đúng một A, DE không là A |
| Tổng | 8/10 | |

## Ca nhóm chọn: Equifax

Câu 5 handout 03: nếu CaseCo chỉ được học một ca, nhóm chọn **Equifax** ([hồ sơ ca](../docs/ho-so-ca/ca-2-equifax.md)).

**Vì sao chọn.** Equifax có chính sách vá lỗ hổng nghiêm trọng trong 48 giờ, nhận cảnh báo ngày 8/3/2017 và gửi email yêu cầu vá cho hơn 400 người ngày 9/3. ACIS vẫn không được vá, và kẻ tấn công ở trong hệ thống 76 ngày. CaseCo đang ở đúng tình trạng đó: chưa có catalog, chưa có sổ quyết định, nên có viết chính sách thì cũng chưa ai biết nó áp vào bảng nào và ai xác nhận đã làm.

**Bốn tầng quy tắc ở Equifax, tầng nào đứt.**

| Tầng | Ở Equifax | Đứt ở đâu |
|---|---|---|
| Nguyên tắc | Dữ liệu tín dụng phải được bảo vệ | Có, nhưng không ghi ai giữ |
| Chính sách | Vá lỗ hổng nghiêm trọng trong 48 giờ | Có văn bản; không ai ký xác nhận đã thực thi, không chỉ số |
| Tiêu chuẩn | Danh mục tài sản, chứng chỉ còn hạn, không lưu mật khẩu dạng thường | Thiếu: không xác định được hệ thống nào cần vá; hơn 300 chứng chỉ hết hạn, thiết bị giám sát tắt 19 tháng |
| Quy trình | Email gửi hơn 400 người | Không có người xác nhận đã vá xong, không hạn, không người kiểm |

**Điểm "quản lý bản vá" đầu 2017: 1/5.** Có văn bản nhưng không có người giữ, không có bằng chứng thực thi. Theo quy tắc của lớp, có văn bản chưa chắc đã trên 1.

**Nhân viên IT bị đổ lỗi là R, không phải A.** Không ai được giao làm A cho việc "đã vá xong". CSO soạn quy định nhưng báo cáo cho giám đốc pháp chế, không có quyền với đội IT. Quy trách nhiệm cho một nhân viên che mất chỗ thiếu A.

**Biến email gửi 400 người thành một quy trình.**
1. Đội an ninh phân loại lỗ hổng nghiêm trọng và tra danh mục tài sản để ra danh sách hệ thống bị ảnh hưởng, trong 4 giờ.
2. Mỗi hệ thống trong danh sách có một owner ký (A); đội IT vá (R) trong 48 giờ.
3. Đội an ninh quét lại sau khi vá; hệ thống còn lỗ hổng thì mở lại ticket và báo owner.
4. Chỉ số: tỷ lệ hệ thống được vá đúng hạn, ngưỡng 100% với lỗ hổng nghiêm trọng; CIO đọc hằng tuần, báo hội đồng quản trị hằng quý.

**Ký kế hoạch "rút thời hạn vá xuống 24 giờ" không?** Không. Đổi 48 giờ thành 24 giờ chỉ sửa tầng chính sách, còn chỗ đứt nằm ở tiêu chuẩn (danh mục tài sản) và quy trình (không ai xác nhận đã vá). Nhóm sẽ làm danh mục tài sản có owner trước, rồi sửa cấu trúc để người soạn quy tắc có quyền với người thực thi.

**Áp vào CaseCo.** Hai biên bản hôm nay đều có người ký, điều kiện có người làm, ngưỡng, hạn và ngày xem lại cụ thể, là những thứ Equifax thiếu. Với chính sách xóa dữ liệu 30 ngày của CaseCo, nhóm đề xuất hai bằng chứng: (1) tỷ lệ yêu cầu xóa đóng ticket trong 30 ngày, steward đọc hằng tuần; (2) mỗi tháng DE chạy truy vấn kiểm tra ngẫu nhiên 20 khách đã xóa, ngưỡng 0 bản ghi còn sót, DPO đọc hằng tháng.

## Chữa bài

Một điều nhóm sửa sau phần chữa, và vì sao: trong phiên, chủ tịch chốt Phần A "thuộc tầng marketing" và tự ký. Khi viết biên bản, nhóm đối chiếu lại quy chế mà chính chủ tịch đã đọc ở đầu phiên: dùng dữ liệu trong công ty do owner của mảng quyết, hội đồng cho ý kiến. Nhóm sửa thành tầng owner, người ký là trưởng khối Vận hành; Marketing là R, chủ tịch hội đồng là C. Không có "tầng marketing". Nếu chủ tịch ký cả hai phần thì Phần A bị đẩy lên tầng hội đồng, dù không có tín hiệu leo thang nào buộc phải lên.

Khi lập RACI, nhóm sửa thêm hai chỗ. Thứ nhất, không ghi "ngoài A và R tất cả là C": C là người được hỏi ý kiến trước, ai cũng là C thì việc nhỏ cũng phải đi hỏi cả nhóm; người không liên quan để trống, người cần biết kết quả là I. Thứ hai, I là chức danh trong công ty được báo sau, không phải khách hàng.
