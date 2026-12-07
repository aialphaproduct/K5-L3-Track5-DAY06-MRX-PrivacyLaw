# TEAM · Track 5 · Day 06

- **Tên nhóm** MRX
- **Lớp**
- **Nhóm đọc chéo DPIA của chúng tôi**

## Thành viên

Trên fork công khai, dùng tên GitHub và để trống họ tên, MSSV. Ghi phần việc ở Lab 6 và capstone Ngày 6 vào cột Phân công.

| STT | Tên GitHub | Họ và tên | MSSV | Phân công |
|---:|---|---|---|---|
| 1 | hann1holic| Lê Huy Anh| | Kiểm tra chu trình 1 (cơ sở pháp lý, đồng ý); capstone mục 1, 2 |
| 2 | aialphaproduct| Lưu Thanh Mỹ| | Bản nháp đầu toàn bộ Lab 6 và capstone; kiểm tra chu trình 2 (yêu cầu của chủ thể), DPIA bước 1 luồng dữ liệu, chạy `labkit` |
| 3 | thanhnt-da| Nguyễn Trường Thành| | Kiểm tra chu trình 3 (k-ẩn danh), DPIA bước 2 và 3 (mục đích, cần thiết); mục Ngày 6 của Charter |
| 4 | dungtran16042003-afk| Nguyễn Tấn Dũng| | Kiểm tra DPIA bước 4, 5, 6 (rủi ro, biện pháp, kết luận); capstone mục 5, 6 |


## Vai trong ba chu trình và Lab 6

Vai đổi sau mỗi chu trình: **Người gõ** (sửa file CSV, JSON, Markdown), **Người đọc** (đọc to đặc tả và yêu cầu, giữ giờ, đối chiếu luật trên slide), **Người chạy** (chạy script, ghi kết quả vào `ngay-06/lab-6.md`).

| Phần | Người gõ | Người đọc | Người chạy |
|---|---|---|---|
| Chu trình 1 · cơ sở pháp lý | hann1holic | aialphaproduct | thanhnt-da |
| Chu trình 2 · yêu cầu của chủ thể | aialphaproduct | thanhnt-da | dungtran16042003-afk |
| Chu trình 3 · k-ẩn danh | thanhnt-da | dungtran16042003-afk | hann1holic |
| Lab 6 | dungtran16042003-afk | hann1holic | aialphaproduct |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được.

### @hann1holic

- Việc đã làm: Rà soát cơ sở pháp lý của H1–H8 và bốn màn hình đồng ý A–D, chạy lại hai script Chu trình 1, rồi kiểm tra bên nhận và các thông tin còn thiếu trong luồng Excel gửi đối tác bảo hiểm ở mục 1–2 của Capstone DPIA.
- Điều học được: Mình hiểu thêm về bảo vệ dữ liệu cá nhân ở Việt Nam, đặc biệt là cơ sở pháp lý khi xử lý dữ liệu và điều kiện để sự đồng ý có hiệu lực. Mình cũng học được rằng gộp số chuyến theo quận chưa đủ để xác nhận dữ liệu đã được khử nhận dạng. Cần kiểm tra các ô có ít chuyến và khả năng liên kết với nguồn khác để biết số liệu còn giúp xác định cá nhân hay không.

### @thanhnt-da

- Việc đã làm: Rà soát issue #4: so sánh năm quy tắc khái quát cho bảng 12 dòng và giữ quy tắc tuổi theo khoảng 10 năm (k = 3, l = 1), ghi nhóm vẫn lộ; tách `muc-dich.csv` thành 7 mục đích (thêm kỷ luật P6 và việc FaceCheck dùng ảnh huấn luyện mô hình P7, không có cơ sở); viết lại mục 3–5 của `dpia.md` (cách ít xâm phạm hơn cho quét mặt và GPS, SDK chưa rõ nơi lưu, quyền và thời hạn của tài xế, lưu dữ liệu thô 90 ngày); cập nhật mục Ngày 6 của Charter. Có trợ lý AI hỗ trợ; mình kiểm lại từng phần trước khi đóng #4.
- Điều học được: k-ẩn danh chỉ bảo đảm mỗi người lẫn trong ít nhất k người, nhưng chưa đủ an toàn: nhóm 30–39 · Quận 3 · Nữ đạt k = 3 mà cả ba cùng đến Bệnh viện Ung bướu (l = 1), nên phải kiểm thêm l-đa dạng và không công bố điểm đến nhạy cảm. Mình cũng học được rằng tài xế không quét mặt thì không nhận được chuyến nên đồng ý không tự nguyện; mỗi mục đích phải có cơ sở riêng, và mục đích chỉ nhắc qua một câu như việc FaceCheck dùng ảnh huấn luyện mô hình vẫn phải tách ra và có thể không có cơ sở nào.
### @aialphaproduct

- Việc đã làm: Phụ trách issue #3: làm `ban-do-muc-dich.csv` cho 9 hệ thống và thêm bản sao `file_excel_doi_tac` mà lineage cho thấy (nhân viên xuất Excel gửi đối tác bảo hiểm); chạy `kiem_yeu_cau.py` và ghi hạn, tình trạng của Y02, Y05, Y06, Y08 cùng các hệ thống phải giữ khi khách Y02 đòi xóa trong `lab-6.md`; vẽ `luong-du-lieu.csv` 9 mũi tên với hai chặng ra Singapore (API FaceCheck, sao lưu hằng đêm); chạy `python3 -m labkit` và đẩy `ket-qua/dpia-tom-tat.md`. Ngoài ra làm bản nháp đầu (có trợ lý AI hỗ trợ) cho toàn bộ Lab 6 và capstone để nhóm chia nhau rà soát theo issue #2–#5, và làm slide demo `docs/lab/demo-ngay-6.html` với sơ đồ luồng SVG animated và ma trận rủi ro.
- Điều học được: Cùng một loại dữ liệu (vị trí) nhưng mục đích khác nhau (vận hành chuyến vs. bán cho bảo hiểm) dẫn đến cơ sở pháp lý hoàn toàn khác nhau; không có "một đồng ý bao phủ tất cả" trong Luật 91/2025. Thêm vào đó, khi bản đồ hệ thống thiếu một bản sao (file_excel_doi_tac) thì yêu cầu xóa sẽ bỏ sót bản sao đó — lineage không chỉ là công cụ kỹ thuật mà là điều kiện để thực hiện quyền của chủ thể dữ liệu đúng hạn.
### @dungtran16042003-afk

- Việc đã làm: Rà soát issue #5: viết lại `rui-ro.csv` từ 6 lên 9 rủi ro cho tài xế, đủ 8 loại; sửa R3 cho đúng đặc tả (khóa tài khoản đến từ quét mặt không khớp 2 lần, còn điểm an toàn làm giảm ưu tiên xếp chuyến); thêm rủi ro dùng sai mục đích, nhận diện sai, GPS ngoài giờ; đổi owner gần custodian sang chức danh nghiệp vụ. Viết lại mục 6 của `dpia.md` (7 điều kiện có owner và hạn, P7 dừng, khi nào chuyển thành `DUNG`) và mục 5–6 của capstone DPIA (rủi ro cho khách, điểm sau ghi thật, kết luận Dừng kèm việc khắc phục). Có trợ lý AI hỗ trợ; mình kiểm lại trước khi đóng #5.
- Điều học được: Biện pháp chỉ hạ được điểm rủi ro khi nó thật sự giảm khả năng hoặc mức hại. Với sinh trắc, lộ ra thì không đổi được khuôn mặt, nên hợp đồng hay mã hóa chỉ giảm khả năng, không giảm mức hại. Với dữ liệu đã gửi cho bên thứ ba, dừng chia sẻ không xóa được hậu quả đã xảy ra, nên rủi ro còn lại phải ghi thật, và đó chính là lý do kết luận "Dừng".
