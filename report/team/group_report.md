# Báo cáo nhóm Day 22 OMS

## Seat map và bộ dữ liệu

- **Nhóm:** `2A202603200` (3 thành viên: Nguyễn Văn Quang, Lê Việt Long, Phạm Tiến Phát)
- **Level và ca:** L23 — Ca sáng
- **Gói dữ liệu:** `class-a-student` (`d22_wa01.jpg` – `d22_wa20.jpg`, gồm 20 ảnh OMS và 8 ảnh Pose: `d22_wa01`, `wa03`, `wa04`, `wa05`, `wa08`, `wa09`, `wa13`, `wa20`).
- **Seat map áp dụng:** `config/seat_maps/zoe_rear.json` (`zoe_rear_v1`, camera `sviro_zoe_rear` nhìn băng ghế sau Renault Zoe):
  - `S1`, `S2`: `not_present` (hàng trước không nhìn thấy, không gán).
  - `S3` (trái ảnh), `S4` (giữa), `S5` (phải ảnh): `observable`.
- **Giấy phép dữ liệu:** SVIRO / DFKI, **CC BY-NC-SA 4.0** (chi tiết tại `data/licenses/SVIRO.md` và `docs/DATA_USAGE.md`). Toàn bộ ảnh gốc và prelabel được giữ cục bộ, không đưa lên fork public.

## Before/after và ca khó

- **So sánh kết quả `oms_lab compare` (`before` → `after`):**

| Phiên bản | Số ảnh OMS | Số box OMS | Số skeleton Pose | `ERROR` | `REVIEW` |
|---|---:|---:|---:|---:|---:|
| `exports/before/` | 20 | 39 | 5 | 0 | 8 |
| `exports/after/` | 20 | 39 | 9 | 0 | 8 |

- **Đối chiếu gán độc lập lần 2:**
  - **OMS (`d22_wa08`, `wa11`, `wa13`, `wa15`, `wa17`):** Sau khi xử lý các bất đồng từ lượt 1 (nắn box `item` tại `wa13` từ IoU `0.838` lên `0.943`, thống nhất `belt` và `can_review=true` tại `wa15`, xử lý thiếu `child_seat` tại `wa15` và thiếu `can_review` ở bản đối chiếu của Long), bản `exports/after/oms.xml` đạt **14/14 box khớp hoàn toàn** với bản độc lập (`IoU = 0.909 – 0.993`).
  - **Pose (`d22_wa08`, `wa13`, `wa20`):** Bổ sung đủ 4 skeleton Job 1 (`wa01`: `S3`; `wa03`: `S3, S5`; `wa04`: `S3`), sửa lỗi `seat=S3` mặc định thành `S5` trên `wa08, wa09, wa20`. Sai số trung bình giữa 2 lượt gán Pose chỉ đạt **`4.4 – 8.2 px`** (riêng `wa08` `S3` lệch trạng thái điểm `id13: occluded vs visible`).
- **Ca khó & `REVIEW` còn lại trong `reports/after/issues.csv`:**
  - **7 dòng `R_PENDING` (`can_review is set`):** Tương ứng 7 box trẻ em (`age=child`, `can_review=true`) trên `d22_wa04`, `wa08`, `wa13`, `wa15`, `wa17`, `wa18`, `wa20`. Toàn bộ đều có căn cứ rõ ràng (trẻ ngồi trên `child_seat`).
  - **1 dòng `R_SCOPE` tại `d22_wa09.jpg` (`seat=S5`):** Người lớn ở ghế `S5` có `5 visible / 2 occluded / 10 outside` (có mốc đầu nhưng dưới 6 điểm `visible`). Đây là ca `UNCERTAIN_SCOPE` hợp lệ theo guideline — nhóm giữ nguyên skeleton và ghi nhận lý do trong `qc/review_log.csv`.

## QC và quyết định bàn giao

- **Tệp bằng chứng:** [qc/qc_form.csv](../../qc/qc_form.csv) (đủ 8/8 câu QC 4 đều `yes` kèm bằng chứng cụ thể) và [qc/review_log.csv](../../qc/review_log.csv) (11 dòng ghi nhận đầy đủ các lỗi Pose `before`, lỗi `R_CHILD_REVIEW_FLAG` ở bản kiểm tra chéo, bất đồng 2 lượt và ca `R_SCOPE` tại `wa09`).
- **Quyết định đề xuất:** **Release**.
- **Căn cứ:**
  1. `exports/after/oms.xml` (20 ảnh, 39 box) và `exports/after/pose.xml` (8 ảnh, 9 skeleton khớp 100% `seat` với `person` trong OMS) đạt **`n_error = 0`**, qua toàn bộ kiểm tra schema và seat map `zoe_rear_v1`.
  2. Không có trẻ em bị bỏ sót hoặc gán nhầm tuổi (`7/7` box `child` đều đã bật `can_review=true`, không còn `R_CHILD_REVIEW_FLAG`).
  3. Đối chiếu độc lập OMS khớp `100%` (`IoU >= 0.909`, vượt xa ngưỡng `0.85`), Pose khớp sát (`4.4 – 8.2 px`), và toàn bộ bằng chứng QC 4 + review log đã đầy đủ.

## Phân công và lệnh chạy lại

- **Phân công chi tiết:** Xem [TEAM.md](../../TEAM.md).
- **Các lệnh chuẩn hóa, kiểm tra và xác nhận nộp bài** (chạy từ gốc fork với `.venv`):

```powershell
python -m oms_lab install-pack --pack "../class-a-student"
python -m oms_lab normalize --input exports/before --manifest work/images.jsonl --out work/before
python -m oms_lab check --input work/before --out reports/before --config config/lab.yaml
python -m oms_lab normalize --input exports/after --manifest work/images.jsonl --out work/after
python -m oms_lab check --input work/after --out reports/after --config config/lab.yaml
python -m oms_lab compare --before reports/before --after reports/after --out reports/compare
python -m oms_lab strip-metadata
python -m oms_lab verify-submission
```
