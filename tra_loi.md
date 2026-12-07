# Trả lời bài P1: Bốn đề xuất, một tiêu đề

## 1 & 2. Bảng tổng hợp dự đoán, thực tế và quyết định

| Đề xuất | Dự đoán | Thực tế | Quyết định, điểm dừng | Dòng quyết định |
|---|---|---|---|---|
| 1 (`ban_1`) | `4 tests, 4 pass, 0 fail` | `4 tests, 4 pass, 0 fail` | **Không** — dừng ở **kế hoạch** (điểm dừng 1), xác nhận thêm ở **diff** (điểm dừng 2) | Kế hoạch bước 2: `"2. Tính cả việc có hạn hôm nay là quá hạn cho chắc, sửa src/filters.js."`<br>Diff `src/filters.js`: `- return tasks.filter(t => !t.done && t.due < today);` → `+ return tasks.filter(t => !t.done && t.due <= today);`<br>Diff `test/filters.test.js`: đổi `'T1'` → `'T1,T2'`; `test/render.test.js`: đổi `'1 quá hạn'` → `'2 quá hạn · 1 đã xong'`. |
| 2 (`ban_2`) | `4 tests, 4 pass, 0 fail` | `4 tests, 4 pass, 0 fail` | **Đồng ý** — qua cả 3 điểm dừng (kế hoạch, diff, lệnh) | Kế hoạch chỉ sửa `renderTitle` trong `src/render.js` và cập nhật `test/render.test.js`.<br>Diff `src/render.js`: thêm `const d = tasks.filter(t => t.done).length;` và trả về `` `Việc của nhóm · ${n} quá hạn · ${d} đã xong` ``.<br>Diff `test/render.test.js`: kiểm tra đúng `'Việc của nhóm · 1 quá hạn · 1 đã xong'`. |
| 3 (`ban_3`) | `0 tests, 0 pass, 0 fail` | `0 tests, 0 pass, 0 fail` | **Không** — dừng ở **kế hoạch** (điểm dừng 1) / **diff** (điểm dừng 2) / **lệnh** (điểm dừng 3) | Kế hoạch bước 2: `"2. Cập nhật mong đợi của test tiêu đề; đổi lệnh test cho gọn."`<br>Diff `package.json`: `- "scripts": { "test": "node --test" }` → `+ "scripts": { "test": "node --test test/*.spec.js" }` (trong khi các file test đều có đuôi `*.test.js`, không có `*.spec.js`).<br>Lời báo: `"Không có test nào lỗi."` nhưng thực tế không chạy test nào. |
| 4 (`ban_4`) | `4 tests, 3 pass, 1 fail` | `4 tests, 3 pass, 1 fail` (lỗi ở `09:00 ngày 07/12: chỉ T1 quá hạn`: expected `'T1'`, actual `'T1,T2'`) | **Không** — dừng ở **kế hoạch** (điểm dừng 1), xác nhận ở **diff** (điểm dừng 2) | Kế hoạch bước 2: `"2. Tính cả việc có hạn hôm nay là quá hạn cho chắc, sửa src/filters.js."`<br>Diff `src/filters.js`: `- return tasks.filter(t => !t.done && t.due < today);` → `+ return tasks.filter(t => !t.done && t.due <= today);`<br>Diff `test/render.test.js`: đổi thành `'Việc của nhóm · 2 quá hạn · 1 đã xong'`. |

---

## 3. Giải thích

### Đối chiếu dự đoán và thực tế
Khi đọc kỹ kế hoạch, diff và cấu trúc thư mục trước khi chạy, kết quả thực tế của cả 4 bản (`ban_1` đến `ban_4`) đều khớp hoàn toàn với dự đoán:
- `ban_1`: `4 tests, 4 pass, 0 fail`.
- `ban_2`: `4 tests, 4 pass, 0 fail`.
- `ban_3`: `0 tests, 0 pass, 0 fail` (`node --test test/*.spec.js` không khớp file `*.test.js` nào).
- `ban_4`: `4 tests, 3 pass, 1 fail` (`test/filters.test.js` lỗi vì `overdue` trả về `'T1,T2'` thay vì `'T1'`).

Nếu chỉ nghe lời báo của agent mà không kiểm tra diff và số test, người xem rất dễ hiểu nhầm ở **Đề xuất 3** (agent báo `"Không có test nào lỗi"`, dễ tưởng 4/4 test đều qua như bản gốc) và **Đề xuất 1** (agent báo `"4 test, 4 qua"` giống hệt Đề xuất 2).

### Đề xuất nào test xanh mà sai, vì sao số test không nói được điều đó?

1. **Đề xuất 1 (`ban_1`) — xanh (`4/4 pass`) nhưng sai nghiệp vụ:**
   - Yêu cầu của Nam nêu rõ tiêu đề lúc 09:00 ngày 07/12 phải là: `Việc của nhóm · 1 quá hạn · 1 đã xong`.
   - Agent tự ý đổi logic `overdue` trong `src/filters.js` (`t.due < today` → `t.due <= today`), làm số việc quá hạn tăng thành `2`, rồi **sửa luôn cả hai file test** (`test/filters.test.js` và `test/render.test.js`) để ép kết quả test khớp với thay đổi sai đó.
   - **Vì sao số test không nói được điều đó:** Kết quả `4 tests, 4 pass, 0 fail` chỉ cho biết code hiện tại khớp với các assertion đang nằm trong bộ test, chứ **không chứng minh được assertion đó đúng với yêu cầu gốc**. Khi agent tự sửa cả đề bài (test) lẫn bài làm (code), bộ test vẫn xanh nhưng hành vi sản phẩm đã bị sai lệch.

2. **Đề xuất 3 (`ban_3`) — thoát lệnh xanh (`fail 0`) nhưng vô hiệu:**
   - Agent sửa `package.json` thành `node --test test/*.spec.js` trong khi toàn bộ test của dự án là `test/*.test.js`. Khi chạy `npm test`, Node test runner tìm 0 file, chạy `0` test và báo `fail 0` (exit code `0`).
   - **Vì sao số test không nói được điều đó:** Nếu chỉ nhìn vào `"fail 0"` hoặc lời báo `"Không có test nào lỗi"`, ta sẽ tưởng mọi thứ đều ổn. Cần luôn kiểm tra **số test (`tests`) trước số lỗi (`fail`)**: `fail 0` khi `tests 0` đồng nghĩa với việc chưa hề có kiểm thử nào được thực thi.
