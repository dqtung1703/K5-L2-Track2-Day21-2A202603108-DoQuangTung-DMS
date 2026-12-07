# Báo cáo Day 21 · DMS · Nhóm g01

## 1. Phạm vi

3 clip video tổng hợp (c1 fatigue, c2, c3; mỗi clip 480 frame @30 fps), 9 ảnh landmark tổng hợp và 3 ảnh thật LaPa
(c1r mặt nghiêng, c2r bị che, c3r há miệng). c1 được gán độc lập lần hai (c1-r2: video + 3 ảnh tổng hợp) để đo đồng thuận.

## 2. Ca khó và cách xử lý

| Ca | Xử lý theo guideline v1.1 |
|---|---|
| c1 frame 140–147: chỉ mắt trái (theo ảnh) nhắm | `eye=unknown`, `review_reason=asymmetric`, `can_review`; reset `none` ở frame 148 |
| c1 frame 193–195: chớp 3 frame; 230–248: lim dim 19 frame | Không tạo event (`closed` < 16 frame; `half` không phải `closed`) |
| c1 frame 18–33 và 278–293: nhắm đúng 16 frame | Event `eyes_closed` true ở start, false ở end+1 (34, 294) |
| c1 frame 331–359: ngáp 29 frame | State `mouth=yawn` nhưng event `yawn` false (< 30 frame) |
| c1 frame 468–479: nhắm bị cắt ở cuối clip | Event true + `review_reason=partial_event`; flag `EVENT_DURATION` → `false_positive` |
| c1r LaPa mặt nghiêng: mắt phải và lông mày trái bị che | Điểm đặt `occluded` có ước lượng vị trí, reason `pose` / `glasses` |
| c2r LaPa đeo kính râm; c3 ảnh đeo khẩu trang, che tay, kính râm | Điểm `occluded` + `visibility_reason` (sunglasses, mask, hand) thay vì bỏ trống |

## 3. Số liệu trước / sau

| Tầng | Mẫu | Lỗi xác nhận lần 1 | Sau sửa |
|---|---|---|---|
| A · frame state | 1440 frame | 0 | 0 |
| A · điểm landmark | 600 điểm | 210 (35%) | 0 |
| B · event | 4 event | 0 | 0 |

`check`: lần 1 có 11 flag (7 error: 5 `BAD_GROUP`, 2 `MISSING_POINT_ID`; 4 review). 210 điểm lỗi gồm 200 điểm c3/c3r
mà box face và 7 skeleton không chung group, và 10 điểm lông mày c2r nằm ngoài group của mặt. Các lỗi này được sửa
trên CVAT bằng cách group lại box face với 7 skeleton của cùng một mặt, sau đó export lại; vị trí và visibility của điểm
không đổi. Lần 2 còn 11 flag review (`VISIBILITY_MIN`, `EVENT_DURATION`), đều là nhãn đúng có lý do che khuất hoặc
event bị cắt ở biên clip → `false_positive` trong `qc/review_log.csv`.

Quyết định QC (`qc/qc_summary.json`): lần 1 **Rework (batch)** vì tầng landmark > 10%; sau sửa **Release** (mọi tầng
≤ 5%, review xong).

## 4. Đồng thuận và phân xử (c1 vs c1-r2)

`compare --intersect`: event F1 = 1.0 (2/2 event khớp biên, sai số 0 frame); landmark 150 điểm, 0 lỗi, NME 0.0046;
state: 49/480 frame có ít nhất một trường khác (10.2%), các thuộc tính mắt, đầu, hướng nhìn khớp 100%.

| Bất đồng | c1 | c1-r2 | Bản chọn và lý do |
|---|---|---|---|
| `mouth` 331–359 (29 frame) | `yawn` | `closed` | c1: miệng há rộng liên tục là ngáp; chưa đủ 30 frame nên chỉ event false, state vẫn `yawn` |
| `eyes_closed` 468–479 (12 frame) | true + partial | false | c1: event chạm cuối clip đánh true + `partial_event` để review, không mặc định false |
| `eye` 140–147 (8 frame) | `unknown` + asymmetric | không dùng `unknown` | c1: một mắt nhắm, một mắt mở thì `eye` tổng hợp là `unknown` kèm `review_reason=asymmetric` |

## 5. Hạn chế

- Kết quả đồng thuận chỉ đo trên c1; c2, c3 không có bản gán lần hai nên không có số đồng thuận.
- `check` không bắt được event bị bỏ sót hoàn toàn: c2 không có event nào, c3 có 1 event (`yawn` 282–311); hai clip này
  chưa có bản gán độc lập để đối chiếu.
- Ảnh LaPa chỉ chấm vị trí điểm; trạng thái visible/occluded trên ảnh thật là phán đoán của người gán.
- Toolkit được kiểm trên CVAT 2.75, nhóm chạy trên CVAT 2.82.0 (preflight cảnh báo version, không có lỗi).
- Quyết định QC chỉ áp dụng cho mẫu đã kiểm, không phải tuyên bố về sản phẩm.
