# S10-B05 [Khá] Chân trang bốn cột và kiểm trang trên điện thoại cho Ô Mưa Phùn

- Mức độ: Khá (FAIR) · Thời gian dự kiến: 30 phút · Mức AI: AI-0 (tự làm, không nhờ AI viết mã, không nhờ AI tìm lỗi)
- Kiến thức: hộp linh hoạt nhiều dòng cho các cột; quy tắc theo vùng `.footer-col h2` thắng `h1, h2, h3`; độ ưu tiên của bộ chọn; chế độ thiết bị, trình kiểm W3C (Session 01; Session 05 Lesson 03; Session 07; Session 09 Lesson 03)

Tệp phát: `S10_B05.zip`, giải nén rồi mở thư mục `S10_B05/bai_05` (link tải gắn trên LMS)

## 1. Bối cảnh

Ô Mưa Phùn là cửa hàng trực tuyến nhỏ bán ô, áo mưa và đồ đi mưa cho sinh viên ở ký túc xá. Trang chủ đã có phần đầu trang và lưới tám sản phẩm. Còn thiếu chân trang đủ thông tin mua hàng: nền xanh đậm, bốn cột; màn hình rộng thì bốn cột một hàng, hẹp thì cột xuống dòng. Làm xong, bạn kiểm cả trang ở bề rộng điện thoại trước khi bàn giao. Cửa hàng và mọi tên trong bài là hư cấu.

## 2. Bạn nhận được

- `starter/index.html`: trang đủ nội dung và tên lớp, đã nhúng phông và nối `css/style.css`.
- `starter/css/style.css`: đã có bộ nhận diện, phần đầu trang, thẻ sản phẩm và lưới tám thẻ. Giữ nguyên, viết tiếp ở cuối tệp.
- `starter/images/`: 8 ảnh sản phẩm.
- `starter/ket_qua_kiem.md`: phiếu ghi kết quả kiểm (bước 2 đến 5).
- `ban_giao_thiet_ke/thiet_ke.md`: bản bàn giao của người thiết kế. Chỉ đọc.
- `kiem_tra.py`: script tự kiểm (cần thư mục `cong_cu` nằm cạnh `bai_05`).
- `mau/mau_390.png`, `mau/mau_768.png`, `mau/mau_1280.png`: ảnh mẫu cả trang.

## 3. Việc cần làm

1. Viết bảy quy tắc theo các dòng Site Footer, Footer Columns, Footer Col, tiêu đề cột, danh sách cột, liên kết cột, Copyright của mục 4 trong `thiet_ke.md`. Footer Col dùng cùng cách co giãn như thẻ sản phẩm, với kích thước cơ sở 150px. Tiêu đề cột là `h2`, đang nhận màu xanh mưa từ quy tắc `h1, h2, h3` (xanh mưa trên nền chân trang chỉ đạt 1,85 : 1, gần như không đọc được). Quy tắc `.footer-col h2` phải thắng quy tắc đó; vì sao thắng thì bạn trả lời ở bước 5.
2. Chạy `python kiem_tra.py 5`, sửa tới khi mọi mục đạt. Ghi số mục đạt vào phiếu `starter/ket_qua_kiem.md`.
3. Gửi `index.html` tới trình kiểm W3C (`https://validator.w3.org/nu/`, chọn "file upload") và `css/style.css` tới trình kiểm CSS (`https://jigsaw.w3.org/css-validator/`, mục "by file upload"). Ghi số lỗi, số cảnh báo vào phiếu.
4. Chế độ thiết bị ở **390 px**: đếm thẻ mỗi dòng, cột chân trang mỗi dòng, xem có thanh cuộn ngang không; chọn một cột chân trang, ngăn Computed, đọc `width`. Ghi vào phiếu. Ở 768 px và 1280 px chỉ nhìn so với ảnh mẫu, không cần đo.
5. Câu hỏi về độ ưu tiên. Thử rồi trả lại như cũ: (a) chuyển quy tắc `.footer-col h2` lên **đầu** tệp CSS, tiêu đề cột màu gì? (b) vẫn để ở đầu tệp, đổi bộ chọn thành `h2`, tiêu đề cột màu gì? Giải thích cả hai bằng số lớp và số thẻ của từng bộ chọn. Ghi vào phiếu.

## 4. Kết quả mong đợi

Ở 390 px chân trang 2 cột mỗi dòng (hai dòng); ở 768 px và 1280 px bốn cột một hàng. `python kiem_tra.py 5` báo mọi mục đạt. Bảng dưới là số đo trên lời giải mẫu (trình duyệt nhân Chromium bản 157 và Nu Html Checker):

| Việc kiểm | Kết quả của trang đạt |
|---|---|
| `python kiem_tra.py 5` | Mọi mục đạt |
| Trình kiểm W3C, HTML | 0 lỗi, 0 cảnh báo |
| Trình kiểm CSS | 0 lỗi |
| 390 px | 1 thẻ mỗi dòng (8 dòng), thẻ rộng 342 px; chân trang 2 cột mỗi dòng (2 dòng), cột rộng 159 px; không cuộn ngang |
| 768 px | 2 thẻ mỗi dòng (4 dòng), thẻ rộng 348 px; chân trang 4 cột một hàng, cột rộng 162 px; không cuộn ngang |
| 1280 px | 4 thẻ mỗi dòng (2 dòng), thẻ rộng 290 px; chân trang 4 cột một hàng, cột rộng 290 px; không cuộn ngang |

Ở điện thoại (390 px):

![Giao diện mẫu cả trang, 390 px](mau/mau_390.png)

Ở máy tính bảng (768 px):

![Giao diện mẫu cả trang, 768 px](mau/mau_768.png)

Ở máy tính (1280 px):

![Giao diện mẫu cả trang, 1280 px](mau/mau_1280.png)

## 5. Tự kiểm trước khi nộp

- `python kiem_tra.py 5` (bước 2), trình kiểm W3C (bước 3), chế độ thiết bị ở 390 px (bước 4).
- Phiếu `ket_qua_kiem.md` ghi số bạn đo thật, không chép bảng ở mục 4.

Cách mở Terminal để chạy script:

1. VS Code: File > Open Folder, chọn thư mục `bai_05`.
2. Chọn Terminal > New Terminal.
3. Gõ lệnh rồi Enter. Windows báo không có `python` thì thử `py kiem_tra.py 5`; macOS thử `python3 kiem_tra.py 5`.

Lỗi thường gặp:

- `flex: 1;` cho cột: kích thước cơ sở 0, ở 390 px bốn cột chen một hàng, mỗi cột chỉ còn 67,5 px, chữ gãy từng từ.
- `width: 25%;` cho cột: bốn phần 25% cộng ba khoảng cách 24 px rộng hơn 100%, cột thứ tư xuống dòng một mình.
- Kéo hẹp cửa sổ thay cho chế độ thiết bị: cửa sổ máy tính có giới hạn bề rộng tối thiểu, không xuống được 390 px.

## 6. Nộp bài

Đẩy thư mục bài lên kho GitHub tên `[Tên lớp]_IT104_S10_B05` (ví dụ `CNTT1_IT104_S10_B05`). Ở gốc kho có thư mục `starter` gồm `index.html`, `css/style.css`, `images/`, `ket_qua_kiem.md`. Dán link kho vào ô nộp bài trên LMS. Mở kho công khai hoặc cấp quyền xem cho giảng viên.
