# Charter quản trị dữ liệu CaseCo · v0 · Nhóm MRX

> Charter này lớn dần qua 13 ngày. Chép các mục đã nộp ở Checkpoint 1 (Ngày 2–5) từ fork Ngày 5, kể cả phần sửa theo phản hồi. Ngày 6 điền mục "Bảo vệ dữ liệu cá nhân". Các mục khác để nguyên dòng "Điền ở Ngày …".

## Phạm vi và mục tiêu

Điền ở Ngày 12.

## Vai trò

Điền ở Ngày 5: chép bảng RACI nhóm làm ở Ngày 2 vào đây (bắt buộc cho Checkpoint 1). Ngày 12 rà lại.

## Glossary & catalog

- Ai sở hữu chương trình catalog (chức danh): …
- Baseline độ phủ "đủ cả ba" (owner, mô tả đã duyệt, dữ liệu cá nhân) trên các dòng catalog, ngày đo (lấy từ `python3 -m labkit`): …
- Mục tiêu sau 90 ngày (số, hạn và một chỉ số chất lượng đi kèm): …
- Quy tắc mô tả do AI viết: …
- Luồng duyệt thuật ngữ (ai đề xuất, ai duyệt, trạng thái nào): …
- Nhịp rà lại catalog và glossary: …
- Chỉ số này có thể bị "làm đẹp" thế nào, và nhóm chặn bằng cách nào: …

## Lineage và chất lượng dữ liệu

Điền ở Ngày 4 (chép từ fork Ngày 4).

> Thay dòng "Điền ở Ngày 4." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Owner chương trình chất lượng dữ liệu (chức danh): <một chức danh, không phải đơn vị hay Data Engineering>
> - CDE trọng yếu và số quy tắc của mỗi CDE: <từ capstone/chat-luong/quy-tac-cde.md>
> - Mức sự cố 1/2/3 và SLA khoanh vùng: <từ capstone/chat-luong/sla.csv>
> - Quy tắc nào chặn pipeline, quy tắc nào chỉ cảnh báo, và vì sao: <...>
> - Lineage cột và thay đổi nguồn nguy hiểm nhất: <link capstone/chat-luong/lineage-cot.md>
> - Hợp đồng với bên cung cấp: số ngày báo trước khi đổi kiểu hoặc đơn vị: <...>
> - Chi phí một lỗi theo quy tắc 1-10-100 (phòng ngừa, sửa, để lọt): <một ví dụ của CaseCo>
> - Kết quả do trợ lý AI nháp được duyệt thế nào (skill caseco-dq-rule, caseco-dq-incident): <...>
> - Nhịp rà quy tắc và ngưỡng: <...>

## Phân loại, truy cập và vòng đời

Điền ở Ngày 5.

> Thay dòng "Điền ở Ngày 5." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Bốn lớp dữ liệu của CaseCo và quy tắc xử lý tối thiểu của mỗi lớp (lưu, truyền, chia sẻ, dán vào công cụ AI): <...>
> - Cách lớp nội bộ khớp với phân loại pháp lý (dữ liệu cá nhân cơ bản, nhạy cảm; dữ liệu quan trọng, cốt lõi): <...>
> - Ai duyệt phân loại một trường mới, và trong bao lâu: <...>
> - Mô hình truy cập (RBAC, ABAC hay kết hợp) và một ví dụ điều kiện ABAC: <link ngay-05/ma-tran-truy-cap.csv>
> - Ai duyệt cấp quyền vào dữ liệu Hạn chế, và nhịp rà quyền: <...>
> - Kỹ thuật bảo vệ cho từng lớp khi lưu, khi hiển thị, khi đưa sang phân tích: <...>
> - Khóa token và khóa mã hóa do ai giữ, ở đâu: <...>
> - Lịch lưu giữ, người ký lệnh xóa, cách lưu bằng chứng xóa, và ai được đặt hoặc gỡ lệnh giữ pháp lý: <link ngay-05/lich-luu-giu.csv>
> - Một câu hỏi về căn cứ pháp lý đã gửi Pháp chế và đang chờ trả lời: <...>

## Bảo vệ dữ liệu cá nhân

- Cơ sở pháp lý cho ba hoạt động xử lý chính của CaseCo, theo Luật 91/2025: (1) Dùng vị trí và lịch sử chuyến để vận hành dịch vụ đặt xe — Điều 19.1.d (thực hiện thỏa thuận với khách hàng). (2) Gửi SMS khuyến mãi — Điều 9 (cần đồng ý riêng từng mục đích, ô chưa tick sẵn). (3) Cung cấp dữ liệu cho cơ quan điều tra theo văn bản yêu cầu — Điều 19.1.b (phòng chống tội phạm).
- Cách xin, lưu bằng chứng và cho rút lại sự đồng ý: Xin đồng ý theo từng mục đích qua ô chưa tick sẵn trong app (màn hình B là mẫu hợp lệ duy nhất); lưu bằng chứng gồm thời điểm tick và phiên bản nội dung đồng ý; rút lại bằng cách tắt ô trong app, ngừng xử lý trong ngày; không dùng "tiếp tục sử dụng app" hay ô bật sẵn thay cho đồng ý.
- Quy trình yêu cầu của chủ thể: Nhận qua app, email hoặc tổng đài; xác minh danh tính qua OTP trước khi xử lý; owner Trưởng bảo mật dữ liệu chịu hạn phản hồi 2 ngày làm việc; thực hiện trong 10–20 ngày tùy loại yêu cầu (Nghị định 356/2025 Điều 5); xem chi tiết ngay-06/ban-do-muc-dich.csv.
- Danh sách các chặng chuyển dữ liệu ra nước ngoài: (1) kho_tai_xe → FaceCheck Pte. Ltd. (Singapore): ảnh khuôn mặt và CCCD — hồ sơ Mẫu 09 đang lập, chưa nộp. (2) kho_tai_xe → sao_luu_dam_may (vùng Singapore): toàn bộ dữ liệu tài xế — hồ sơ Mẫu 09 đang lập, chưa nộp. (3) SDK phân tích bên thứ ba: chưa rõ nơi lưu, coi là ra nước ngoài cho tới khi nhà cung cấp xác nhận. Hạn nộp: 60 ngày kể từ ngày đầu tiên chuyển (Luật 91/2025, Điều 20).
- DPIA đã làm cho FaceCheck và SafeScore: kết luận CHAP_NHAN_CO_DIEU_KIEN; 7 mục đích tách riêng (muc-dich.csv), trong đó việc FaceCheck dùng ảnh tài xế để cải thiện mô hình không có cơ sở pháp lý nên bị từ chối; 7 điều kiện có owner và hạn, SafeScore chỉ gắn với xếp chuyến sau 8 tuần chạy thử; rủi ro còn lại cao nhất điểm 4 (R3: SafeScore hạ ưu tiên xếp chuyến sai), kế đến R1, R2 điểm 3 (sinh trắc lộ không đổi được, ảnh vẫn sang Singapore để so khớp); người ký Trưởng vận hành tài xế (FaceCheck, sao lưu) và Trưởng sản phẩm tài xế (SafeScore), nhân sự bảo vệ dữ liệu Trưởng pháp chế dữ liệu; xem ngay-06/dpia.md mục 6 và ngay-06/rui-ro.csv.
- Kỹ thuật tăng cường quyền riêng tư cho dữ liệu chia sẻ và công bố: k-ẩn danh k ≥ 3 cho bảng công bố chuyến đi; nhóm tuổi theo khoảng 10 năm; không chia sẻ dữ liệu chi tiết từng người khi số người trong nhóm < 3; xem ngay-06/khai-quat.json. k-ẩn danh chưa đủ: bảng 12 dòng còn l = 1 (một nhóm cùng đến bệnh viện), nên trước khi công bố phải kiểm cả l-đa dạng và không công bố điểm đến y tế chi tiết; dữ liệu công bố rộng rãi hoặc nhạy cảm hơn cần k cao hơn.
- Nhân sự bảo vệ dữ liệu cá nhân: Trưởng pháp chế dữ liệu (DPO) nhận mọi báo cáo vi phạm nội bộ; vi phạm phải báo tài xế trong 72 giờ và báo A05 (Bộ Công an) theo Mẫu số 11 trong 72 giờ (Nghị định 356/2025 Điều 29).
