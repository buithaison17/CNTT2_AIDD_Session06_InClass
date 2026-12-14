# device-api: API mượn laptop, máy chiếu, micro (Node thuần, `node:http`)

## Lệnh
- Chạy API: `npm start` (mở http://localhost:3000/devices xem thiết bị đang ở đâu)
- Chạy test: `npm test`
- Kiểm đầy đủ, bắt buộc đạt trước khi báo xong (test và kiểm tên): `npm run check`
- Xem tệp đã đổi để báo cho Nam: `git status --short`

## Cấu trúc thư mục
- `src/server.js`: tạo máy chủ, bảng `routes`
- `src/routes/devices.js`: các hàm xử lý route
- `src/lib/text.js`: `normalizeCode`, `compareCode`, `sameName`
- `src/lib/reply.js`: `reply`, `replyError`, `readBody`
- `src/store/device_store.js`: `readDevices`, `writeDevices`
- `data/devices.json`: sổ mượn thật của nhóm
- `test/`: test; `test/start_server.js` mở API với bản sao dữ liệu trong thư mục tạm
- `scripts/check_names.js`: kiểm tên tệp, đường dẫn route, tên hàm xử lý

## Quy ước code
- Tên tệp (cả tệp test): chữ thường, nối bằng dấu gạch dưới, như `device_store.js`, `devices.test.js`; không viết `deviceStore.js`, `device-store.js`
- Đường dẫn route: chữ thường, nối bằng dấu gạch ngang, như `/devices/:code/borrow`; không viết hoa giữa chừng
- Hàm xử lý route: `on` + việc, như `onListDevices`; viết trong `src/routes/devices.js`, khai báo trong bảng `routes` của `src/server.js`
- Chuẩn hóa mã bằng `normalizeCode`, xếp mã bằng `compareCode` (LT-2 trước LT-10), so tên người bằng `sameName`; gọi hàm có sẵn trong `src/lib/text.js`, không viết lại
- Trả kết quả bằng `reply`, trả lỗi bằng `replyError` từ `src/lib/reply.js`
- Thành công: `{ "ok": true, "data": ... }`; lỗi: `{ "ok": false, "code", "message" }`
- Test mở API qua `test/start_server.js` để chỉ đọc, ghi bản sao dữ liệu (biến `DEVICE_DATA`)

## Không được làm
- Không sửa tay `data/devices.json` (đó là sổ mượn thật của nhóm)
- Không để code ghi vào `data/devices.json` khi thử, kể cả gửi POST mượn, trả tới API chạy bằng dữ liệu thật (sẽ làm sai sổ mượn)
- Không sửa `scripts/check_names.js` để cho qua: đó là luật chung của nhóm, sai tên thì sửa tên
- Không cài thêm gói npm: dự án chỉ dùng Node thuần
- Không tự commit: Nam đọc diff rồi mới commit
