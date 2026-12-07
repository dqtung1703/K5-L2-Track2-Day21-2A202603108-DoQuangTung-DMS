# Day 21 · DMS · Nhóm g01

Phiên bản: **CVAT 2.82.0, dms_lab 1.1.0, guideline dms-lab-v1.1**, manifest `68483fe04394`, driver `drv-g01`.

## Nội dung

| Thư mục / tệp | Nội dung |
|---|---|
| `manifest/` | `clips.csv`, `frame_map.csv` của gói g01 |
| `exports/before/`, `exports/after/` | 6 ZIP annotations-only mỗi lượt (3 state + 3 landmark), đã xóa email/tên trong `<owner>` |
| `exports/overlap/` | 2 ZIP `-r2` của c1 gán độc lập |
| `normalized/` | Đầu ra `normalize` từ `exports/after/` |
| `qc/before/`, `qc/after/` | `issues.csv`, `summary.json`, `report.html` của từng lượt |
| `qc/review_log.csv` | 18 flag đã xem: 7 `fixed`, 11 `false_positive` |
| `qc/agreement.json`, `qc/qc_form.csv`, `qc/qc_summary.json` | Đồng thuận c1 vs c1-r2, phiếu QC, quyết định QC trước/sau |
| `report.md` | Ca khó, số liệu trước/sau, phân xử, hạn chế |

## Lệnh chạy lại

```bash
# mỗi thành viên, trên CVAT của mình
python -m dms_lab create-tasks --clips cN            # dry-run, rồi thêm --apply
python -m dms_lab export --out exports/before        # sau khi gán; lượt sửa: --out exports/after
python -m dms_lab create-tasks --clips c1 --replica 2 --apply   # TV4
python -m dms_lab export --replica 2 --out exports/overlap      # TV4

# nhóm trưởng, sau khi gom và làm sạch ZIP
python -m dms_lab normalize --input exports/before --out work/before
python -m dms_lab check     --input work/before    --out reports/before
python -m dms_lab normalize --input exports/after  --out work/after
python -m dms_lab check     --input work/after     --out reports/after
python -m dms_lab normalize --input exports/overlap --out work/overlap
python -m dms_lab compare --ref work/after --pred work/overlap --intersect --out qc/agreement.json
python -m dms_lab qc --input qc/qc_input_after.yaml --before qc/qc_input_before.yaml --out qc/qc_summary.json
python -m dms_lab qc --form-template qc/qc_form.csv
```

Kết quả: before 11 flag (0 blocker, 7 error, 4 review) → after 11 flag (0 blocker, **0 error**, 11 review đều
`false_positive`). QC: before **Rework (batch)** → after **Release**.

## Bảng đóng góp

| Thành viên | Vai | Đóng góp |
|---|---|---|
| TV1 | Annotator A, Data engineer / QC | Gán c1 (video + 3 ảnh tổng hợp + LaPa c1r); gom và làm sạch ZIP; chạy normalize/check/compare/qc; review flag, phiếu QC, report; nộp bài |
| TV2 | Annotator B | Gán c2 (video + 3 ảnh tổng hợp + LaPa c2r); sửa group lông mày c2r và export lại |
| TV3 | Annotator C | Gán c3 (video + 3 ảnh tổng hợp + LaPa c3r); export lượt before/after |
| TV4 | Annotator độc lập | Gán c1-r2 độc lập (video c1 + 3 ảnh tổng hợp), export bản overlap |
