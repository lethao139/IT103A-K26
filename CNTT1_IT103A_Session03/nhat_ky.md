# Nhật ký giữ - sửa - loại bỏ: phần mở rộng "Câu hỏi thường gặp"

Họ tên: Lê Minh Thảo
Lớp: CNTT1


| Đoạn mã AI viết | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| Tiêu đề của mục "Câu hỏi thường gặp" | Giữ | Cùng cấp với mục "Đăng ký" | Script: mục "Dàn ý của trang khớp với đề" đạt |
| Khối `<div class="faq">` và thuộc tính `style="..."` bọc quanh mục | Loại bỏ | Dùng thẻ bố cục/CSS ngoài phạm vi Session 01; quy định cấm CSS kể cả thuộc tính `style` | W3C validator báo lỗi thuộc tính trình bày; mục 5 quy định kỹ thuật cấm `style` |
| Thẻ `<details><summary>` để gấp/mở từng câu hỏi | Loại bỏ | Thẻ không có trong kiến thức 4 lesson Session 01 | Đối chiếu Lesson 01–04; thay bằng cặp `h3` + `p` |
| Ba câu hỏi dùng `<h2>` | Sửa | Câu hỏi là mục con của mục lớn "Câu hỏi thường gặp", dùng `h2` sẽ nhảy bậc/lặp cấp | Sửa thành `<h3>`; chạy lại script: mục "Dàn ý của trang khớp với đề" đạt |
| Ba mục con `<h3>` câu hỏi kèm đoạn `<p>` trả lời, đặt sau mục "Đăng ký" và trước `<hr>` | Giữ | Đúng cấp tiêu đề, mỗi câu trả lời là một đoạn riêng, đúng vị trí, chỉ dùng thẻ Session 01 | Script đạt mọi mục; W3C không lỗi, không cảnh báo; xem ở 390 px không cuộn ngang |

## Câu lệnh đã gửi cho AI

Viết giúp phần mã HTML cho mục lớn "Câu hỏi thường gặp" gồm 2 đến 3 câu hỏi, mỗi câu hỏi là một mục con kèm một đoạn trả lời, đặt sau mục "Đăng ký" và trước đường kẻ ngang cuối trang; chỉ dùng kiến thức Session 01, không CSS, không JavaScript.