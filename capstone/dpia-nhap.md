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

| Rủi ro | Khả năng (1–3) | Mức hại (1–3) | Biện pháp | Owner | Điểm sau |
|---|---|---|---|---|---|
| Khách bị định giá bảo hiểm cao hơn hoặc bị từ chối vì lịch trình đi lại | 3 | 3 | Dừng ngay hoạt động chia sẻ; xóa file Excel đã gửi; yêu cầu công ty bảo hiểm xác nhận xóa | Trưởng pháp chế dữ liệu | 1 |
| Lịch sử chuyến (địa điểm y tế, thờ tự) lộ hành vi riêng tư | 3 | 3 | Dừng chia sẻ; kiểm tra không có bản sao khác | Trưởng pháp chế dữ liệu | 1 |
| Vi phạm Luật 91/2025 — CaseCo bị xử phạt | 3 | 3 | Báo cáo nội bộ ngay; tư vấn pháp lý; nếu cần báo A05 | Giám đốc pháp chế | 2 |

## 6 · Kết luận

- Kết luận (chấp nhận, chấp nhận có điều kiện, dừng): **Dừng** — không có cơ sở pháp lý; không thể tiếp tục dưới bất kỳ hình thức nào hiện tại.
- Soát chéo: owner Trưởng pháp chế dữ liệu khớp với nhân sự bảo vệ dữ liệu trong dpia.md; hoạt động này không có trong catalog và cần được đăng ký ngay.
- Người ký: Trưởng pháp chế dữ liệu · 2026-12-07
