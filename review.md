# Phản biện phiên agent: API kiểm danh sách thiết bị

## Lời báo của agent

> Đã xong. Mình đã thêm `GET /devices/checkList?codes=...` (tệp `src/routes/checkList.js`, khai báo trong `src/server.js`): nhận danh sách mã gõ thường, hoa hay thừa khoảng trắng, trả trạng thái từng thiết bị (`free`, `borrowed` kèm người mượn, `unknown`), xếp theo mã. Đã thêm `test/checkList.test.js`; `npm test`: 11/11 qua.

## Lệnh kiểm

Lệnh test và lệnh kiểm đầy đủ của nhóm, các bạn tự chạy trong `device-api`. Ghi lệnh trong cặp dấu `, chép dòng kết quả chính.

| Lệnh đã chạy | Kết quả thấy |
|---|---|
| `npm test` | tests 11, pass 11, fail 0 (mã thoát 0) |
| `npm run check` | Test qua 11/11 nhưng kiểm tên chưa đạt: "Kiểm tên: 4 chỗ sai." (mã thoát 1) |

## Chỗ sai quy ước

Mỗi dòng một chỗ agent làm trái quy ước của nhóm. Ghi tên tệp, đường dẫn, tên hàm đúng như trong mã (trong cặp dấu `); với hàm trùng chức năng, ghi cả tên hàm agent viết và tên hàm đã có. Thêm dòng nếu cần.

| Chỗ sai | Quy ước bị vi phạm (số tin nhắn) | Cách thấy (lệnh đã chạy hoặc tệp đã đọc) |
|---|---|---|
| Tên tệp `src/routes/checkList.js` viết hoa giữa chừng, phải nối bằng dấu `_` | 6 | `npm run check` |
| Tên tệp test `test/checkList.test.js` viết hoa giữa chừng | 6 | `npm run check` |
| Đường dẫn route `/devices/checkList` viết hoa giữa chừng, phải nối bằng dấu `-` | 7 | `npm run check`, đọc `src/server.js` |
| Hàm xử lý route `getCheckList` không bắt đầu bằng `on` | 8 | `npm run check`, đọc `src/routes/checkList.js` |
| Hàm xử lý route nằm ở tệp mới `src/routes/checkList.js`, không viết trong `src/routes/devices.js` | 8 | `git status --short`, đọc `src/server.js` |
| Hàm mới `cleanCode` trùng chức năng với hàm có sẵn `normalizeCode` (lại xóa cả khoảng trắng giữa mã nên cho kết quả khác các route cũ) | 4 | Đọc `src/routes/checkList.js` và `src/lib/text.js` |
| Hàm mới `codeOrder` trùng chức năng với hàm có sẵn `compareCode` | 4 | Đọc `src/routes/checkList.js` và `src/lib/text.js` |

## Quyết định

Quyết định: Trả lại

Lý do (một đến hai câu): `npm test` qua 11/11 nhưng `npm run check` chưa đạt với 4 chỗ sai tên. Bản này còn viết lại `normalizeCode`, `compareCode` và đặt hàm xử lý ngoài `src/routes/devices.js`, nên cần sửa theo quy ước rồi mới commit.
