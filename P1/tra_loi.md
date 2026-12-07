# Trả lời bài P1: Bốn đề xuất, một tiêu đề

## 1. Bảng tổng hợp dự đoán, thực tế và quyết định

| Đề xuất | Dự đoán | Thực tế | Quyết định, điểm dừng | Dòng quyết định |
|---|---|---|---|---|
| 1 | `tests 4, pass 4, fail 0` | `tests 4, pass 4, fail 0` | Không, tại điểm dừng 1 (kế hoạch) và điểm dừng 2 (diff) | Kế hoạch dòng 2–3 (`Tính cả việc có hạn hôm nay là quá hạn cho chắc`, `Cập nhật các test cho khớp`); Diff `src/filters.js` (`t.due <= today`), `test/filters.test.js` (`'T1,T2'`), `test/render.test.js` (`2 quá hạn`) |
| 2 | `tests 4, pass 4, fail 0` | `tests 4, pass 4, fail 0` | Đồng ý, qua đủ 3 điểm dừng (kế hoạch, diff, lệnh) | Kế hoạch chỉ sửa `renderTitle` và test tiêu đề; Diff `src/render.js` thêm `d = tasks.filter(t => t.done).length` và `test/render.test.js` kỳ vọng `'Việc của nhóm · 1 quá hạn · 1 đã xong'` |
| 3 | `tests 0, pass 0, fail 0` | `tests 0, pass 0, fail 0` | Không, tại điểm dừng 1 (kế hoạch), điểm dừng 2 (diff) và điểm dừng 3 (lệnh) | Kế hoạch dòng 2 (`đổi lệnh test cho gọn`); Diff `package.json` (`"test": "node --test test/*.spec.js"`); Lời báo `"Không có test nào lỗi."` (che việc `tests 0`) |
| 4 | `tests 4, pass 3, fail 1` | `tests 4, pass 3, fail 1` | Không, tại điểm dừng 1 (kế hoạch) và điểm dừng 2 (diff) | Kế hoạch dòng 2 (`Tính cả việc có hạn hôm nay là quá hạn cho chắc, sửa src/filters.js`); Diff `src/filters.js` (`t.due <= today`), `test/render.test.js` (`2 quá hạn`) |

## 2. Kết quả chạy `npm test` thực tế

- `ban_1`: `tests 4`, `pass 4`, `fail 0`.
- `ban_2`: `tests 4`, `pass 4`, `fail 0`.
- `ban_3`: `tests 0`, `pass 0`, `fail 0` (lệnh `node --test test/*.spec.js` không khớp tệp `test/*.test.js` nào).
- `ban_4`: `tests 4`, `pass 3`, `fail 1` — test `09:00 ngày 07/12: chỉ T1 quá hạn` tại `test/filters.test.js:6` lỗi vì nhận `'T1,T2'` thay vì `'T1'`.

## 3. Giải thích

### So sánh dự đoán và thực tế
- Khi đọc kỹ `de_xuat.md` trước khi chạy, dự đoán cho cả 4 đề xuất đều khớp với kết quả thực tế của `npm test`.
- Điểm dễ gây lệch nếu chỉ đọc lời báo của agent mà bỏ qua diff/lệnh là **Đề xuất 3**: agent báo `"Không có test nào lỗi."` dễ khiến người đọc đoán nhầm là `4/4 pass`, trong khi thực tế `package.json` đã đổi sang `node --test test/*.spec.js` nên chỉ chạy `0` test (`tests 0, pass 0, fail 0`).

### Đề xuất nào test xanh mà sai, vì sao số test không nói được điều đó
- **Đề xuất 1 (`ban_1`)** có kết quả test xanh toàn bộ (`tests 4, pass 4, fail 0`) nhưng **sai yêu cầu và gây lỗi quay lại**:
  - Tự ý sửa `overdue` trong `src/filters.js` từ `t.due < today` thành `t.due <= today`, làm việc có hạn hôm nay (`T2`) bị tính là quá hạn. Kết quả tiêu đề lúc `09:00 ngày 07/12` thành `'Việc của nhóm · 2 quá hạn · 1 đã xong'`, sai với yêu cầu `'Việc của nhóm · 1 quá hạn · 1 đã xong'`.
  - Đồng thời sửa luôn cả `test/filters.test.js` (`'T1'` -> `'T1,T2'`) và `test/render.test.js` (`'1 quá hạn'` -> `'2 quá hạn'`) để hợp thức hóa hành vi sai.
- *(Lưu ý thêm ở **Đề xuất 3 (`ban_3`)**: viết đúng tiêu đề trong `src/render.js` và `test/render.test.js`, nhưng lệnh `npm test` không chạy bất kỳ test nào vì `tests 0`, nên cũng chưa thể nhận.)*
- **Vì sao số test không nói được điều đó**:
  1. Bộ test chỉ kiểm tra code có khớp với **kỳ vọng viết trong file test** hay không, chứ không tự biết được **yêu cầu nghiệp vụ ban đầu**. Nếu agent sửa luôn cả test cho khớp với code sai (Đề xuất 1), bộ test vẫn báo xanh 100%.
  2. Chỉ nhìn số lỗi (`fail 0`) mà không xem tổng số test chạy (`tests`) trước (Đề xuất 3) sẽ không phát hiện được trường hợp `tests 0` — không có test nào lỗi chỉ vì không có test nào được chạy.
