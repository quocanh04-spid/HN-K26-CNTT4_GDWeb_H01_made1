
# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 09
- **Họ tên:** Phạm Danh Quốc Anh
- **Lớp:** CNTT4
- **Link repository:** https://github.com/quocanh04-spid/HN-K26-CNTT4_GDWeb_H01_made1
- **Công cụ AI đã dùng:** ChatGPT
- **Link trò chuyện (Share):** https://chatgpt.com/share/6b360a39-e89c-83ec-b6d8-253da97880e0

## 4.7. Responsive mobile-first

- [x] Ảnh co giãn
- [x] Khối thẻ 1 / 2 / 3 thẻ mỗi hàng
- [x] Header xếp dọc dưới 768px, một hàng từ 768px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | Dòng 4: `height: 300px;` | Ảnh có thể bị méo, không giữ đúng tỷ lệ gốc. | Đổi thành `height: auto;` |
| 2 | Dòng 7: `flex-direction: row;` | Trên điện thoại, header xếp ngang thay vì xếp dọc. | Đổi thành `flex-direction: column;` |
| 3 | Dòng 11: `@media (min-width: 768)` | Thiếu đơn vị px khiến trình duyệt bỏ qua media query, CSS bên trong không hoạt động. | Đổi thành `@media (min-width: 768px)` |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---:|---:|---|
| 390px | 1 | Chưa đo | Chưa kiểm tra |
| 768px | 2 | Chưa đo | Chưa kiểm tra |
| 1280px | 3 | Chưa đo | Chưa kiểm tra |

### Nhận xét

Trang web sử dụng thiết kế mobile-first, tự điều chỉnh số lượng thẻ theo kích thước màn hình. Ảnh được co giãn theo khung chứa và header thay đổi cách sắp xếp tại breakpoint 768px.
