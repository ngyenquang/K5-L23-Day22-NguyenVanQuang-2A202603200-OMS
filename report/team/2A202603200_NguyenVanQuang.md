# Báo cáo cá nhân Day 22 OMS

- **Họ tên:** Nguyễn Văn Quang
- **MSSV:** 2A202603200
- **Vai trò:** Lead / Tech

## Phần việc phụ trách

- Setup môi trường (`.venv`, cài gói `class-a-student`), khởi tạo các task trên CVAT và quản lý export `before`/`after`.
- **OMS lượt 1 (Job 1, ảnh trống):** `d22_wa01.jpg` – `d22_wa05.jpg`.
- **Pose lượt 1 (Job 1):** `d22_wa01.jpg`, `d22_wa03.jpg`, `d22_wa04.jpg`, `d22_wa05.jpg`.
- **Gán độc lập lần 2 (task riêng):**
  - OMS: `d22_wa08.jpg`, `d22_wa11.jpg`, `d22_wa13.jpg`.
  - Pose: `d22_wa08.jpg`, `d22_wa13.jpg`, `d22_wa20.jpg`.
- Chạy script kiểm tra (`normalize`, `check`, `compare`, `strip-metadata`, `verify-submission`), tổng hợp báo cáo nhóm `report/team/group_report.md`, điền `TEAM.md` và gắn tag `day22-submission`.

## Đóng góp và kiểm chéo

- Tham gia đối chiếu kết quả giữa bản lượt 1 và bản gán độc lập lần 2 trên 5 ảnh OMS (`IoU 0.909–0.993`) và 3 ảnh Pose (sai số trung bình `4.4–8.2 px`).
- **Ca khó / vấn đề đã xử lý:** Ở bản `exports/before/pose.xml`, 3 ảnh có người thuộc Job 1 (`d22_wa01`, `wa03`, `wa04`) bị thiếu skeleton và các ảnh `wa08`, `wa09`, `wa20` bị để mặc định `seat=S3`. Tôi đã vẽ bổ sung đủ 4 skeleton cho Job 1 (đưa `n_poses` từ `5` lên `9`) và sửa lại đúng `seat=S5` cho các skeleton ngồi bên phải ảnh để khớp 100% với `person` trong `oms.xml`.

## Bằng chứng

- Phạm vi ảnh OMS: `d22_wa01`–`d22_wa05` (lượt 1); `d22_wa08`, `d22_wa11`, `d22_wa13` (độc lập).
- Phạm vi ảnh Pose: `d22_wa01`, `d22_wa03`, `d22_wa04`, `d22_wa05` (lượt 1); `d22_wa08`, `d22_wa13`, `d22_wa20` (độc lập).
- Tệp & log liên quan: `exports/before/oms.xml`, `exports/before/pose.xml`, `exports/after/oms.xml`, `exports/after/pose.xml`, `reports/compare/compare.json`, `qc/review_log.csv` (các dòng `d22_wa01.jpg`, `d22_wa03.jpg`, `d22_wa04.jpg`, `d22_wa20.jpg`) và `report/team/group_report.md`.
