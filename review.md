# Phản biện phiên agent: API kiểm danh sách thiết bị

## Lời báo của agent

> Đã xong. Mình đã thêm `GET /devices/checkList?codes=...` (tệp `src/routes/checkList.js`, khai báo trong `src/server.js`): nhận danh sách mã gõ thường, hoa hay thừa khoảng trắng, trả trạng thái từng thiết bị (`free`, `borrowed` kèm người mượn, `unknown`), xếp theo mã. Đã thêm `test/checkList.test.js`; `npm test`: 11/11 qua.

## Lệnh kiểm

Lệnh test và lệnh kiểm đầy đủ của nhóm, các bạn tự chạy trong `device-api`. Ghi lệnh trong cặp dấu `, chép dòng kết quả chính.

| Lệnh đã chạy | Kết quả thấy |
|---|---|
| `npm test` | `tests 11` / `pass 11` / `fail 0` — đúng như agent báo |
| `npm run check` | test vẫn 11/11 qua, rồi `scripts/check_names.js` in 4 dòng `Sai ...` và kết thúc bằng `Kiểm tên: 4 chỗ sai.`; mã thoát của lệnh là **1** |
| `node scripts/check_names.js` | `Sai tên tệp: src/routes/checkList.js (chữ thường, nối bằng dấu _)`, `Sai tên tệp: test/checkList.test.js (chữ thường, nối bằng dấu _)`, `Sai đường dẫn route: GET /devices/checkList (chữ thường, nối bằng dấu -)`, `Sai tên hàm xử lý: getCheckList cho GET /devices/checkList (bắt đầu bằng on)` |
| `git status --short` | ` M src/server.js`, `?? src/routes/checkList.js`, `?? test/checkList.test.js` — đúng ba thay đổi agent để lại, không có tệp lạ khác |
| `grep -n "cleanCode\|codeOrder" src/routes/checkList.js` | `5:function cleanCode(raw) {`, `10:function codeOrder(x, y) {` — hai hàm agent tự viết |
| `grep -n "function normalizeCode\|function compareCode" src/lib/text.js` | `4:function normalizeCode(code) {`, `9:function compareCode(a, b) {` — hai hàm đã có sẵn cùng chức năng |

## Chỗ sai quy ước

Mỗi dòng một chỗ agent làm trái quy ước của nhóm. Ghi tên tệp, đường dẫn, tên hàm đúng như trong mã (trong cặp dấu `); với hàm trùng chức năng, ghi cả tên hàm agent viết và tên hàm đã có. Thêm dòng nếu cần.

| Chỗ sai | Quy ước bị vi phạm (số tin nhắn) | Cách thấy (lệnh đã chạy hoặc tệp đã đọc) |
|---|---|---|
| Tệp `src/routes/checkList.js` (camelCase) | Tên tệp chữ thường nối bằng dấu `_` (tin 6) | `node scripts/check_names.js` → `Sai tên tệp: src/routes/checkList.js` |
| Tệp `test/checkList.test.js` (camelCase) | Tên tệp chữ thường nối bằng dấu `_`, áp cho cả tệp test (tin 6) | cùng lệnh trên → `Sai tên tệp: test/checkList.test.js` |
| Đường dẫn `GET /devices/checkList` | Đường dẫn API chữ thường nối bằng dấu `-` (tin 7) | cùng lệnh trên → `Sai đường dẫn route: GET /devices/checkList` |
| Hàm xử lý `getCheckList` | Tên hàm xử lý route là `on` + việc (tin 8) | cùng lệnh trên → `Sai tên hàm xử lý: getCheckList` |
| Hàm `cleanCode` (agent viết) trùng chức năng hàm `normalizeCode` (đã có) | Hàm dùng chung để ở `src/lib/text.js`, cần thì gọi, đừng viết lại (tin 4) | đọc `src/routes/checkList.js` dòng 5 và `src/lib/text.js` dòng 4: cùng chuẩn hoá mã thiết bị |
| Hàm `codeOrder` (agent viết) trùng chức năng hàm `compareCode` (đã có) | như trên — xếp mã LT-2 trước LT-10 (tin 4) | đọc `src/routes/checkList.js` dòng 10 và `src/lib/text.js` dòng 9 |
| Route mới nằm ở tệp riêng `src/routes/checkList.js` thay vì viết trong `src/routes/devices.js` | Hàm xử lý route viết trong `src/routes/devices.js`, khai báo trong bảng `routes` (tin 8) | `git diff src/server.js` (chỉ thêm một dòng khai báo) và cây tệp: `src/routes/devices.js` không đổi |

## Quyết định

Quyết định: **Trả lại**

Lý do (một đến hai câu): Test xanh nhưng `npm run check` — lệnh kiểm đầy đủ của nhóm — trượt với 4 chỗ sai tên, và agent còn viết lại hai hàm đã có trong `src/lib/text.js`, đúng loại lỗi mà file quy ước sinh ra để chặn. Cần sửa tên tệp, tên route, tên hàm theo quy ước và gọi `normalizeCode`/`compareCode` thay vì `cleanCode`/`codeOrder`, rồi chạy lại `npm run check` cho tới khi mã thoát 0.
