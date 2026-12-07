# Capstone · Bản nháp DPIA · Nhóm MRX

> Tính năng được chọn: Chia sẻ lịch sử chuyến với đối tác bảo hiểm (phát hiện từ file_excel_doi_tac trong lineage).
> Dùng đúng sáu bước của Lab 6.

## 1 · Mô tả

- **Hoạt động được đánh giá.** CaseCo chia sẻ lịch sử chuyến của khách đặt xe với công ty bảo hiểm để định giá phí xe (H5). Lineage ghi nhận nhân viên CaseCo xuất Excel từ kho phân tích và gửi đối tác vào tháng 9/2026. Hoạt động có trong dữ liệu tình huống CaseCo và chưa có mục catalog được xác nhận trong hồ sơ nhóm. [Tình huống H5](../du-lieu/hoat-dong-xu-ly.csv) · [Lineage](../du-lieu/lineage.csv)
- **Các bên.** CaseCo kiểm soát việc xuất và gửi dữ liệu. Công ty bảo hiểm là bên thứ ba nhận dữ liệu từ CaseCo và quyết định việc định giá cho mục đích của mình. Hồ sơ tình huống chưa xác nhận bên xử lý theo hợp đồng cho luồng này.

## 2 · Luồng dữ liệu

| Từ | Tới | Trường | Việt Nam hay nước ngoài | Bên nhận |
|---|---|---|---|---|
| `kho_phan_tich` | `file_excel_doi_tac` | Trường nguồn: `khach_id`, `lich_su_chuyen`, `vi_tri`, `phan_khuc`. Cần kiểm tra cột nào đã xuất. | Kho nguồn ở VN. Chưa rõ vị trí lưu file sau khi xuất. | Nhân viên CaseCo (`CASECO`) |
| `file_excel_doi_tac` | `cong_ty_bao_hiem` | H5 nêu lịch sử chuyến. Bản nháp ghi `khach_id`, `lich_su_chuyen`, `vi_tri`. Cần xác minh các cột thực tế đã gửi, kể cả `phan_khuc`. | Chưa rõ nơi bên nhận lưu hoặc xử lý. | Công ty bảo hiểm (`BEN_THU_BA`) |

Danh mục hệ thống xác nhận vị trí và các trường của kho nguồn. Lineage xác nhận việc xuất và gửi file. Nhóm cần đối chiếu cấu hình xuất hoặc biên bản chuyển giao để xác nhận cột đã gửi và nơi lưu, xử lý của từng bản sao. [Danh mục hệ thống](../du-lieu/he-thong.csv) · [Lineage](../du-lieu/lineage.csv)

## 3 · Mục đích và cơ sở pháp lý

| Mục đích | Cơ sở (Điều 9 hay Điều 19) | Trường cần |
|---|---|---|
| Định giá phí bảo hiểm xe cho công ty đối tác | Không có (H5 đã kết luận KHONG trong Lab) | khach_id;lich_su_chuyen;vi_tri |

## 4 · Cần thiết

- Trường thu thập mà không mục đích nào cần: Toàn bộ trường trong file Excel vì không có cơ sở pháp lý cho mục đích này.
- Cách ít xâm phạm hơn đã cân nhắc: Nếu muốn hợp tác bảo hiểm, cần xin đồng ý riêng từng khách hoặc dùng dữ liệu tổng hợp không còn định danh cá nhân (k ≥ 3 cấp vùng-loại chuyến). Phương án hiện tại không thể tiếp tục.

## 5 · Rủi ro cho người có dữ liệu

Rủi ro ghi cho **khách có dữ liệu trong file**, không phải cho CaseCo. File đã gửi từ tháng 9/2026, nên biện pháp chỉ chặn được lần gửi sau; bản đã nằm ở công ty bảo hiểm thì CaseCo không kiểm soát được. Vì vậy điểm sau của hai rủi ro đầu không hạ xuống thấp.

| Rủi ro | Khả năng (1–3) | Mức hại (1–3) | Biện pháp | Owner | Điểm sau |
|---|---|---|---|---|---|
| Khách bị tăng phí hoặc bị từ chối bảo hiểm xe vì lịch sử chuyến đã gửi (loại `SAI_MUC_DICH`) | 3 | 3 | Dừng xuất và gửi ngay; gửi văn bản yêu cầu công ty bảo hiểm ngừng dùng, xóa mọi bản sao và xác nhận bằng văn bản; hỏi họ đã dùng dữ liệu cho hợp đồng nào chưa. Không chống được việc dữ liệu đã được dùng trước khi dừng | Giám đốc khối khách hàng | 2 × 3 = 6 |
| Hành trình (bệnh viện, nơi thờ tự, nhà riêng) lộ thói quen và tình trạng riêng của khách (loại `LO_LOT`) | 3 | 3 | Như trên; thêm: tìm và xóa mọi bản Excel nội bộ (hộp thư, máy cá nhân, ổ chia sẻ). Không chống được bản sao bên nhận đã chuyển tiếp | Giám đốc khối khách hàng | 2 × 3 = 6 |
| Khách không biết dữ liệu bị gửi đi nên không phản đối, không yêu cầu xóa được; yêu cầu xóa (như Y02) bỏ sót bản sao này (loại `KHONG_MINH_BACH`) | 3 | 2 | Thông báo cho từng khách có trong file: dữ liệu nào, gửi ai, khi nào, CaseCo đã làm gì; đưa `file_excel_doi_tac` và công ty bảo hiểm vào bản đồ mục đích để yêu cầu xóa đi tới | Trưởng pháp chế dữ liệu | 1 × 2 = 2 |
| Nhân viên lại xuất dữ liệu cá nhân ra Excel gửi bên ngoài (loại `SAI_MUC_DICH`) | 2 | 3 | Thu quyền xuất dữ liệu cá nhân từ `kho_phan_tich`; mọi chia sẻ ra ngoài phải qua duyệt mục đích và cơ sở trước; cảnh báo khi xuất file có cột định danh | Giám đốc khối khách hàng | 1 × 3 = 3 |

## 6 · Kết luận

- Kết luận (chấp nhận, chấp nhận có điều kiện, dừng): **Dừng.** Không có cơ sở pháp lý (H5 kết luận `KHONG`; không thuộc Điều 19, khách chưa đồng ý theo Điều 9). Rủi ro còn lại cao nhất vẫn là **6** vì dữ liệu đã rời CaseCo, nên không có điều kiện nào làm hoạt động này chấp nhận được ở dạng hiện tại.
- Việc phải làm sau khi dừng (ai, hạn đề xuất):
  1. Giám đốc khối khách hàng: dừng xuất, thu quyền xuất Excel từ `kho_phan_tich`. **Trong ngày ký.**
  2. Giám đốc khối khách hàng: gửi văn bản yêu cầu công ty bảo hiểm ngừng dùng và xóa, nhận xác nhận bằng văn bản. **Trong 5 ngày làm việc.**
  3. Trưởng pháp chế dữ liệu: xác định việc gửi file có phải vi phạm phải báo khách trong 72 giờ và báo cơ quan chuyên trách theo Mẫu 08 không (Nghị định 356/2025, Điều 28, 29; lịch sử chuyến có vị trí). Nếu có thì báo ngay vì đã quá hạn từ tháng 9/2026. **Trong 2 ngày làm việc.**
  4. Trưởng pháp chế dữ liệu: thông báo cho khách có trong file; đăng ký luồng này vào catalog và bản đồ mục đích. **Trong 10 ngày.**
- Muốn hợp tác bảo hiểm lại thì phải làm DPIA mới với một trong hai cách: xin đồng ý riêng, tự nguyện cho đúng mục đích này (ô chưa tick sẵn như màn hình B, từ chối không mất dịch vụ); hoặc chỉ gửi số liệu tổng hợp không còn xác định được người, đạt k-ẩn danh và kiểm thêm l-đa dạng như Chu trình 3.
- Soát chéo với Lab 6: cùng nhóm owner chức danh như `ngay-06/rui-ro.csv`; Trưởng pháp chế dữ liệu là nhân sự bảo vệ dữ liệu, không ký thay owner nghiệp vụ.
- Người ký (owner nghiệp vụ): Giám đốc khối khách hàng · Nhân sự bảo vệ dữ liệu: Trưởng pháp chế dữ liệu · 2026-12-07
