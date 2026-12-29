# Phiếu kết quả đo trang cũ

Họ tên: Le Thao
Lớp: CNTT1
Trình duyệt và phiên bản (chrome://version hoặc edge://version): Microsoft Edge 159.0.4402.78

| Việc đo (chế độ thiết bị, 390 px) | Kết quả bạn thấy |
|---|---|
| Trang cũ, chưa có thẻ viewport: thẻ Console gõ `innerWidth` (bề rộng trang dựng) | 980 px |
| Sau khi thêm thẻ viewport, trước khi xóa Bố cục cũ: trang rộng bao nhiêu (gõ `document.documentElement.scrollWidth`); khối nào thò ra mép phải | 512 px; khung lọc 240 px và thẻ 200 px làm phần tử vượt mép phải |
| Cùng lúc đó: chiều cao một liên kết menu và nút "Thêm vào giỏ" (rê chuột trong thẻ Elements) | Liên kết menu khoảng 22,4 px vì là chữ nội tuyến có thể bị bẻ dòng; nút "Thêm vào giỏ" khoảng 25 px |
| Sau khi làm xong bài: `innerWidth` và `document.documentElement.scrollWidth` ở 390 px | `innerWidth`: 390 px; `document.documentElement.scrollWidth`: 390 px |
