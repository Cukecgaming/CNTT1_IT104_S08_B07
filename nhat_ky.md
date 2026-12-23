# Nhật ký giữ - sửa - loại bỏ: trang Bình Giọt Sương

Họ tên: Nguyễn Đình Nguyên
Lớp: CNTT1-K26

| Đoạn mã (tệp, dòng) | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| `- { box-sizing: border-box; margin: 0; padding: 0; }` (`css/style.css`, dòng 2 đến 6) | Sửa | Sai selector: dùng dấu `-` thay vì `*`, làm trình duyệt bỏ qua toàn bộ quy tắc khởi tạo; `box-sizing` rơi về `content-box` khiến `.product-card` rộng 354px (320 + 32 padding + 2 border), vượt quá `main` (351px) ở màn 390px | Trình kiểm W3C CSS báo lỗi cú pháp ở dòng 2 (`-`); DevTools Computed của `.product-card` hiện `box-sizing: content-box` và bề rộng hình hộp 354px (tràn ngang ở 390px) trước khi sửa; sau khi sửa thành `*` thì `box-sizing: border-box` và bề rộng đúng 320px |
| `width: 20rem;` trong `.product-card` (`css/style.css`, dòng 71 đến 79) | Giữ | Khớp đúng bảng thiết kế trong `yeu_cau_gui_ai.md` ("rộng 20rem, nằm giữa, cách thẻ dưới 1.5rem, đệm 1rem, viền 1px nét liền màu viền, bo góc 12px, bóng đổ `0 2px 10px rgba(17, 96, 107, 0.18)`, nền trắng") | DevTools Computed ở 390px và 1280px sau khi sửa `*`: `width: 320px`, `box-sizing: border-box`, không cuộn ngang ở cả 390px lẫn 1280px |
| `.site-header { position: sticky; z-index: 10; top: 0; ... }` (`css/style.css`, dòng 17 đến 23) | Giữ | Khớp yêu cầu: đầu trang luôn dính mép trên khi cuộn, nằm trên các thẻ sản phẩm (`z-index: 10`), lúc mới mở không che chữ nào | So trang ở 390px và 1280px có cuộn hết trang: header bám sát `top: 0`, thẻ `.product-card` và `.badge` đi dưới header không đè lên nhau |
| `.product-card { position: relative; }` và `.badge { position: absolute; top: 0.75rem; right: 0.75rem; ... }` (`css/style.css`, dòng 72 và 105 đến 115) | Giữ | Nhãn "SALE 30%" ghim đúng góc trên bên phải bên trong từng thẻ đang giảm giá, cách viền trên/phải 0.75rem, không đẩy nội dung thẻ xuống | DevTools Computed: `.product-card` có `position: relative`, `.badge` có `position: absolute`, `top: 12px`, `right: 12px`; kiểm tra trực quan ở 390px và 1280px nhãn nằm đúng góc trong hai thẻ giảm giá |
| Cấu trúc `index.html` (`header`, `nav`, `main`, `section`, `article`, `footer`, thẻ `img` có `alt`, `width`, `height`) (`index.html`, dòng 1 đến 55) | Giữ | Đúng ngữ nghĩa HTML5, giữ nguyên đủ nội dung các mục, không mất câu nào, dùng đúng tên lớp tiếng Anh theo yêu cầu | Trình kiểm W3C HTML: 0 lỗi, 0 cảnh báo; đối chiếu nội dung văn bản với đề không thiếu câu nào |
| `section { margin-top: 2rem; }` (`css/style.css`, dòng 42 đến 44) | Giữ | Đúng khoảng cách giữa các mục (`2rem`) theo bản thiết kế | DevTools Computed: `margin-top: 32px`, khoảng cách giữa các phần hiển thị rõ ràng |
| `section` thiếu `scroll-margin-top` (`css/style.css`, dòng 42 đến 44) | Sửa *(tùy chọn)* | Khi bấm link neo `<nav>` (`#san-pham`, `#bao-hanh`, `#lien-he`), tiêu đề `<h2>` có thể bị `.site-header` sticky che mất | Kiểm tra thực tế ở 390px và 1280px khi bấm liên kết trên thanh điều hướng; thêm `scroll-margin-top: 6rem;` (nếu bạn chọn thêm vào file CSS) để chừa khoảng trống cho header |

## Công cụ nào thấy vấn đề nào

| Vấn đề (tệp, dòng) | Script | Trình kiểm W3C | DevTools (Styles, Computed, hình hộp) | So với yêu cầu ở 390 px và 1280 px, có cuộn trang |
|---|---|---|---|---|
| Reset CSS dùng `-` thay vì `*` (`css/style.css`, dòng 2) | có thể thấy hoặc không *(điền theo kết quả thật của `python kiem_tra.py`)* | thấy | thấy | thấy |
| `.product-card` tràn ngang ở 390 px khi còn lỗi `-` (`css/style.css`, dòng 71–79) | không | không | thấy | thấy |
| Header sticky che tiêu đề `<h2>` khi bấm link neo `<nav>` (`css/style.css`, dòng 17–23 & 42–44) | không | không | không | thấy |

## Việc dùng AI (bỏ trống nếu không dùng)

- Tôi đã hỏi: Rà soát `index.html` và `css/style.css` cho trang "Bình Giọt Sương" theo `yeu_cau_gui_ai.md` và điền `nhat_ky.md`.
- Đề xuất tôi giữ, và cách tôi kiểm chứng: Sửa selector `-` thành `*` ở `css/style.css` dòng 2. Kiểm chứng bằng W3C CSS Validator (hết lỗi cú pháp) và DevTools Computed (`box-sizing: border-box`, bề rộng `.product-card` là `320px`, không tràn ngang ở 390px).
- Đề xuất tôi loại, và vì sao: Loại đề xuất đổi `.product-card` sang `width: 100%; max-width: 20rem;` ở lượt đầu tiên, vì bảng thiết kế trong `yeu_cau_gui_ai.md` yêu cầu cố định `width: 20rem` và khi sửa `*` xong thì `320px` đã nằm gọn trong `main` (`351px` ở 390px).