# Tóm tắt DPIA (máy sinh)

```mermaid
flowchart LR
    n0["app_tai_xe"] -->|"anh_khuon_mat, thoi_diem_quet ⚠"| n1["kho_tai_xe"]
    n1["kho_tai_xe"] ==>|"anh_khuon_mat, anh_cccd ⚠"| n2["facecheck_api"]
    n2["facecheck_api"] -->|"vector_khuon_mat, ket_qua_khop ⚠"| n1["kho_tai_xe"]
    n0["app_tai_xe"] -->|"toa_do_gps, toc_do, gia_toc ⚠"| n1["kho_tai_xe"]
    n1["kho_tai_xe"] -->|"toa_do_gps, toc_do, gia_toc ⚠"| n3["mo_hinh_safescore"]
    n3["mo_hinh_safescore"] -->|"diem_an_toan, muc_uu_tien"| n1["kho_tai_xe"]
    n1["kho_tai_xe"] ==>|"anh_khuon_mat, vector_khuon_mat, toa_do_gps, toc_do, gia_toc ⚠"| n4["sao_luu_dam_may"]
    n0["app_tai_xe"] ==>|"danh_ba_dien_thoai, danh_sach_ung_dung ⚠"| n5["sdk_phan_tich"]
    n1["kho_tai_xe"] -->|"diem_an_toan, thu_nhap_tuan"| n6["bo_phan_thuong"]
```

Mũi tên đậm: ra nước ngoài · ⚠: có dữ liệu nhạy cảm

- Dữ liệu nhạy cảm trong luồng: anh_cccd, anh_khuon_mat, danh_sach_ung_dung, toa_do_gps, vector_khuon_mat
- Ra nước ngoài: kho_tai_xe → facecheck_api (2 trường, nhạy cảm: anh_khuon_mat, anh_cccd)
- Ra nước ngoài: kho_tai_xe → sao_luu_dam_may (6 trường, nhạy cảm: anh_khuon_mat, vector_khuon_mat, toa_do_gps)
- Ra nước ngoài: app_tai_xe → sdk_phan_tich (2 trường, nhạy cảm: danh_sach_ung_dung)
-   → cần hồ sơ đánh giá tác động chuyển dữ liệu cá nhân ra nước ngoài (báo cáo Mẫu số 09, nộp kèm Mẫu 01a/01b; Nghị định 356/2025, Điều 18), gửi cơ quan chuyên trách của Bộ Công an (A05) trong 60 ngày kể từ ngày đầu tiên chuyển (Luật 91, Điều 20)
- Thu thập nhưng không mục đích nào cần (tối thiểu hóa): danh_ba_dien_thoai, danh_sach_ung_dung
