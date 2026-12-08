# Báo cáo cá nhân Day 22 OMS

- **Họ tên:** Lê Việt Long
- **MSSV:** 2A202603043
- **Vai trò:** Annotator & QC Reviewer

## Phần việc phụ trách

- **OMS lượt 1 (Job 2, ảnh trống):** `d22_wa06.jpg` – `d22_wa10.jpg`.
- **Pose lượt 1 (Job 2):** `d22_wa08.jpg`, `d22_wa09.jpg`, `d22_wa13.jpg`, `d22_wa20.jpg`.
- **Gán độc lập lần 2 (task riêng):** `d22_wa15.jpg`, `d22_wa17.jpg` (OMS).
- **QC 4 & Review:** Rà soát 8 câu QC 4 (`qc/qc_form.csv`), kiểm tra `R_CHILD_REVIEW_FLAG`, thuộc tính `belt` và seat map `zoe_rear_v1`.

## Đóng góp và kiểm chéo

- Thực hiện gán mới toàn bộ Job 2 OMS (9 box qua schema, `n_error=0`) và Job 2 Pose (5 skeleton trên 4 ảnh `wa08, wa09, wa13, wa20`).
- Tham gia gán độc lập 2 ảnh `wa15, wa17` và kiểm tra chéo để chốt bản `exports/after/`.
- **Ca khó / vấn đề đã xử lý:** Khi đối chiếu kết quả kiểm tra giữa bản gán cá nhân và bản tổng hợp, phát hiện 3 cảnh báo `R_CHILD_REVIEW_FLAG` do chưa bật `can_review=true` cho trẻ em tại `d22_wa08`, `wa15`, `wa17`, thiếu `child_seat (S5)` ở bản độc lập `wa15`, và `seat=S3` chưa đổi sang `S5` ở Pose `wa20`. Đã phối hợp cập nhật đầy đủ vào `exports/after/`, đồng thời xác nhận ca `R_SCOPE` (`UNCERTAIN_SCOPE`, 5 điểm `visible`) tại `d22_wa09.jpg`.

## Bằng chứng

- Phạm vi ảnh OMS: `d22_wa06`–`d22_wa10` (lượt 1); `d22_wa15`, `d22_wa17` (độc lập).
- Phạm vi ảnh Pose: `d22_wa08`, `d22_wa09`, `d22_wa13`, `d22_wa20` (lượt 1).
- Tệp & log liên quan: `qc/qc_form.csv` (8/8 câu QC 4), `qc/review_log.csv` (các dòng `d22_wa08.jpg`, `d22_wa09.jpg`, `d22_wa15.jpg`, `d22_wa17.jpg`, `d22_wa20.jpg`), `exports/after/oms.xml`, `exports/after/pose.xml` và `report/team/group_report.md`.
