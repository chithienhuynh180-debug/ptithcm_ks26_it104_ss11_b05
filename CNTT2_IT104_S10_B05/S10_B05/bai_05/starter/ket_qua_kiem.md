# Phiếu kết quả kiểm

Họ tên: Huỳnh Chí Thiện
Lớp: D26TXCN03-N
Trình duyệt và phiên bản (chrome://version hoặc edge://version): ...

| Việc kiểm | Kết quả bạn thấy |
|---|---|
| `python kiem_tra.py 5` (số mục đạt) | 81/81 mục đạt |
| Trình kiểm W3C, tệp `index.html` (số lỗi, số cảnh báo) | 0 lỗi, 0 cảnh báo |
| Trình kiểm CSS của W3C, tệp `css/style.css` (số lỗi) | 0 lỗi |
| 390 px: số thẻ sản phẩm mỗi dòng; số cột chân trang mỗi dòng; có phải cuộn ngang không | 1 thẻ sản phẩm mỗi dòng, 2 cột chân trang mỗi dòng, không phải cuộn ngang |
| 390 px: bề rộng một cột chân trang (ngăn Computed, mục width) | 159px |
| Độ ưu tiên (a): `.footer-col h2` viết ở đầu tệp thì tiêu đề cột màu gì, vì sao | màu trắng #ffffff. `.footer-col h2` có 1 lớp 1 thẻ, `h2` có 0 lớp 1 thẻ, nên `.footer-col h2` ưu tiên cao hơn, đứng đầu tệp vẫn thắng |
| Độ ưu tiên (b): thay bằng `h2` viết ở đầu tệp thì tiêu đề cột màu gì, vì sao | màu xanh mưa #1f5f8b. hai bộ chọn đều 0 lớp 1 thẻ, bằng nhau nên quy tắc viết sau (`h1, h2, h3`) thắng |
