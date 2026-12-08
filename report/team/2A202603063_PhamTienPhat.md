# Báo cáo cá nhân Day 22 OMS

- **Họ tên:** Phạm Tiến Phát
- **MSSV:** 2A202603063
- **Vai trò:** Annotator & Review Log

## Phần việc phụ trách

- **OMS lượt 1 (Job 3–4, sửa prelabel `work_noisy.xml`):** `d22_wa11.jpg` – `d22_wa20.jpg` (10 ảnh, 24 box).
- **Đối chiếu & Review Log:** Đối chiếu kết quả sửa prelabel với bản gán độc lập (`d22_wa11`, `wa13`, `wa15`, `wa17`), rà soát `reports/before/issues.csv` và ghi nhận vào `qc/review_log.csv`.

## Đóng góp và kiểm chéo

- Sửa toàn bộ lỗi cố ý trong `work_noisy.xml` (từ 3 `ERROR` ban đầu về layout/thuộc tính xuống còn **`0` `ERROR`** trên bản `wa11`–`wa20`, bật đủ `can_review=true` cho 5 box trẻ em tại `wa13, wa15, wa17, wa18, wa20`).
- **Ca khó / vấn đề đã xử lý:** Khi đối chiếu với bản gán độc lập và bản tổng hợp `after`, phát hiện chênh lệch viền box `item (S5)` tại `d22_wa13.jpg` (IoU ban đầu `0.838`), khác biệt vị trí `item` tại `d22_wa12.jpg` (`S5` vs `S3`), box `item (S3)` tại `d22_wa16.jpg` và cờ `occluded` trên `wa13, wa17, wa20`. Đã đối chiếu lại ảnh gốc, nắn lại box `item (S5)` ở `wa13` (đạt IoU `0.943`) và chốt thống nhất vào `exports/after/oms.xml`.

## Bằng chứng

- Phạm vi ảnh OMS: `d22_wa11`–`d22_wa20` (sửa prelabel lượt 1, 24 box).
- Tệp & log liên quan: `data/prelabels/work_noisy.xml`, `reports/noisy/issues.csv`, `qc/review_log.csv` (các dòng `d22_wa12.jpg`, `d22_wa13.jpg`, `d22_wa16.jpg`), `exports/after/oms.xml` và `report/team/group_report.md`.
