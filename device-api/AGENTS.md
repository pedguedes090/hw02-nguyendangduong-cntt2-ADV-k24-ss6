# AGENTS.md — device-api

File quy ước của nhóm cho API mượn thiết bị. Đọc trước khi sửa mã.

## Lệnh

- Cài gói (repo không dùng gói ngoài): `npm install`
- Mở API ở http://localhost:3000/devices: `npm start`
- Chạy test: `npm test`
- Chạy đủ bộ kiểm của nhóm, test rồi kiểm tên: `npm run check`
- Chỉ kiểm tên tệp, đường dẫn route, tên hàm xử lý: `node scripts/check_names.js`
- Xem thay đổi chưa commit: `git status --short`

## Cấu trúc thư mục

- `src/server.js`: bảng routes và createServer; mọi route khai báo trong bảng này.
- `src/routes/devices.js`: hàm xử lý route thiết bị, ví dụ onListDevices.
- `src/store/device_store.js`: đọc ghi sổ mượn, không nơi nào khác đọc thẳng tệp.
- `src/lib/text.js`: hàm chữ dùng chung normalizeCode, compareCode, sameName.
- `src/lib/reply.js`: reply, replyError, readBody cho mọi route.
- `data/devices.json`: sổ mượn thật của nhóm.
- `test/start_server.js`: mở API cho test, cổng ngẫu nhiên.
- `scripts/check_names.js`: luật tên của nhóm, chạy trong npm run check.

## Quy ước code

- Tên tệp chữ thường nối bằng dấu gạch dưới: `device_store.js`, `devices.test.js`; tệp test cũng theo luật này.
- Đường dẫn API chữ thường nối bằng dấu gạch ngang: `/devices/:code/borrow`, không viết hoa giữa chừng.
- Hàm xử lý route đặt tên on + việc: `onListDevices`, `onGetDevice`, `onBorrowDevice`, `onReturnDevice`.
- Chuẩn hoá mã bằng normalizeCode, xếp mã bằng compareCode, so tên người bằng sameName — gọi hàm trong src/lib/text.js, không viết lại.
- Trả kết quả bằng reply (dạng ok true kèm data), lỗi bằng replyError (dạng ok false kèm code và message), đọc thân yêu cầu bằng readBody.
- Mã lỗi viết hoa nối bằng gạch dưới: DEVICE_NOT_FOUND, BAD_JSON.

## Không được làm

- Không sửa tay data/devices.json (sổ mượn thật của nhóm; test đã tự chép dữ liệu ra thư mục tạm).
- Không cài thêm gói npm (nhóm chốt Node thuần, package.json không có dependencies).
- Không sửa scripts/check_names.js cho qua (sai tên thì sửa tên — tin nhắn 11).
- Không tự commit thay Nam (tin nhắn 12: Nam đọc diff rồi mới commit).
- Không viết lại hàm đã có trong src/lib/text.js (trùng chức năng thì test vẫn xanh nhưng sai quy ước, tin nhắn 4).
- Không khai báo route ngoài bảng routes của src/server.js (bảng là nơi duy nhất scripts/check_names.js đọc để kiểm tên route).
- Không đặt đường dẫn route bằng camelCase như devices/checkList (phải là devices/check-list: chữ thường, nối gạch ngang).
- Không dùng lệnh npm run all (đã bỏ ở commit 671b810, nay là npm run check).
