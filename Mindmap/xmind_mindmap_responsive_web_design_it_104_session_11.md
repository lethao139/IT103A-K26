# CSS Layout (02): Responsive Web Design

## 1. Lesson 01 - Responsive và Viewport
### Khái niệm cốt lõi
- 1 tệp HTML + 1 tệp CSS vừa mọi màn hình (đo ở 390px, 768px, 1280px)
- Tránh làm 2 trang riêng (2 bản mã, sửa 2 nơi)
### Thẻ Viewport Meta (trong `<head>`)
- Cú pháp: `<meta name="viewport" content="width=device-width, initial-scale=1.0">`
- `width=device-width`: bề rộng bố cục bằng bề rộng màn hình
- `initial-scale=1.0`: tỷ lệ ban đầu bằng 1 (không phóng, không thu)
- **[BẪY TRẮC NGHIỆM] Bỏ thẻ viewport trên điện thoại 390px**: Tự dựng rộng `980 px`, thu nhỏ hệ số `0.398`, chữ 16px còn `6.4 px`
- **[BẪY TRẮC NGHIỆM] Bỏ thẻ trên PC cửa sổ hẹp 390px**: Vẫn rộng `390 px`, hệ số `1`
- **[BẪY] `width=1024`**: Khóa cứng 1024px, bị thu nhỏ hệ số `0.381`
### Kích thước tương đối (Fluid Layout)
- `%`: tính theo hộp chứa cha
- `rem`: tính theo cỡ chữ gốc
- `vw`: bằng 1% bề rộng khung nhìn (viewport)
### Ảnh co giãn (`img`)
- Quy tắc chuẩn: `max-width: 100%; height: auto;`
- `width`, `height` trên thẻ `<img>`: Báo trước tỷ lệ, giữ chỗ trước khi ảnh tải (tránh nhảy bố cục)
- **[BẪY] `width: 100%; height: 300px;`**: Làm méo ảnh vì bỏ tỷ lệ gốc
- **[BẪY] `width: 600px; height: auto;`**: Gây cuộn ngang trên điện thoại 390px

## 2. Lesson 02 - Media Query và Breakpoints
### Cú pháp `@media`
- Chuẩn: `@media screen and (max-width: 767px) { ... }`
- `screen`: loại màn hình (có thể bỏ gọn thành `@media (max-width: 767px)`)
- `and`: nối nhiều điều kiện (tất cả phải cùng đúng)
- Không được đặt lồng khối `@media` trong nhau
### Toán tử & điều kiện
- `max-width: 767px`: áp dụng khi bề rộng ≤ 767px
- `min-width: 768px`: áp dụng khi bề rộng ≥ 768px
- Khoảng: `(min-width: 768px) and (max-width: 1023px)`
- **[BẪY TRẮC NGHIỆM] Thiếu đơn vị (`max-width: 768`)**: Điều kiện không hợp lệ, bỏ qua cả khối (trình duyệt không báo console)
### Breakpoints chuẩn môn học
- Hai mốc chính: `768 px` và `1024 px` (khớp Session 12 và `md`, `lg` của Tailwind)
- Chế độ thiết bị (Device Mode): `F12` -> `Ctrl+Shift+M` -> chọn `Responsive`
### Thứ tự ưu tiên
- **[BẪY TRẮC NGHIỆM] `@media` KHÔNG tăng độ ưu tiên**
- Phải đặt khối `@media` ở **CUỐI tệp CSS** (nếu đặt trước quy tắc gốc sẽ bị quy tắc sau đè mất)

## 3. Lesson 03 - Mobile-first và Desktop-first
### Desktop-first (Ưu tiên máy tính)
- Quy tắc gốc ngoài truy vấn dành cho màn hình rộng
- Dùng `max-width` sửa dần cho màn hẹp hơn (hẹp nhất đặt cuối)
- Thứ tự: Gốc (1280px) -> `@media (max-width: 1023px)` -> `@media (max-width: 767px)`
### Mobile-first (Khuyến nghị của môn)
- Quy tắc gốc ngoài truy vấn dành cho điện thoại (`flex-basis: 100%`)
- Dùng `min-width` mở rộng dần khi màn lớn hơn (lớn nhất đặt cuối)
- Thứ tự: Gốc (390px) -> `@media (min-width: 768px)` (48%) -> `@media (min-width: 1024px)` (23%)
- Ưu điểm: Nếu không có `@media` nào chạy, trang vẫn hiển thị dùng được trên điện thoại (1 cột)
### Lỗi & Bẫy trắc nghiệm
- **[BẪY] Đảo thứ tự `min-width` (`1024px` trước `768px`)**: Ở 1280px cả hai khớp, `48%` viết sau thắng -> chỉ có **2 thẻ/dòng** thay vì 4
- **[BẪY] Trộn `max-width: 639px` & `min-width: 768px` (không có gốc)**: Hở khoảng `640–767 px`, `flex-basis` về `auto`
- **[BẪY] Dùng `flex-basis: 300px` cố định**: Không chia đều 1, 2, 4 cột được (dễ bị rớt 3 + 1)

## 4. Tổng kết & Chuẩn bị Session 12
### Bảng quyết định nhanh
- Trang vừa điện thoại -> Thẻ `viewport` trong `<head>`
- Ảnh không tràn, giữ tỷ lệ -> `img { max-width: 100%; height: auto; }`
- Giữ chỗ cho ảnh khi đang tải -> `width`, `height` trên thẻ `<img>`
- Cột lưới co giãn -> Dùng `flex-basis` theo `%` (`100%`, `48%`, `23%`)
### Lưu ý sang Session 12
- Thực hành trang bán hàng Mobile-first
- Điều hướng cột dọc trên điện thoại, lưới sản phẩm `1 / 2 / 4` cột
- Vùng chạm (touch target) tối thiểu `44 px`