# Lab 6 · Ghi kết quả · Nhóm MRX

> Ghi đúng kết quả máy in ra.

## Chu trình 1 · Cơ sở pháp lý

- **H7 (`DUOC` có điều kiện).** Số đếm theo quận nằm ngoài phạm vi dữ liệu cá nhân nếu đầu ra không còn giúp xác định một người. Cần kiểm tra ô có ít chuyến, khả năng liên kết với nguồn khác và suy ngược bằng cách so các lần công bố. Chu trình 3 cho thấy `k = 3` vẫn có thể lộ thuộc tính nhạy cảm khi `l = 1`. Nếu vẫn liên kết được với một cá nhân, dữ liệu vẫn là dữ liệu cá nhân. Script yêu cầu mã cho dòng `DUOC`, nên `THOA_THUAN` chỉ ghi căn cứ có điều kiện cho khâu xử lý dữ liệu nguồn, nếu khâu đó cần thiết để thực hiện thỏa thuận đặt chuyến.
- **H1 và H2.** Điểm đón và điểm trả được dùng để thực hiện chuyến đã đặt ở H1 (`DUOC`). Dùng các điểm đó từ lịch sử chuyến để chọn ưu đãi SMS ở H2 (`KHONG`) cần đồng ý riêng. Màn hình A có nhắc chung đến tiếp thị nhưng gộp nhiều mục đích. Màn hình B nêu rõ mục đích SMS dựa trên lịch sử chuyến và khách trong H2 chưa bật ô đó.
- **Màn hình B là màn hình duy nhất đạt cả năm điều kiện.** A gộp mục đích và thiếu lựa chọn tự nguyện, thông tin cụ thể, hành động đồng ý rõ và cách rút. C không tự nguyện vì tài xế mất toàn bộ chuyến nếu chọn “Để sau”. D thiếu thông tin về bên nhận, dùng ô bật sẵn và yêu cầu gửi email để rút.
- **Câu hỏi cho Pháp chế.** Với H7, cần bằng chứng kiểm thử nào về ô ít chuyến, liên kết với nguồn khác và sai phân giữa các lần công bố để xác nhận bảng đếm theo quận đã được khử nhận dạng theo Điều 2?
- **Nguồn và phần AI hỗ trợ.** Trợ lý AI hỗ trợ rà soát và diễn đạt các kết luận H1–H8, A–D và vai trò bên nhận ở mục 1–2 của Capstone DPIA. Nhóm cần đối chiếu các kết luận với slide và văn bản gốc trước khi nộp. [Luật 91/2025/QH15, Điều 2, 3, 7, 9, 10, 17 và 19](https://congbao.chinhphu.vn/van-ban/luat-so-91-2025-qh15-45578/57730.htm) · [Nghị định 356/2025/NĐ-CP, Điều 5 và 6](https://vanban.chinhphu.vn/?docid=216387&pageid=27160) · [Handout 16](../docs/handouts/16-huong-dan-lab-6.md) · [Màn hình A–D](../du-lieu/man-hinh-dong-y.md)

## Chu trình 2 · Yêu cầu của chủ thể

| Yêu cầu | Hạn thực hiện máy tính | Tình trạng máy in | Nhóm có đồng ý không |
|---|---|---|---|
| Y02 (xóa) | 05/12 (30 ngày) | phản hồi trễ 3 ngày | Không đồng ý — cần cải thiện quy trình phản hồi |
| Y05 (phản đối dùng để huấn luyện) | 12/12 (15 ngày) | phản hồi trễ 1 ngày; CHƯA XONG còn 4 ngày | Đồng ý — tài xế có quyền phản đối dùng dữ liệu để huấn luyện mô hình |
| Y06 (rút đồng ý tiếp thị) | 23/12 (20 ngày) | CHƯA PHẢN HỒI TRỄ; CHƯA XONG còn 15 ngày | Không đồng ý — vi phạm hạn 2 ngày làm việc phản hồi |
| Y08 (xóa) | 30/12 (30 ngày) | CHƯA XONG còn 22 ngày | Đồng ý — còn trong hạn |

- Bản sao mà lineage cho thấy nhưng bản đồ ban đầu không có: file_excel_doi_tac (nhân viên xuất Excel gửi đối tác bảo hiểm tháng 9/2026).
- Khách Y02 đòi xóa, hệ thống phải giữ lại: `app_dat_xe` (hóa đơn — Luật Kế toán 10 năm), `he_thong_ke_toan` (chứng từ — Luật Kế toán 10 năm), `ghi_am_tong_dai` (ghi âm) và `sao_luu` (bản sao lưu): nhóm chưa xác nhận được căn cứ luật, nên ghi thành câu hỏi cho Pháp chế trong `ban-do-muc-dich.csv` thay vì trích dẫn chưa kiểm được; chỉ phần do luật buộc mới được giữ, phần còn lại phải xóa. Các hệ thống được giữ chỉ dùng cho nghĩa vụ pháp lý, không dùng cho mục đích khác.

## Chu trình 3 · k-ẩn danh

- Quy tắc khái quát cho bảng 12 dòng: tuổi theo khoảng 10 năm, quận giữ nguyên, giới tính giữ nguyên; k = 3, l = 1, bỏ 0 dòng (0%) — ĐẠT.
- Nhóm vẫn lộ dù đã 3-ẩn danh: nhóm (Quận 3, Nữ, 30–39) gồm 3 người cùng đến Bệnh viện Ung bướu — dù k = 3, một người quan sát ngoài biết giới tính, quận và nhóm tuổi có thể suy ra cả ba người đều đến cùng địa điểm y tế nhạy cảm (l = 1, thiếu l-đa dạng).
- **Vì sao giữ quy tắc này (rà soát #4).** Nhóm thử thêm bốn quy tắc trên bảng 12 dòng: (B) quận thành vùng, (C) bỏ giới tính, (D) bỏ tuổi — cả ba vẫn ra đúng 4 nhóm gồm cùng những người như cũ, k = 3, l = 1, vì trong bảng này nhóm tuổi, quận và giới tính đi cùng nhau, khái quát một cột không gộp được nhóm nào. (E) vùng + bỏ giới tính đạt k = 6, l = 3, nhưng nhóm 30–39 · Trung tâm vẫn có 3/6 người đến Bệnh viện Ung bướu (biết người đó thuộc nhóm là biết 50% khả năng đến bệnh viện này), và bảng mất hết thông tin quận, giới tính. l-đa dạng chỉ đếm số giá trị khác nhau, không đếm tỷ lệ. Vì vậy nhóm giữ quy tắc hiện tại (đạt mục tiêu k ≥ 3, giữ nhiều thông tin nhất) và ghi rõ rủi ro còn lại.
- **Trước khi công bố bảng này:** không công bố điểm đến y tế ở dạng chi tiết (gộp thành loại điểm đến hoặc ẩn ô của nhóm 30–39 · Quận 3 · Nữ). k-ẩn danh không chống được nhóm đồng nhất giá trị nhạy cảm, phân bố lệch, kiến thức nền của người tấn công và việc ghép với các lần công bố khác.
- **Nguồn và phần AI hỗ trợ (chu trình 3).** Trợ lý AI chạy so sánh năm quy tắc trên bản sao tạm và viết đoạn giải thích trên; @thanhnt-da kiểm lại trước khi đóng #4, đối chiếu với `ket-qua/cong-bo-12.csv` và `scripts/kiem_an_danh.py` (dòng 77–78: cách tính k và l).
- (Mở rộng không làm trong lab)

## Lab 6 · DPIA

- Số chặng ra nước ngoài máy tìm được: 3 (FaceCheck, sao lưu Singapore, và SDK phân tích vì chưa rõ nơi lưu nên coi là ra nước ngoài) · số trường thu thừa: 2 (danh_ba_dien_thoai, danh_sach_ung_dung từ SDK)
- Rủi ro còn lại cao nhất sau biện pháp: 4 (R3 SafeScore hạ ưu tiên xếp chuyến sai) · kết luận trong `dpia.md`: CHAP_NHAN_CO_DIEU_KIEN (P7 dừng; SafeScore → xếp chuyến và kỷ luật chưa bật tới khi chạy thử xong)
- Câu hỏi nhóm muốn gửi Pháp chế: Nếu FaceCheck từ chối bỏ điều khoản dùng ảnh để huấn luyện mô hình, CaseCo có phải ngừng sử dụng dịch vụ này không, hay có thể dùng điều khoản nào khác để hạn chế mục đích xử lý?
- **Rà soát bước 2–3 (#4).** Tách 7 mục đích: thêm P6 kỷ luật (tách khỏi P5 thưởng) và P7 FaceCheck dùng ảnh cải thiện mô hình (`KHONG_CO`, từ chối). Hai mục đích không nằm trong lý do làm tính năng: P4 hạ ưu tiên xếp chuyến và P6 kỷ luật; P7 chỉ nhắc qua một câu trong điều khoản nhà cung cấp. Không mục đích nào dựa vào đồng ý của tài xế. Mục 3 thêm cách ít xâm phạm hơn: so khớp tại Việt Nam, quét theo dấu hiệu bất thường, xóa ảnh ngay; GPS chỉ khi đang làm việc và tính sự kiện trên điện thoại. Mục 4 thêm SDK chưa rõ nơi lưu, coi là ra nước ngoài.
- **Câu hỏi thêm cho Pháp chế (#4).** Điều 19 khoản 1 điểm d (thực hiện thỏa thuận) có đủ làm cơ sở cho xử lý ảnh khuôn mặt, ảnh CCCD (dữ liệu nhạy cảm) để xác thực tài xế không, hay cần điều kiện riêng cho dữ liệu sinh trắc?
- **Nguồn và phần AI hỗ trợ (bước 2–3, Charter).** Trợ lý AI viết lại `muc-dich.csv`, mục 3–5 của `dpia.md` và ba dòng trong mục Ngày 6 của Charter; @thanhnt-da kiểm lại trước khi đóng #4. Căn cứ đối chiếu: mã `THOA_THUAN` = Điều 19.1.d theo `scripts/_chung.py`; hạn 72 giờ, Mẫu 08 theo Handout 16 mục "Khi dữ liệu sinh trắc bị lộ"; hạn yêu cầu theo Nghị định 356/2025, Điều 5 như `scripts/kiem_yeu_cau.py`.

- **Rà soát bước 4–6 (#5).** `rui-ro.csv` từ 6 lên 9 rủi ro, đủ 8 loại. Sửa R3: theo đặc tả, khóa tài khoản tự động đến từ quét mặt không khớp 2 lần (nay là R8, `SAI_SOT`), còn điểm an toàn làm giảm mức ưu tiên xếp chuyến (R3, `QUYET_DINH_TU_DONG`). Thêm R7 `SAI_MUC_DICH` (P7 và việc xem GPS thô) và R9 `THU_THUA` (GPS ngoài giờ làm). R2 nâng khả năng lên 3 vì sao lưu sang Singapore đang chạy. Bỏ owner "Trưởng kỹ sư mobile" (gần custodian), thay bằng Trưởng sản phẩm tài xế. R6 sửa thời hạn cho khớp mục 5 (ảnh 24 giờ, vector và GPS thô 90 ngày). Mỗi biện pháp ghi điều nó không chống được; không rủi ro sinh trắc nào hạ mức hại dưới 3. Mục 6: 7 điều kiện có owner và hạn, nêu P7 dừng, và khi nào kết luận chuyển thành `DUNG`.
- **Câu hỏi thêm cho Pháp chế (#5).** FaceCheck quét mặt tài xế mỗi ca mà không dựa vào đồng ý có rơi vào hành vi "nhận diện khuôn mặt tự động để lập hồ sơ, không có đồng ý" (Nghị định 330/2026, Điều 71) không, khi cơ sở là Điều 19 khoản 1 điểm d?
- **Nguồn và phần AI hỗ trợ (bước 4–6, capstone mục 5–6).** Trợ lý AI (Claude) viết lại `rui-ro.csv`, mục 6 của `dpia.md` và mục 5–6 của `capstone/dpia-nhap.md`; @dungtran16042003-afk kiểm lại trước khi đóng #5. Căn cứ đối chiếu: đặc tả `du-lieu/mo-ta-tinh-nang.md` (khóa sau 2 lần không khớp, FaceCheck lưu ảnh 90 ngày, sao lưu Singapore, GPS cả khi không chở khách); Handout 16 (loại rủi ro, khung phạt Nghị định 330/2026, hạn 72 giờ); hồ sơ Mẫu 09 và hạn 60 ngày theo `scripts/kiem_dpia.py` (Nghị định 356/2025, Điều 18; Luật 91/2025, Điều 20). Ngày trong điều kiện mục 6 là đề xuất của nhóm, không phải hạn luật.

**Kết luận:** Bài Lab 6 hoàn thành; DPIA kết luận CHAP_NHAN_CO_DIEU_KIEN với 7 điều kiện có owner và hạn; P7 dừng; SafeScore chỉ gắn với xếp chuyến sau 8 tuần chạy thử.
