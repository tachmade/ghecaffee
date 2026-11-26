# BRIEF: Ghé (bản 2, web app đặt ly)

Kiosk cà phê mang đi 4m² ở sảnh B, 42 Lê Thánh Tôn, Quận 1 (hư cấu). Sáu món, ly nào cũng xong trong 90 giây.
Khách là dân văn phòng khoảng 7h45, đặt trên điện thoại trước khi vào thang máy.

## Vì sao làm lại
Bản 1 là landing page scroll-craft (hero ghim, đếm ngược ghim, nền ultramarine phủ kín). Người dùng nhận xét
(26/11/2026): lạm dụng hiệu ứng cuộn, màu chói mắt, ảnh nhỏ, toàn chữ; một web mà chức năng chính là đặt hàng thì
phải là công cụ tiện, không phải nơi trình diễn. Bản 1 vẫn nằm trong lịch sử git (commit đầu).

## Kỹ năng
- **ui-ux-pro-max** (`"coffee ordering app pickup mobile clean light" --design-system --variance 4 --motion 2 --density 5`):
  lấy phong cách Minimalism & Swiss (sạch, theo lưới, chức năng), nền sáng, chuyển động nhỏ 150 đến 300ms; các quy tắc
  mobile trước, chạm tối thiểu 44px, nhãn hiện rõ, lỗi ngay cạnh ô nhập, trạng thái loading khi gửi, link sâu cho tab,
  tương phản 4.5:1, focus nhìn thấy được, reduced-motion. Bỏ bảng màu xanh SaaS + tím và font Outfit/Work Sans.
- **frontend-design:** bản sắc riêng bằng màu đá sảnh lạnh + ultramarine chỉ cho hành động, vàng chỉ cho "sẵn sàng";
  Unbounded chỉ cho logo và số ly, Mulish cho mọi thứ còn lại; không eyebrow viết HOA, không hiệu ứng trang trí.
- **scroll-craft:** không dùng cho trang này.

## Màu
| Vai trò | Hex |
|---|---|
| Nền (đá sảnh) | #EEF1F4 |
| Bề mặt | #FFFFFF |
| Chữ | #18212C |
| Chữ phụ | #5A6472 |
| Hành động (ultramarine dịu) | #2A44D4 |
| Sẵn sàng lấy | #FFD84D |

## Tính năng (giả lập, lưu trong localStorage)
1. Đặt ly: lưới ảnh món lớn; chọn món mở bảng tuỳ chỉnh (bottom sheet trên mobile, cột cố định bên phải trên desktop).
2. Size, đá (tự khoá theo món), độ ngọt, giờ lấy kèm độ đông, tên viết trên ly (bắt buộc, báo lỗi tại chỗ).
3. Ly quen: lưu tối đa 4, một chạm là đặt.
4. Ly của tôi: phiếu số ly, đếm ngược, ba chặng nhận/pha/lên kệ; bảng ly ở sảnh lật ký tự; thông báo trình duyệt khi xong.
5. Đặt lặp lại theo ngày làm việc (bật/tắt), thẻ tích điểm 10 ly tặng 1, lịch sử và đặt lại.
6. Đặt nhóm: link có mã, thêm ly của mình và đồng nghiệp (giả lập), tổng tiền, chốt khay.
7. Quán: ảnh sảnh lớn, giờ mở, biểu đồ độ đông, câu chuyện 90 giây, credit ảnh.

## Ảnh (Unsplash License, hotlink)
| Dùng ở | Tác giả |
|---|---|
| Đen đá | frank mckenna |
| Bạc xỉu, khay nhóm | Nathan Dumlao |
| Espresso | Jarek Ceborski |
| Latte | Haberdoedas |
| Cà phê muối | Laughing Zhu |
| Cold brew | Demi DeHerrera |
| Sảnh thang máy | Aalo Lens |
| Barista | Caramel |
