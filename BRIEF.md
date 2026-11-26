# BRIEF: Ghé (kiosk 90 giây)

**Tự viết theo uỷ quyền sáng tạo rõ ràng.** Người dùng (26/11/2026): "làm ghé trước đi, nhớ sử dụng /ui-ux-pro-max hoặc
/scroll-craft và /frontend-design, hoặc nếu skill có phong cách khác biệt dẫn đến xung đột thì bạn tự quyết ... dùng ảnh
có sẵn trên mạng". Concept gốc: `y-tuong/07-ghe.md`.

## Tám câu hỏi
1. **Vibe:** nhanh, sạch, tự tin. Tham chiếu: poster Thụy Sĩ của Müller-Brockmann, bảng giờ tàu, biển chỉ dẫn sân bay.
2. **Hành trình:** chữ GHÉ khổng lồ, 6 món, đá/size/giờ lấy, 90 giây pha một ly, bảng ly, một dòng cuối.
3. **Energy:** mạnh ngay từ đầu, gọn ở thực đơn, dồn lên ở 90 giây, hạ xuống bằng một dòng chữ nhỏ.
4. **Khoảnh khắc đáng nhớ:** con số đếm ngược to nửa màn hình, bên trong chữ số là dòng espresso đang chảy.
5. **Điều chưa site nào làm:** ly của bạn lật vào bảng giờ tàu của quán và đổi màu theo trạng thái thật.
6. **Thẩm mỹ:** typographic poster, ultramarine phủ kín.
7. **Cấu trúc:** một mạch liền, ít act, ngắn.
8. **Tài sản:** không có ảnh riêng. 6 ảnh Unsplash (License miễn phí), hotlink, có credit.

## Kỹ năng và chỗ quyết định khi xung đột
- **ui-ux-pro-max** (`"takeaway coffee kiosk fast order swiss typographic poster" --variance 7 --motion 3 --density 3`):
  - Lấy: pattern **Funnel 3 bước** (đúng luồng 3 chạm), phong cách block-based tương phản cao, khoảng cách lớn,
    trạng thái hover/focus, checklist 375/768/1024/1440, reduced-motion.
  - Bỏ: bảng màu đỏ–vàng đất và Playfair Display SC/Karla (sang trọng kiểu nhà hàng, ngược với concept). Giữ
    ultramarine + Unbounded/Mulish.
- **scroll-craft:** grammar Typographic poster, hero nhiều lớp (chữ sau, ảnh giữa, chữ trước), feeling curve, peak,
  fingerprint gate, kiểm tra bằng shoot.mjs.
- **frontend-design:** một điểm táo bạo (chữ GHÉ), không eyebrow viết HOA, không thẻ card, chữ sentence case.
- **Xung đột:** concept nói "không có ảnh"; người dùng yêu cầu dùng ảnh thật. Giải pháp: ảnh là **vật thể đặt giữa
  các lớp chữ** (hoặc nằm bên trong chữ số), không bao giờ làm nền phủ dưới chữ. Grammar cấm nền ảnh và scrim, nên vẫn giữ.
  Concept chỉ cho một hiệu ứng (chữ thu nhỏ); mình thêm đúng một act pin cho peak 90 giây, vì người dùng muốn peak đặc sắc.

## Layer contract của hero
| Lớp | Chất liệu | Chuyển động | Che khuất |
|---|---|---|---|
| Sau | "GH" trắng, 31vw | Lùi lên trái, thu nhỏ chậm | Nằm sau ảnh |
| Giữa | Bàn tay cầm ly giấy trắng, khung vòm | Rơi xuống, xoay nhẹ | Che phần phải chữ H |
| Trước | "É" trắng | Đi nhanh nhất sang phải | Đè lên mép trái dưới của ảnh |
| Không khí | Dải bảng giờ: giờ thật, ly kế tiếp | Đứng yên | Trên cùng |
| Chữ dẫn | Câu mô tả + nút | Mờ đi sớm | Góc dưới trái |

## Feeling curve
| Act | Cảm xúc | Nguyên nhân |
|---|---|---|
| Hero GHÉ | bị đánh thức | Chữ to hết cỡ, ly cà phê chen giữa chữ |
| Thực đơn | quyết nhanh | 6 dòng chữ lớn, chạm là lật màu |
| Tuỳ chọn + giờ | yên tâm | Giờ lấy tính từ giờ thật, thanh đặt luôn ở đáy |
| **90 giây (peak)** | hồi hộp rồi thở ra | Số đếm ngược to nửa màn, espresso chảy trong chữ số, nền xanh sang đen sang vàng |
| Bảng ly | thấy mình được xếp hàng | Ly của bạn lật vào bảng giờ tàu |
| Dòng cuối | xong việc | Chữ nhỏ nhất trang |

**Peak:** "Cuộn một cái là xem trọn 90 giây pha ly của mình, con số to bằng nửa màn hình." Span 2.4, lớn nhất trang.
**Tell-someone:** "Đó là cái web đặt cà phê mà ly của mình hiện lên bảng như bảng giờ tàu."

## Score
| Act | Device | Vì sao |
|---|---|---|
| Hero | pin 1.2 + parallax tự viết đọc `--sc-p` + pointer | Chữ thu nhỏ nhường chỗ (đúng concept) |
| Thực đơn + tuỳ chọn | flow + tương tác | Đọc và chạm, không trang trí |
| 90 giây | pin 2.4, đếm ngược tự viết | Peak |
| Bảng ly | flow + split-flap | Signature |
| Dòng cuối | flow | Kết thúc đảo ngược của grammar |

## Signature move
**Bảng ly kiểu bảng giờ tàu:** đặt xong, ly của bạn lật từng ký tự vào bảng, đếm ngược theo giờ thật; màu dòng là
trạng thái: xanh chờ, đen đang pha (90 giây cuối), vàng sẵn sàng lấy. "Ly quen" lưu trong máy, lần sau một chạm.

## Ảnh (Unsplash License, hotlink images.unsplash.com)
| Dùng ở | Ảnh | Tác giả |
|---|---|---|
| Hero, thực đơn | [A person holding a cup of coffee](https://unsplash.com/photos/a-person-holding-a-cup-of-coffee-in-their-hand-91sY2Ch6CT0) | personalgraphic.com |
| 90 giây, thực đơn | [Espresso pouring from portafilter](https://unsplash.com/photos/espresso-pouring-from-portafilter-So7cyDtlmls) | Nathan Dumlao |
| Bảng ly | [Modern lobby with elevators](https://unsplash.com/photos/modern-lobby-with-elevators-and-reception-desk-b08Pe9MV_eU) | Aalo Lens |
| Tuỳ chọn đá, thực đơn | [Dropping ice cube in cup](https://unsplash.com/photos/macro-photography-of-dropping-ice-cube-in-cup-BIeXZhg_7sw) | Kaffee Meister |
| Thực đơn | [Iced coffee with milk pouring](https://unsplash.com/photos/iced-coffee-with-milk-pouring-02O1bXB_fgk) | Empreinte |
| Thực đơn | [Person holding silver steel cup](https://unsplash.com/photos/person-holding-silver-steel-cup-sBS-Ufi0f1g) | Enis Yavuz |
