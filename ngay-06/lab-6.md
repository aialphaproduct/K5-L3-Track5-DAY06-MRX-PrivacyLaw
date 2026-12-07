# Lab 6 · Ghi kết quả · Nhóm aialphaproduct

> Ghi đúng kết quả máy in ra.

## Chu trình 1 · Cơ sở pháp lý

- Việc nhóm cãi nhau lâu nhất (mã H7), và kết luận sau khi chữa: Dữ liệu đã được ẩn danh hóa (gộp theo quận, không còn định danh cá nhân) nên không còn là dữ liệu cá nhân theo Luật 91 — kết luận DUOC.
- Một việc cùng dữ liệu nhưng khác mục đích thì khác kết luận (nêu cặp mã): H1 (DUOC — dùng vị trí để ghép tài xế, trong thỏa thuận dịch vụ) và H5 (KHONG — bán vị trí/lịch sử cho bảo hiểm, không có cơ sở pháp lý).
- Màn hình đồng ý duy nhất hợp lệ là B; điều kiện hỏng của màn hình C là tự nguyện: bấm Để sau thì không nhận được chuyến nào, tài xế phụ thuộc kinh tế nên sự đồng ý không thực sự tự nguyện.

## Chu trình 2 · Yêu cầu của chủ thể

| Yêu cầu | Hạn thực hiện máy tính | Tình trạng máy in | Nhóm có đồng ý không |
|---|---|---|---|
| Y02 (xóa) | 05/12 (30 ngày) | phản hồi trễ 3 ngày | Không đồng ý — cần cải thiện quy trình phản hồi |
| Y05 (phản đối dùng để huấn luyện) | 12/12 (15 ngày) | phản hồi trễ 1 ngày; CHƯA XONG còn 4 ngày | Đồng ý — tài xế có quyền phản đối dùng dữ liệu để huấn luyện mô hình |
| Y06 (rút đồng ý tiếp thị) | 23/12 (20 ngày) | CHƯA PHẢN HỒI TRỄ; CHƯA XONG còn 15 ngày | Không đồng ý — vi phạm hạn 2 ngày làm việc phản hồi |
| Y08 (xóa) | 30/12 (30 ngày) | CHƯA XONG còn 22 ngày | Đồng ý — còn trong hạn |

- Bản sao mà lineage cho thấy nhưng bản đồ ban đầu không có: file_excel_doi_tac (nhân viên xuất Excel gửi đối tác bảo hiểm tháng 9/2026).
- Khách Y02 đòi xóa, hệ thống phải giữ lại: `app_dat_xe` (hóa đơn — Luật Kế toán 10 năm), `he_thong_ke_toan` (chứng từ — Luật Kế toán 10 năm), `ghi_am_tong_dai` (ghi âm — Nghị định 117/2020 tối thiểu 2 năm), `sao_luu` (bản sao lưu — yêu cầu phục hồi hệ thống). Các hệ thống này giữ vì nghĩa vụ pháp lý, không dùng cho mục đích khác.

## Chu trình 3 · k-ẩn danh

- Quy tắc khái quát cho bảng 12 dòng: tuổi theo khoảng 10 năm, quận giữ nguyên, giới tính giữ nguyên; k = 3, l = 1, bỏ 0 dòng (0%) — ĐẠT.
- Nhóm vẫn lộ dù đã 3-ẩn danh: nhóm (Quận 3, Nữ, 30–39) gồm 3 người cùng đến Bệnh viện Ung bướu — dù k = 3, một người quan sát ngoài biết giới tính, quận và nhóm tuổi có thể suy ra cả ba người đều đến cùng địa điểm y tế nhạy cảm (l = 1, thiếu l-đa dạng).
- (Mở rộng không làm trong lab)

## Lab 6 · DPIA

- Số chặng ra nước ngoài máy tìm được: 2 · số trường thu thừa: 2 (danh_ba_dien_thoai, danh_sach_ung_dung từ SDK)
- Rủi ro còn lại cao nhất sau biện pháp: 3 (R1 ảnh lộ từ FaceCheck và R3 điểm sai khóa tài khoản) · kết luận trong `dpia.md`: CHAP_NHAN_CO_DIEU_KIEN
- Câu hỏi nhóm muốn gửi Pháp chế: Nếu FaceCheck từ chối bỏ điều khoản dùng ảnh để huấn luyện mô hình, CaseCo có phải ngừng sử dụng dịch vụ này không, hay có thể dùng điều khoản nào khác để hạn chế mục đích xử lý?

**Kết luận:** Bài Lab 6 hoàn thành; DPIA kết luận CHAP_NHAN_CO_DIEU_KIEN với 5 điều kiện phải đáp ứng trước khi ra mắt tính năng.
