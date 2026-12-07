# DPIA · FaceCheck và SafeScore · Nhóm MRX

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

- Quét mặt mỗi ca có cần không, hay mỗi tuần, hay chỉ khi có dấu hiệu bất thường? Vì sao: Mục đích P1 là chặn người khác lái thay ngay lúc nhận chuyến, nên quét mỗi tuần không chặn được. Nhưng quét mỗi ca và gửi ảnh sang Singapore không phải cách ít xâm phạm nhất. Nhóm so ba cách: (1) so khớp ngay trên điện thoại hoặc trên máy chủ tại Việt Nam với mẫu đã tạo lúc tuyển: ảnh không ra nước ngoài, không cần gửi lại CCCD; (2) quét ngẫu nhiên hoặc khi có dấu hiệu bất thường (đổi máy, đăng nhập vị trí lạ, khách phản ánh sai người): ít lần quét hơn nhưng bỏ lọt người mượn không có dấu hiệu; (3) giữ quét mỗi ca nhưng xóa ảnh ngay khi có kết quả. Nhóm đề xuất (1) kết hợp (3); nếu chưa làm được (1) thì giữ FaceCheck kèm các điều kiện ở mục 6. Không khớp 2 lần không tự khóa tài khoản: chuyển người xem lại.
- Có cần gửi `anh_cccd` sang nhà cung cấp không, hay chỉ lần đầu: Chỉ lần đầu, để tạo mẫu so khớp. Các lần sau chỉ gửi ảnh mặt đầu ca. Sau khi tạo mẫu, yêu cầu FaceCheck xóa ảnh CCCD và xác nhận bằng văn bản.
- GPS mỗi giây kể cả lúc không chở khách có cần không: Không. P3 chỉ cần dữ liệu lúc tài xế đang làm việc: đang bật nhận chuyến, đi đón và chở khách (lái nguy hiểm khi đi đón vẫn là rủi ro cho người đi đường, nên không chỉ giới hạn lúc có khách). Khi tài xế tắt nhận chuyến hoặc app chỉ mở mà không làm việc thì dừng ghi. Cách ít xâm phạm hơn nữa: tính sự kiện phanh gấp, tăng tốc gấp, quá tốc độ ngay trên điện thoại từ `gia_toc` 50 lần/giây, chỉ gửi về số sự kiện và vị trí của sự kiện thay vì toàn bộ vệt GPS.
- Những trường máy báo "thu thừa", nhóm xử lý thế nào: `danh_ba_dien_thoai` và `danh_sach_ung_dung` do SDK phân tích bên thứ ba thu (bật mặc định), không mục đích P1–P7 nào cần, và danh bạ còn chứa dữ liệu của người thứ ba. Tắt hai tính năng này trong cấu hình SDK trước khi ra mắt, xóa dữ liệu đã thu, và yêu cầu nhà cung cấp SDK xác nhận đã xóa (rủi ro R4).
- Điều khoản "nhà cung cấp dùng ảnh để cải thiện mô hình": Không chấp nhận. Đây là mục đích riêng của FaceCheck (P7, `KHONG_CO`): không thuộc trường hợp nào của Điều 19, và tài xế không thể đồng ý tự nguyện vì không quét thì không nhận được chuyến. "Ảnh đã ẩn danh hóa" vẫn là ảnh khuôn mặt, nhận ra được người. Hợp đồng xử lý dữ liệu phải cấm FaceCheck dùng ảnh, vector cho mục đích riêng; nếu FaceCheck không đồng ý thì không dùng nhà cung cấp này.

## 4 · Chuyển ra nước ngoài

- Các chặng ra nước ngoài nhóm tìm được: (1) `kho_tai_xe → facecheck_api` (Singapore): ảnh mặt mỗi đầu ca và ảnh CCCD. (2) `kho_tai_xe → sao_luu_dam_may` (vùng Singapore): sao lưu hằng đêm ảnh, vector, GPS, tốc độ, gia tốc, điểm an toàn. (3) Chưa rõ: SDK phân tích bên thứ ba (`app_tai_xe → sdk_phan_tich`) không ghi nơi lưu; theo handout, chưa rõ thì coi là ra nước ngoài cho đến khi nhà cung cấp SDK xác nhận (đã báo @aialphaproduct sửa `luong-du-lieu.csv` ở issue #3).
- Hồ sơ cần lập, gửi ai, hạn bao lâu: Hồ sơ đánh giá tác động chuyển dữ liệu cá nhân ra nước ngoài: báo cáo Mẫu số 09, nộp kèm Mẫu 01a/01b (Nghị định 356/2025, Điều 18) và hợp đồng xử lý dữ liệu với FaceCheck và nhà cung cấp đám mây; gửi cơ quan chuyên trách của Bộ Công an (A05) trong 60 ngày kể từ ngày đầu tiên chuyển (Luật 91/2025, Điều 20). Nếu chọn so khớp tại Việt Nam (mục 3) thì chặng (1) không còn; sao lưu có thể chuyển sang vùng Việt Nam để bỏ chặng (2).

## 5 · Quyền của tài xế

- Tài xế được biết những gì trước khi bật tính năng: Từng mục đích P1–P6 và cơ sở của nó; FaceCheck Pte. Ltd. nhận ảnh mặt và CCCD, xử lý tại Singapore; sao lưu ở Singapore; GPS chỉ ghi khi đang làm việc; điểm an toàn được tính thế nào và ảnh hưởng tới xếp chuyến, thưởng, kỷ luật ra sao; thời hạn lưu từng loại dữ liệu; cách xem, sửa, phản đối, yêu cầu người xem lại quyết định tự động, và khiếu nại.
- Tài xế khiếu nại điểm an toàn hoặc khóa tài khoản sai ở đâu, ai xem lại: Qua mục Hỗ trợ trong app hoặc tại văn phòng; Trưởng vận hành tài xế chịu trách nhiệm cho người xem lại (không phải mô hình) và trả lời trong 5 ngày làm việc. Trong lúc xem lại, không giảm mức ưu tiên và không kỷ luật dựa trên điểm đang bị khiếu nại; tài khoản bị khóa vì không khớp được mở tạm sau khi xác minh trực tiếp.
- Thời hạn lưu ảnh, vector, GPS và việc khi hết hạn: Ảnh khuôn mặt xóa ngay khi có kết quả khớp (tối đa 24 giờ); vector và kết quả khớp lưu đến 90 ngày kể từ ca làm việc cuối (đủ thời gian khiếu nại); vệt GPS, tốc độ, gia tốc thô xóa sau khi tính điểm tuần và hết thời hạn khiếu nại điểm (90 ngày), chỉ giữ điểm tuần; ảnh CCCD tại FaceCheck xóa sau khi tạo mẫu. Hết hạn thì xóa tự động, gồm cả bản sao lưu. Thời hạn 90 ngày là đề xuất của nhóm, cần owner nghiệp vụ duyệt.
- Tài xế rút đồng ý hoặc phản đối ở đâu, CaseCo phải phản hồi và thực hiện trong bao lâu, và việc phải báo tới FaceCheck: Các mục đích không dựa vào đồng ý (P1–P6 dựa vào thỏa thuận), nên quyền chính của tài xế là phản đối hoặc yêu cầu hạn chế xử lý, xem và sửa dữ liệu. Gửi qua mục Cài đặt quyền riêng tư trong app. CaseCo phản hồi trong 2 ngày làm việc; thực hiện phản đối, hạn chế trong 15 ngày, 20 ngày nếu cần bên ngoài như FaceCheck; xem, sửa trong 10 ngày, 15 ngày nếu có bên ngoài (Nghị định 356/2025, Điều 5). CaseCo báo ngay cho FaceCheck để dừng xử lý và xóa dữ liệu của tài xế đó, và yêu cầu FaceCheck xác nhận.
- Nếu ảnh, vector hoặc GPS bị lộ: Báo tài xế bị ảnh hưởng trong 72 giờ kể từ khi phát hiện (Nghị định 356/2025, Điều 29 khoản 1 điểm a); thông báo cơ quan chuyên trách của Bộ Công an (A05) theo Mẫu 08 (Điều 28); lưu hồ sơ vi phạm ít nhất 5 năm sau khi khắc phục (Điều 29 khoản 1 điểm c). Hợp đồng buộc FaceCheck và nhà cung cấp đám mây báo CaseCo ngay khi phát hiện, để CaseCo kịp hạn 72 giờ.

## 6 · Kết luận

**Kết luận:** CHAP_NHAN_CO_DIEU_KIEN

<!-- Một trong: CHAP_NHAN · CHAP_NHAN_CO_DIEU_KIEN · DUNG -->

- Phần không được làm: P7 (FaceCheck dùng ảnh tài xế để cải thiện mô hình) **dừng**, vì không có cơ sở pháp lý (`KHONG_CO`). Phần SafeScore → mức ưu tiên xếp chuyến (P4) và kỷ luật (P6) **chưa được bật** cho tới khi đạt điều kiện (5). FaceCheck (P1, P2) và tính điểm, xét thưởng (P3, P5) được làm khi đạt các điều kiện dưới đây.
- Điều kiện kèm theo (ai, làm gì, hạn). Ngày là đề xuất của nhóm, owner chốt khi ký:
  1. Trưởng vận hành tài xế: sửa hợp đồng xử lý dữ liệu với FaceCheck: bỏ điều khoản dùng ảnh để cải thiện mô hình; xóa ảnh đầu vào ngay khi trả kết quả (thay cho lưu 90 ngày); xóa ảnh CCCD sau khi tạo mẫu; báo sự cố cho CaseCo trong 24 giờ. **Trước khi bật FaceCheck cho tài xế.** FaceCheck không đồng ý thì không dùng nhà cung cấp này (R1, R7).
  2. Trưởng vận hành tài xế: chỉ gửi `anh_cccd` lần đầu để tạo mẫu; CaseCo xóa ảnh mặt trong 24 giờ, mã hóa vector với khóa giữ tại Việt Nam; bỏ khóa tài khoản tự động khi không khớp 2 lần, thay bằng xác minh thay thế trong 2 giờ. **Trước khi bật FaceCheck** (R1, R8).
  3. Trưởng vận hành tài xế: sao lưu đang chạy sang Singapore, nên xác định ngay ngày chuyển đầu tiên; ký hợp đồng với nhà cung cấp đám mây và bỏ ảnh, vector khỏi bản sao lưu ra nước ngoài **trước 31/12/2026**; nộp hồ sơ Mẫu 09 kèm Mẫu 01a/01b cho cả hai chặng Singapore **trong 60 ngày kể từ ngày chuyển đầu** (Luật 91/2025, Điều 20). Đã quá 60 ngày thì dừng sao lưu sang Singapore tới khi nộp xong (R2).
  4. Trưởng sản phẩm tài xế: tắt SDK thu danh bạ và danh sách ứng dụng ở bản app kế tiếp, **chậm nhất 21/12/2026**; có văn bản xác nhận nhà cung cấp SDK đã xóa dữ liệu đã thu và cho biết nơi lưu (R4).
  5. Trưởng sản phẩm tài xế: SafeScore chỉ ghi khi tài xế đang làm việc **từ bản app kế tiếp**; chạy thử 8 tuần chỉ để đo sai số, chưa gắn với xếp chuyến, thưởng, kỷ luật; chỉ gắn điểm với `muc_uu_tien` khi đã có kênh khiếu nại trả lời trong 5 ngày làm việc và người xem lại trước khi hạ ưu tiên. Kỷ luật không dựa riêng vào điểm (R3, R9).
  6. Trưởng sản phẩm tài xế: thông báo riêng cho tài xế theo mục 5 (mục đích, nơi xử lý, thời hạn lưu, kênh phản đối và khiếu nại). **Trước khi bật mỗi tính năng** (R5).
  7. Trưởng pháp chế dữ liệu: trả lời hai câu hỏi trong `lab-6.md`: Điều 19 khoản 1 điểm d có đủ cho dữ liệu sinh trắc không; FaceCheck có rơi vào hành vi nhận diện khuôn mặt tự động không có đồng ý (Nghị định 330/2026, Điều 71) không. **Trước khi bật FaceCheck.** Nếu câu trả lời là không đủ, DPIA phải làm lại phần FaceCheck.
- Rủi ro còn lại cao nhất và vì sao chấp nhận được hoặc không: **R3, điểm 4** (SafeScore hạ ưu tiên sai, tài xế mất thu nhập). Mô hình vẫn có thể chấm sai sau khi chạy thử. Chấp nhận được chỉ vì điểm không đổi ưu tiên khi chưa có người xem lại và tài xế khiếu nại được trong 5 ngày làm việc; nếu chạy thử cho thấy tỉ lệ sai cao thì không gắn điểm với xếp chuyến. Kế đến là **R1 và R2, điểm 3**: mức hại vẫn là 3 vì sinh trắc lộ ra thì không đổi được, và ảnh mặt vẫn phải sang Singapore để so khớp. Chấp nhận vì cửa sổ lưu ảnh giảm từ 90 ngày xuống ngay khi có kết quả và có hợp đồng, hồ sơ. Nhóm khuyến nghị chuyển sang so khớp tại Việt Nam (mục 3) để bỏ hẳn chặng này. Điều kiện 1, 2, 3 hoặc 7 không đạt thì kết luận cho FaceCheck chuyển thành `DUNG`.
- Người ký (owner nghiệp vụ): Trưởng vận hành tài xế (FaceCheck, sao lưu) và Trưởng sản phẩm tài xế (SafeScore) · Nhân sự bảo vệ dữ liệu: Trưởng pháp chế dữ liệu · Ngày: 2026-12-07
