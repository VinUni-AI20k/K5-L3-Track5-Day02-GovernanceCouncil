# Mức trưởng thành governance của CaseCo · Nhóm Tập Đoàn Ba Chân

> Tự chấm theo [handout 07](../../docs/handouts/07-tu-cham-capstone.md). Điểm 1–5. Mọi điểm từ 2 trở lên phải có bằng chứng là **đường dẫn tới một file trong repo** ("cho tôi xem"); không có file thì là 1.

Chấm CaseCo như nhóm đang dựng trong repo ngày 2026-12-01, không chấm theo mong muốn.

| Chiều | Điểm (1–5) | Bằng chứng (đường dẫn file) | Bước tiếp theo |
|---|---|---|---|
| Vai trò | 2 | `capstone/van-hanh/raci.md` và `ngay-02/lab-hoi-dong.md` (RACI 8 quyết định, mỗi dòng một A; owner, steward, custodian cho dữ liệu chuyến đi) | Ghi owner, steward, custodian cho mọi bảng dùng chung, trước Ngày 3 |
| Cơ quan và quyết định | 2 | `capstone/van-hanh/so-do-governance.md` và `capstone/quyet-dinh/0002-sms-khuyen-mai-theo-tuyen.md` (bốn tầng, nhịp họp, tín hiệu leo thang; biên bản ghi theo đó, quy chế vẫn là dự thảo) | Đưa quy chế 4 tầng cho ban chỉ đạo ban hành |
| Chính sách và tiêu chuẩn | 2 | `capstone/chinh-sach/chinh-sach-su-dung-du-lieu-chuyen-di.md` và `capstone/chinh-sach/tieu-chuan-so-dien-thoai.md` (có người duyệt, người thi hành, chỉ số đo; mới là bản nháp, chưa ban hành) | Hội đồng duyệt và ban chỉ đạo ban hành; sau đó đo tuân thủ để lên mức 3 |
| Metadata và glossary | 1 | Chưa có catalog, chưa có định nghĩa thuật ngữ thống nhất | Viết định nghĩa "chuyến lặp lại" và "khách đi sân bay thường xuyên" có steward ký |
| Chất lượng dữ liệu | 1 | Biết 7% số điện thoại sai định dạng, nhưng chưa có quy tắc có ngưỡng và người đọc định kỳ | Ban hành quy tắc: số sai định dạng dưới 1% mỗi tuần, steward báo con số ở họp hội đồng |
| Bảo vệ dữ liệu cá nhân | 2 | `capstone/quyet-dinh/0003-chia-se-doi-tac-bao-hiem.md` (có DPO, căn cứ pháp lý trích điều khoản; chưa có hồ sơ đánh giá tác động) | DPO lập hồ sơ đánh giá tác động theo Điều 21 cho Phần A trước 14/12/2026 |

Chiều nhóm muốn nâng trước khi hết khóa, và vì sao: **Chính sách và tiêu chuẩn**, từ 2 lên 3. Nhóm học từ ca Equifax: chính sách vá trong 48 giờ có trên giấy, nhưng thiếu tiêu chuẩn (danh mục tài sản, chứng chỉ còn hạn) và không ai xác nhận đã thực thi, nên lỗ hổng không được vá và vụ xâm nhập kéo dài 76 ngày. Vì vậy hai bản nháp trong `capstone/chinh-sach/` ghi luôn người duyệt, người thi hành và chỉ số đo tuân thủ, thay vì viết văn bản rồi mới tìm người giữ. Để lên mức 3, hai văn bản này phải được ban hành và có ít nhất một kỳ đo tuân thủ thật.
