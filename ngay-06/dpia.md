# DPIA · FaceCheck và SafeScore · Nhóm aialphaproduct

> Mẫu cho Lab 6. Các bảng chi tiết nằm trong `luong-du-lieu.csv`, `muc-dich.csv`, `rui-ro.csv`;
> ở đây chỉ viết phần máy không tính được. Chạy `python3 scripts/kiem_dpia.py` để soát.
>
> Thứ tự các mục bám nội dung báo cáo đánh giá tác động (Mẫu số 10; Nghị định 356/2025, Điều 19 khoản 3):
> thông tin các bên → mô tả mục đích, loại dữ liệu, hoạt động xử lý, sơ đồ luồng → đánh giá tuân thủ → rủi ro, hậu quả
> → biện pháp giảm thiểu → kết luận. Hồ sơ thật gửi cơ quan chuyên trách trong 60 ngày kể từ khi bắt đầu xử lý (Luật 91, Điều 21), kèm Mẫu 02a/02b, hợp đồng xử lý dữ liệu và
> các chính sách liên quan; lab chỉ làm phần báo cáo.

## 1 · Mô tả

- Tính năng làm gì, cho ai, từ khi nào: FaceCheck xác thực danh tính tài xế bằng nhận diện khuôn mặt mỗi đầu ca làm việc (từ Q4/2026); SafeScore tính điểm an toàn lái xe liên tục dựa trên GPS và cảm biến điện thoại. Hai tính năng nhắm vào toàn bộ tài xế đang hoạt động trên nền tảng CaseCo (ước tính 15.000 người).
- Bên kiểm soát dữ liệu: CaseCo · Bên xử lý (nhà cung cấp): FaceCheck Pte. Ltd. (Singapore)
- Số tài xế bị ảnh hưởng (ước lượng): 15.000 tài xế

## 2 · Mục đích, loại dữ liệu và luồng

- Bảng mục đích ở `muc-dich.csv`, luồng ở `luong-du-lieu.csv`, sơ đồ máy sinh ở `ket-qua/dpia-tom-tat.md`.
- Dữ liệu cá nhân nhạy cảm trong luồng: `anh_khuon_mat` (sinh trắc học — dùng để nhận diện danh tính người cụ thể), `anh_cccd` (ảnh giấy tờ tùy thân — chứa thông tin nhân thân đầy đủ), `vector_khuon_mat` (vẫn là sinh trắc học — vector đặc trưng có thể dùng để nhận diện lại), `toa_do_gps` (vị trí qua dịch vụ định vị — theo dõi hành trình liên tục), `danh_sach_ung_dung` (dữ liệu theo dõi hành vi trên không gian mạng).

## 3 · Cần thiết và cân xứng

- Quét mặt mỗi ca có cần không, hay mỗi tuần, hay chỉ khi có dấu hiệu bất thường? Vì sao: Quét mỗi đầu ca là hợp lý vì mục đích chống mượn tài khoản xảy ra ngay lúc bắt đầu nhận chuyến. Quét mỗi tuần không đủ ngăn chặn ngay; quét khi có dấu hiệu bất thường là phương án ít xâm phạm hơn nhưng cần cơ chế phát hiện bất thường trước đó. Nhóm đề xuất giữ quét mỗi ca nhưng không lưu ảnh sau khi có kết quả khớp.
- Có cần gửi `anh_cccd` sang nhà cung cấp không, hay chỉ lần đầu: Chỉ cần gửi lần đầu để FaceCheck tạo vector tham chiếu. Từ lần thứ hai trở đi chỉ cần gửi ảnh chụp mặt đầu ca và so với vector đã lưu; không cần gửi CCCD mỗi lần — đây là trường thu thừa cần đàm phán lại với FaceCheck.
- GPS mỗi giây kể cả lúc không chở khách có cần không: Không cần. Mục đích tính điểm an toàn chỉ cần dữ liệu khi có hành khách; GPS lúc không chở khách là thu thừa và xâm phạm quyền riêng tư ngoài giờ làm. Đề xuất chỉ bật SafeScore khi chuyến đang diễn ra.
- Những trường máy báo "thu thừa", nhóm xử lý thế nào: `danh_ba_dien_thoai` và `danh_sach_ung_dung` do SDK phân tích bên thứ ba thu thập nhưng không mục đích nào trong FaceCheck/SafeScore cần đến. Nhóm quyết định tắt hai tính năng này trong cấu hình SDK ngay trước khi ra mắt.
- Điều khoản "nhà cung cấp dùng ảnh để cải thiện mô hình": Từ chối. Ảnh khuôn mặt tài xế là sinh trắc học nhạy cảm; CaseCo không có quyền cho phép FaceCheck dùng để huấn luyện mô hình vì tài xế chưa đồng ý riêng cho mục đích này. Cần đàm phán lại hợp đồng để loại bỏ điều khoản này.

## 4 · Chuyển ra nước ngoài

- Các chặng ra nước ngoài nhóm tìm được: (1) `kho_tai_xe → facecheck_api` tại Singapore: gửi `anh_khuon_mat` và `anh_cccd` mỗi đầu ca. (2) `kho_tai_xe → sao_luu_dam_may` vùng Singapore: sao lưu hằng đêm toàn bộ dữ liệu tài xế bao gồm ảnh, vector, GPS.
- Hồ sơ cần lập, gửi ai, hạn bao lâu: Lập báo cáo đánh giá tác động chuyển dữ liệu cá nhân ra nước ngoài theo Mẫu số 09, kèm Mẫu 01a/01b và hợp đồng xử lý dữ liệu với FaceCheck và nhà cung cấp đám mây. Gửi lên cơ quan chuyên trách của Bộ Công an (A05) trong 60 ngày kể từ ngày đầu tiên chuyển dữ liệu (Luật 91/2025, Điều 20).

## 5 · Quyền của tài xế

- Tài xế được biết những gì trước khi bật tính năng: Mục đích quét mặt; đối tác xác thực là FaceCheck Pte. Ltd.; dữ liệu xử lý tại Singapore; thời hạn lưu ảnh và vector; điểm an toàn ảnh hưởng đến xếp chuyến như thế nào; quyền xem, sửa, phản đối và rút đồng ý.
- Tài xế khiếu nại điểm an toàn hoặc khóa tài khoản sai ở đâu, ai xem lại: Gửi khiếu nại qua app hoặc đến văn phòng CaseCo; Trưởng vận hành tài xế có trách nhiệm xem xét lại trong 5 ngày làm việc với sự phối hợp của nhóm sản phẩm.
- Thời hạn lưu ảnh, vector, GPS và việc khi hết hạn: Ảnh khuôn mặt xóa trong 24 giờ sau khi có kết quả xác thực; vector khuôn mặt lưu tối đa 90 ngày kể từ ca làm việc cuối; GPS và cảm biến lưu tối đa 2 năm; hết hạn thì xóa tự động và gửi xác nhận xóa cho tài xế yêu cầu.
- Tài xế rút đồng ý hoặc phản đối ở đâu, CaseCo phải phản hồi và thực hiện trong bao lâu, và việc phải báo tới FaceCheck: Tài xế rút đồng ý qua mục Cài đặt trong app; CaseCo phản hồi trong 2 ngày làm việc và thực hiện trong 15 ngày (Nghị định 356/2025, Điều 5); sau khi nhận được yêu cầu rút đồng ý, CaseCo phải thông báo ngay cho FaceCheck để dừng xử lý và xóa dữ liệu tài xế đó.
- Nếu ảnh, vector hoặc GPS bị lộ: báo tài xế trong 72 giờ kể từ khi phát hiện vi phạm (Nghị định 356/2025, Điều 29); báo lên cơ quan chuyên trách của Bộ Công an theo Mẫu số 11 trong 72 giờ; lưu hồ sơ vi phạm tối thiểu 5 năm; FaceCheck có nghĩa vụ hợp đồng thông báo cho CaseCo ngay khi phát hiện sự cố tại phía họ.

## 6 · Kết luận

**Kết luận:** CHAP_NHAN_CO_DIEU_KIEN

<!-- Một trong: CHAP_NHAN · CHAP_NHAN_CO_DIEU_KIEN · DUNG -->

- Điều kiện kèm theo (nếu có): (1) Bỏ điều khoản FaceCheck dùng ảnh để huấn luyện mô hình. (2) Chỉ gửi anh_cccd sang FaceCheck lần đầu, không gửi lại mỗi ca. (3) Tắt SDK thu danh bạ và danh sách ứng dụng. (4) Nộp báo cáo Mẫu 09 lên A05 trước khi ra mắt. (5) SafeScore chỉ ghi GPS khi chuyến đang diễn ra.
- Rủi ro còn lại cao nhất và vì sao chấp nhận được hoặc không: Rủi ro R1 (ảnh bị lộ từ FaceCheck, điểm 3 sau biện pháp). Chấp nhận có điều kiện vì hợp đồng xử lý đã quy định xóa trong 24 giờ và kiểm tra tuân thủ hằng quý; rủi ro không thể về 0 vì dữ liệu phải rời hạ tầng CaseCo để xác thực.
- Người ký (owner nghiệp vụ): Trưởng vận hành tài xế · Nhân sự bảo vệ dữ liệu: Trưởng pháp chế dữ liệu · Ngày: 2026-12-07
