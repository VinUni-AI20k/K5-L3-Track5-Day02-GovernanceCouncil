# Quyết định 0002 · Sử dụng dữ liệu hành khách cho SMS khuyến mãi

- Hồ sơ: MKT-07 · Phần A
- Ngày họp: 01/12/2026
- Tầng: owner
- Kết quả: Trả lại hồ sơ
- Quyết định: Trả hồ sơ để bổ sung căn cứ xử lý dữ liệu, hoàn thiện sự đồng ý của khách hàng và các biện pháp kiểm soát trước khi xem xét triển khai SMS khuyến mãi theo tuyến lặp lại. Không được gửi SMS theo đề xuất hiện tại.
- A (người ký, một chức danh): Trưởng khối Vận hành
- C: Chủ tịch Hội đồng, Trưởng Marketing, Steward dữ liệu chuyến đi, DPO, Trưởng Data Engineering
- I:
- Căn cứ pháp lý: Luật 91/2025/QH15, Điều 2 khoản 1 và 6, Điều 9 khoản 2, Điều 21 khoản 1 và Điều 28 khoản 3, 5, 8; việc phân tích tuyến lặp lại và quảng cáo cá nhân hóa cần có căn cứ xử lý, sự đồng ý tự nguyện, trong đó hành khách biết rõ loại dữ liệu được xử lý, mục đích xử lý, bên kiểm soát hoặc bên kiểm soát và xử lý dữ liệu cá nhân, cùng quyền và nghĩa vụ của mình (Điều 9 khoản 2), và cơ chế từ chối quảng cáo.
  - Luật Bảo vệ dữ liệu cá nhân số 91/2025/QH15, Điều 2 khoản 1 và khoản 6: số điện thoại, dữ liệu chuyến đi có thể xác định hành khách là dữ liệu cá nhân; phân tích, tổng hợp và sử dụng các dữ liệu này là hoạt động xử lý dữ liệu cá nhân.
  - Điều 9 khoản 2: sự đồng ý chỉ có hiệu lực khi khách hàng tự nguyện và biết rõ loại dữ liệu, mục đích xử lý, bên kiểm soát hoặc bên kiểm soát và xử lý, quyền và nghĩa vụ của mình. Trường đồng ý nhận khuyến mãi hiện tại chưa chứng minh khách đã biết việc phân tích tuyến lặp lại để cá nhân hóa SMS.
  - Điều 21 khoản 1 và Điều 38 khoản 2, khoản 3: cần xác định nghĩa vụ lập hồ sơ đánh giá tác động xử lý dữ liệu cá nhân và kiểm tra điều kiện ngoại lệ. Chưa có dữ liệu về quy mô doanh nghiệp và số lượng chủ thể để kết luận ngoại lệ có áp dụng.
  - Điều 28 khoản 3: xử lý dữ liệu khách hàng để kinh doanh dịch vụ quảng cáo phải có sự đồng ý trên cơ sở khách hàng biết rõ nội dung, phương thức, hình thức, tần suất giới thiệu sản phẩm.
  - Điều 28 khoản 5: khách hàng có quyền yêu cầu ngừng nhận thông tin quảng cáo; doanh nghiệp phải có cơ chế và ngừng quảng cáo theo yêu cầu.
  - Điều 28 khoản 8 điểm b: khi quảng cáo theo hành vi, mục tiêu cụ thể hoặc cá nhân hóa, phải có phương thức cho phép chủ thể dữ liệu từ chối chia sẻ dữ liệu, xác định thời gian lưu trữ và xóa, hủy dữ liệu khi không còn cần thiết.
  - Điều 31 khoản 1 và Nghị định 356/2025/NĐ-CP, Điều 4: cần đối chiếu bản chất nguồn dữ liệu vị trí và danh mục dữ liệu nhạy cảm. Chưa đủ căn cứ kết luận lịch sử điểm đón/trả trong hồ sơ này là dữ liệu vị trí được xác định qua công nghệ định vị hoặc dữ liệu cá nhân nhạy cảm.
  - Nguồn luật: Công báo số 971 + 972 ngày 24/7/2025; Luật có hiệu lực từ ngày 01/01/2026.
- Ngày xem lại: 2027-01-15

## Vì sao ở tầng này

Đây là hoạt động sử dụng dữ liệu trong nội bộ doanh nghiệp, không có đề xuất chuyển dữ liệu hành khách cho đối tác ngoài. Theo quy chế phân quyền của phiên họp, hoạt động sử dụng dữ liệu nội bộ thuộc thẩm quyền owner của vùng dữ liệu; hội đồng tham gia ý kiến.

Dữ liệu chuyến đi do khối Vận hành quản lý theo phân vai trong phiên. Vì vậy, quyết định được đặt ở tầng owner, người ký là Trưởng khối Vận hành. Hội đồng không thay owner quyết định việc sử dụng dữ liệu nội bộ.

Các tín hiệu rủi ro đã xuất hiện:
- Dữ liệu được sử dụng cho mục đích mới: phân tích tuyến lặp lại và gửi quảng cáo cá nhân hóa.
- Có nhiều bộ phận tham gia: Marketing đề xuất mục đích, Vận hành quản lý dữ liệu chuyến đi, Steward quản trị dữ liệu, DPO đánh giá tuân thủ và Data Engineering triển khai kỹ thuật.
- Có rủi ro pháp lý và quyền riêng tư: dữ liệu điểm đón/trả lặp lại có thể giúp suy luận địa chỉ nhà hoặc nơi làm việc.
- Có nhu cầu ngân sách bổ sung cho giám sát khiếu nại và tự động dừng chiến dịch. Phần ngân sách này được chuyển Ban chỉ đạo xem xét riêng, không nằm trong quyết định sử dụng dữ liệu ở tầng owner.

Không có tín hiệu dữ liệu được chuyển ra ngoài doanh nghiệp trong Phần A. Việc không chuyển dữ liệu ra ngoài không loại bỏ nghĩa vụ tuân thủ khi phân tích và sử dụng dữ liệu cá nhân.

## Điều kiện

Hồ sơ chỉ được xem xét lại khi hoàn thành các điều kiện sau. Các mốc và ngưỡng dưới đây là yêu cầu kiểm soát do quyết định này đặt ra, không phải con số được quy định trực tiếp trong luật.

1. **DPO** hoàn thành trước ngày 10/12/2026 bản ghi nhớ phân loại dữ liệu chuyến đi, đối chiếu Nghị định 356/2025/NĐ-CP và Điều 31 Luật 91/2025/QH15. Kết quả phải phân loại riêng dữ liệu điểm đón, điểm trả, thời gian chuyến đi và số điện thoại; nội dung nào chưa đủ căn cứ phải ghi rõ là chưa xác định và nêu căn cứ cần tra cứu tiếp.

2. **Trưởng Marketing** hoàn thành trước ngày 15/12/2026 nội dung thông báo và cơ chế lấy sự đồng ý mới. Nội dung phải nêu rõ loại dữ liệu được dùng, mục đích phân tích tuyến lặp lại, nội dung và tần suất SMS, bên kiểm soát dữ liệu, quyền từ chối và cách rút lại sự đồng ý. Danh sách gửi thử nghiệm phải đạt 100% bản ghi có sự đồng ý hợp lệ cho đúng mục đích; loại toàn bộ khách có trạng thái off hoặc null.

3. **DPO** hoàn thành trước ngày 22/12/2026 hồ sơ đánh giá tác động xử lý dữ liệu cá nhân, trong đó đánh giá rủi ro suy luận địa chỉ nhà/nơi làm việc, phạm vi dữ liệu, thời gian lưu trữ, quyền truy cập và cơ chế từ chối quảng cáo. Hồ sơ phải mô tả phương án phân đoạn trong công cụ SMS, không xuất bảng dữ liệu thô cho Marketing.

4. **Trưởng Data Engineering** hoàn thành trước ngày 10/01/2027 phương án kỹ thuật và bằng chứng kiểm thử: 100% bản ghi gửi SMS phải qua bộ lọc consent; 100% số điện thoại sai định dạng bị loại; không có thao tác tự sửa hoặc đoán số điện thoại; không xuất dữ liệu thô chứa thông tin chuyến đi cho Marketing. Mọi lần tạo danh sách phải có log kiểm tra được.

5. **Trưởng Data Engineering** hoàn thành trước ngày 10/01/2027 phương án giám sát và tự động dừng chiến dịch. Ngưỡng dừng đề xuất: dừng ngay khi có từ 3 khiếu nại trong 24 giờ hoặc tỷ lệ khiếu nại đạt từ 0,5% số SMS đã gửi trong cửa sổ 24 giờ, lấy điều kiện nào đến trước. Ngưỡng này phải được kiểm thử và có khả năng dừng gửi thực tế; nếu cần ngân sách thì trình Ban chỉ đạo phê duyệt trước khi triển khai. Không được khởi chạy chiến dịch khi chưa có cơ chế dừng hoạt động.

## Bối cảnh

Marketing đề xuất gửi SMS khuyến mãi cho khách có tuyến đi lặp lại, sử dụng số điện thoại, điểm đón, điểm trả và thời gian chuyến đi. Mục tiêu là tăng 10% số chuyến đi lặp lại trong Quý I/2027, dự kiến triển khai từ ngày 15/12/2026.

Marketing cho biết ứng dụng có ô bật/tắt nhận khuyến mãi nhưng không nắm chi tiết. Steward cho biết trường đồng ý nhận khuyến mãi chỉ có từ tháng 3/2026; khoảng 55% khách đang bật, gần một nửa còn lại tắt hoặc không có giá trị. Marketing chưa có bằng chứng khách đã đồng ý cho việc phân tích lịch sử tuyến đường để cá nhân hóa quảng cáo.

Steward xác nhận không có bản ghi thể hiện khách đã đồng ý sử dụng điểm đón, điểm trả và thời gian chuyến đi cho mục đích marketing. Khoảng 7% số điện thoại sai định dạng. Các tuyến lặp lại có thể làm lộ suy luận về địa chỉ nhà hoặc nơi làm việc.

DPO yêu cầu xác định phân loại dữ liệu theo Nghị định 356/2025/NĐ-CP, làm rõ sự đồng ý cho mục đích mới và hoàn thành đánh giá tác động xử lý dữ liệu cá nhân trước khi triển khai.

Vận hành xác nhận có 40 khiếu nại về tin nhắn khuyến mãi không mong muốn trong tháng trước; không đồng ý triển khai khi chưa có kiểm soát. Data Engineering xác nhận có thể lọc khách đã đồng ý và phân đoạn ngay trong công cụ SMS để Marketing không truy cập bảng dữ liệu thô, mất khoảng 3 ngày. Việc loại số điện thoại sai định dạng có thể làm được nhưng Data Engineering chưa đưa ra thời gian ước lượng, sẽ xác nhận sau phiên. Tuy nhiên, cơ chế giám sát khiếu nại và tự động dừng chiến dịch chưa tồn tại, cần phát triển thêm và có thể cần ngân sách.

Marketing chấp nhận lùi mốc 15/12 và bỏ phương án chia sẻ dữ liệu cho đối tác. Marketing lưu ý việc lùi lịch có thể ảnh hưởng KPI tăng 10% số chuyến đi lặp lại trong Quý I/2027.

Kết luận: trả hồ sơ Phần A để bổ sung các điều kiện nêu trên. Chưa được gửi SMS theo đề xuất hiện tại. Ngân sách phát triển giám sát và tự động dừng chiến dịch được trình Ban chỉ đạo xem xét riêng.