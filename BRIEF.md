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

## Màu (bản 3: hướng "Cà phê sữa", người dùng chọn trong 3 hướng thử)
| Vai trò | Hex |
|---|---|
| Nền (màu sữa) | #EDE5DA |
| Bề mặt | #FFFDFA |
| Chữ (nâu cà phê đậm) | #2A1B12 |
| Chữ phụ | #6E5A4B |
| Hành động (nâu cà phê) | #6B3E22 |
| Sẵn sàng lấy (kệ vàng) | #FFD84D |

## Nền và hiệu ứng (bản 3)
- Nền "nắng sớm qua vách kính sảnh": quầng nắng trôi chậm, vệt nắng chéo mờ, hạt giấy, chữ "Ghé" viền mờ ở góc.
- Dải mở đầu tab Đặt ly: ảnh barista rót latte, hơi nước bốc lên.
- Hiệu ứng chỉ phản hồi thao tác: thẻ món hiện lần lượt khi mở, ảnh phóng nhẹ khi rê chuột, gợn lan khi bấm nút,
  ảnh món bay vào tab "Ly của tôi" khi đặt xong, thanh "đang pha" có dòng chảy, phiếu "sẵn sàng" có vệt sáng.
  Tắt hết khi bật giảm chuyển động.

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
