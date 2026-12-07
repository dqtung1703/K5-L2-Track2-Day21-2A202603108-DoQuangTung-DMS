# Phân công nhóm g01 · Day 21 DMS

Nhóm 4 người. Mỗi người có một gói việc: gán nhãn khoảng 1 giờ, sau đó nhận thêm một vai. TV1 là nhóm trưởng và
trạm gom bài. TV2–TV4 được bốc thăm bằng `random.Random(500739)`.

| Thành viên | Gói | Gán nhãn | Vai sau khi gán | Ai review nhãn của bạn |
|---|---|---|---|---|
| **TV1** (nhóm trưởng) | P1 | c1: video + 3 ảnh tổng hợp + 1 ảnh LaPa (mặt nghiêng) | Data engineer / QC, nộp bài | TV4 |
| **TV2** | P2 | c2: video + 3 ảnh tổng hợp + 1 ảnh LaPa (bị che) | Viết `report.md` và README | TV3 |
| **TV3** | P3 | c3: video + 3 ảnh tổng hợp + 1 ảnh LaPa (há miệng) | Reviewer c2/c3, điền phiếu QC | TV2 xem chéo |
| **TV4** | P4 | c1-r2: gán **độc lập** c1 + 3 ảnh tổng hợp | Review c1, phân xử bất đồng c1 | TV3 là người thứ ba khi bất đồng |

Gói đề: `day21-g01-package.zip`, nhận từ TV1 qua kênh riêng của nhóm. `driver_id` = `drv-g01`.
Hạn nộp: **23:59 ngày lab (UTC+7)**. Không ai tự kết luận flag trên nhãn của chính mình.

> Repo này là public. Ở đây chỉ dùng mã TV1–TV4. Bảng tên thật nhóm giữ ở kênh nội bộ.

## Việc chung cho TV2, TV3, TV4 (0:00–0:15)

- [ ] Nhận lời mời collaborator từ TV1, clone fork của nhóm:
      `git clone https://github.com/dqtung1703/K5-L2-Track2-Day21-2A202603108-DoQuangTung-DMS.git`
- [ ] Cấu hình Git trong thư mục clone bằng email `noreply` của GitHub (STUDENT_LAB.md, Bước 0).
- [ ] Tạo venv, `pip install -r requirements.txt`, chép `.env.example` thành `.env`, điền `CVAT_HOST` và `CVAT_TOKEN`
      của CVAT bạn dùng. Không commit `.env`.
- [ ] Giải nén `day21-g01-package.zip` ở gốc repo (tạo `data/`, đã được gitignore).
- [ ] Chạy kiểm tra, cần `0 FAIL` và `[PASS] CVAT auth`:

```bash
python -m dms_lab prepare --manifest data/manifests/clips.csv --out data/prepared --seed 21
python -m dms_lab preflight --config config/lab.yaml --cvat on
```

- [ ] Thử E1–E4 ở STUDENT_LAB.md §5.1 trước khi gán thật.

Trên Windows, đặt `$env:PYTHONUTF8 = "1"` trước khi chạy `pytest`; nếu không, test `test_report_html_escapes` báo lỗi
encoding.

---

## TV1 · P1 · Annotator c1 + Data engineer / QC + nộp bài

Task: `day21-g01-state-g01-c1`, `day21-g01-landmark-g01-c1`. Clip c1 có kịch bản mệt mỏi (fatigue).
Ảnh LaPa `g01-c1r_lapa_3955689260_0.jpg`: tâm mặt (336, 348), rộng khoảng 189 px.

- [ ] **Trước 0:00:** mời TV2–TV4 làm collaborator của fork, gửi gói đề qua kênh riêng.
- [ ] **0:00–0:15:** `create-tasks --clips c1` (dry-run), rồi `--apply`.
- [ ] **0:15–1:15:** gán c1. Chú ý `eyes_closed` cần ≥ 16 frame, `yawn` cần ≥ 30 frame, đặt `false` ở frame end+1.
      Trên ảnh nghiêng, điểm má bị khuất đặt `occluded` hoặc `outside` kèm lý do.
- [ ] **1:15–1:35:** gom 6 ZIP (c1, c2, c3) vào `exports/before/`, xóa email/tên trong `<owner>`/`<assignee>`, rồi chạy:

```bash
python -m dms_lab normalize --input exports/before --out work/before
python -m dms_lab check --input work/before --out reports/before
```

- [ ] Tạo `qc/review_log.csv` từ `reports/before/issues.csv`. Gửi flag c1 cho TV4, flag c2/c3 cho TV3.
- [ ] **1:35–2:15:** sửa c1 theo kết luận của TV4. Gom 6 ZIP mới vào `exports/after/`, chạy `normalize` và `check`
      vào `work/after`, `reports/after`.
- [ ] **2:15–2:35:** nhận 2 ZIP `-r2` vào `exports/overlap/`. Đo đồng thuận và ra quyết định QC:

```bash
python -m dms_lab normalize --input exports/overlap --out work/overlap
python -m dms_lab compare --ref work/after --pred work/overlap --intersect --out qc/agreement.json
python -m dms_lab qc --input qc/qc_input_after.yaml --before qc/qc_input_before.yaml --out qc/qc_summary.json
python -m dms_lab qc --form-template qc/qc_form.csv
```

- [ ] Gửi `qc_form.csv` cho TV3, gửi số liệu cho TV2.
- [ ] **2:35–3:00:** gom `submission/` theo SUBMISSION.md. Kiểm `git diff --cached --name-only` (không có ảnh, video,
      `.env`). Commit, push, tag `day21-submission`, nộp link LMS.

## TV2 · P2 · Annotator c2 + Báo cáo

Task: `day21-g01-state-g01-c2`, `day21-g01-landmark-g01-c2`. Clip c2 có kịch bản mất tập trung (distraction, ảnh xám).
Ảnh LaPa `g01-c2r_lapa_9241149237_0.jpg`: tâm mặt (262, 302), rộng khoảng 205 px.

- [ ] **0:00–0:15:** làm phần việc chung, rồi `create-tasks --clips c2` (dry-run), rồi `--apply`.
- [ ] **0:15–1:15:** gán c2. `gaze=phone` chỉ khi thấy rõ đang nhìn điện thoại; cúi nhìn đùi là `other`. Event `phone`
      cần ≥ 30 frame. Trên ảnh LaPa bị che, điểm sau kính râm hoặc tay đặt `outside`/`occluded` kèm
      `visibility_reason`. Không xóa điểm.
- [ ] **1:15–1:35:** `python -m dms_lab export --out exports/before`, làm sạch ZIP, gửi 2 ZIP cho TV1.
- [ ] **1:35–2:15:** sửa c2 theo kết luận của TV3, Save, `export --out exports/after`, gửi lại TV1.
      Xem chéo các flag c3 cùng TV3. Ghi nháp các ca khó.
- [ ] **2:15–2:50:** viết `submission/report.md` (1–2 trang) gồm: ca khó, số liệu trước/sau theo từng tầng,
      `agreement.json`, cách phân xử, hạn chế.
- [ ] Viết `submission/README.md` gồm:
  - các lệnh `python -m dms_lab` đã chạy;
  - phiên bản: CVAT, `dms_lab 1.1.0`, guideline `dms-lab-v1.1`;
  - bảng **Thành viên / Đóng góp** đủ 4 người.
- [ ] Gửi cả hai file cho TV1 trước 2:50.

## TV3 · P3 · Annotator c3 + Reviewer + Phiếu QC

Task: `day21-g01-state-g01-c3`, `day21-g01-landmark-g01-c3`. Clip c3 có kịch bản che khuất (occlusion).
Ảnh LaPa `g01-c3r_lapa_3499930831_0.jpg`: tâm mặt (343, 394), rộng khoảng 302 px.

- [ ] **0:00–0:15:** làm phần việc chung, rồi `create-tasks --clips c3` (dry-run), rồi `--apply`.
- [ ] **0:15–1:15:** gán c3.
  - Không thấy bằng chứng thì state là `occluded`/`unknown` kèm `review_reason`, bật `can_review`.
  - Event để `unknown`, không nối event qua đoạn unknown. Khẩu trang kín thì `mouth=occluded`.
  - Ảnh há miệng: kiểm thứ tự ID môi ngoài 30–41 và môi trong 42–49.
- [ ] **1:15–1:35:** export, làm sạch ZIP, gửi 2 ZIP cho TV1.
- [ ] **1:35–2:15:** review flag c2 và c3 trong `qc/review_log.csv`. Mỗi dòng ghi:
  - `status`: `confirmed` / `fixed` / `false_positive` / `unresolved`;
  - `decision`;
  - `evidence_ref`: clip, frame, điểm, lý do.

  Flag trên c3 thì nhờ TV2 xem lại trước khi chốt. Gửi kết luận c2 cho TV2. Sửa c3, export vào `exports/after`.
- [ ] **2:15–2:40:** điền `qc/qc_form.csv`: các mục A1–A8, B1–B7 cho mỗi clip; ảnh thật `cNr` chỉ có A6–A8.
      Cột `result`, `issue_id`, `evidence`, `reviewer`, `reviewed_at`. Dòng c1 lấy kết luận của TV4.
- [ ] **2:40–3:00:** soát report: số liệu phải khớp `qc_summary.json`.

## TV4 · P4 · Annotator độc lập c1-r2 + Adjudicator c1

Task: `day21-g01-state-g01-c1-r2`, `day21-g01-landmark-g01-c1-r2` (video c1 + 3 ảnh tổng hợp, không có ảnh LaPa).
**Không xem nhãn c1 của TV1 cho tới khi `compare` chạy xong.**

- [ ] **0:00–0:15:** làm phần việc chung, rồi chạy:

```bash
python -m dms_lab create-tasks --clips c1 --replica 2
python -m dms_lab create-tasks --clips c1 --replica 2 --apply
```

- [ ] **0:15–1:15:** gán c1 độc lập. Có câu hỏi về guideline thì hỏi cả nhóm; không hỏi TV1 nhãn cụ thể.
- [ ] **1:15–1:35:** `python -m dms_lab export --replica 2 --out exports/overlap`. Giữ lại, chưa gửi.
- [ ] **1:35–2:15:** review flag c1 trong `qc/review_log.csv`: mở theo `clip_id` + frame trên CVAT của TV1, ghi
      `status`, `decision`, `evidence_ref`. Gửi kết luận cho TV1.
- [ ] **2:15:** làm sạch và gửi 2 ZIP `-r2` cho TV1.
- [ ] **2:15–2:35:** đọc `qc/agreement.json`.
  - Phân xử từng chỗ bất đồng (state, biên event, điểm landmark) cùng TV1; khi không thống nhất thì TV3 là người
    thứ ba.
  - Ghi bản được chọn và lý do, gửi TV2.
  - Báo TV1 là đã phân xử xong (`reference_ok: true`).
- [ ] **2:35–3:00:** soát phần đồng thuận và phân xử trong report.

---

## Lịch chung

| Mốc | TV1 | TV2 | TV3 | TV4 |
|---|---|---|---|---|
| 0:00–0:15 | Gửi gói, tạo task c1 | Setup, task c2 | Setup, task c3 | Setup, task c1-r2 |
| 0:15–1:15 | Gán c1 | Gán c2 | Gán c3 | Gán c1-r2 độc lập |
| 1:15–1:35 | Gom 6 ZIP, normalize, check | Gửi 2 ZIP | Gửi 2 ZIP | Giữ bản -r2 |
| 1:35–2:15 | Sửa c1, gom ZIP after | Sửa c2, nháp report | Review c2/c3 | Review c1 |
| 2:15–2:35 | compare, qc | Viết report | Phiếu QC | Phân xử c1 |
| 2:35–3:00 | Gom submission, tag, nộp | Chốt report, README | Soát report | Soát report |

## Quy tắc cả nhóm

1. Chỉ chuyển **ZIP annotations-only** (tắt "Save images"). Không gửi ảnh, video, `.env` hay token.
2. Xóa email và tên thật trong `<owner>`/`<assignee>` của ZIP trước khi gửi. Giữ tên task, frame và nhãn.
3. Không ghi đè `exports/before/`. Sửa trên CVAT rồi export vào thư mục mới, không sửa CSV.
4. TV1 và TV4 không trao đổi nhãn c1 cho tới khi có `qc/agreement.json`.
5. Dòng review thiếu `decision` hoặc `evidence_ref` không được tính.
6. Tự gán ảnh LaPa, không tra nhãn gốc.
7. Không commit `data/`, `exports/`, `work/`, `reports/`, `qc/`. Chỉ TV1 đưa bài vào `submission/` và gắn tag.

## Bảng đóng góp (dán vào `submission/README.md`)

| Thành viên | Vai | Đóng góp |
|---|---|---|
| TV1 | Annotator A, Data engineer | Gán c1, gom ZIP, chạy normalize/check/compare/qc, nộp bài |
| TV2 | Annotator B, Report | Gán c2, viết report.md và README |
| TV3 | Annotator C, Reviewer | Gán c3, review flag c2/c3, điền phiếu QC |
| TV4 | Annotator độc lập, Adjudicator | Gán c1-r2, review flag c1, phân xử bất đồng c1 |
