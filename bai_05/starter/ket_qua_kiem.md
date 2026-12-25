# Phiếu kết quả kiểm

Họ tên: Phạm Tuấn Linh
Lớp: CNTT2

# Phiếu ghi kết quả kiểm — Bài 05 (Ô Mưa Phùn)

## Bước 2: Tự kiểm bằng script (`python kiem_tra.py 5`)
- Số mục đạt: `81/81`
- Ghi chú lỗi/lần sửa (nếu có): Không có lỗi; CSS cột chân trang đã đạt yêu cầu và chạy lại đạt toàn bộ.

## Bước 3: Kiểm W3C & CSS Validator
- Trình kiểm HTML (Nu Html Checker — `starter/index.html`):
  - Số lỗi: `0`
  - Số cảnh báo: `0`
- Trình kiểm CSS (Jigsaw — `starter/css/style.css`):
  - Số lỗi: `0`
  - Số cảnh báo: `0`

## Bước 4: Chế độ thiết bị (390 px) & đối chiếu 768 px / 1280 px
- **390 px:**
  - Số thẻ sản phẩm mỗi dòng: `1` (tổng `8` dòng)
  - Số cột chân trang mỗi dòng: `2` (tổng `2` dòng)
  - Thanh cuộn ngang: `Không`
  - `width` của 1 cột `.footer-col` (tab Computed): `159 px`
- **768 px (đối chiếu `mau_768.png`):** `Khớp`
- **1280 px (đối chiếu `mau_1280.png`):** `Khớp`

## Bước 5: Độ ưu tiên CSS (CSS Specificity)
- **(a) Chuyển `.footer-col h2` lên đầu tệp CSS:**
  - Màu tiêu đề cột: `Trắng (#ffffff)`
  - Giải thích: `.footer-col h2` có độ ưu tiên `0-1-1` (1 lớp, 1 thẻ); quy tắc `h1, h2, h3` có `0-0-1` (0 lớp, 1 thẻ). Vì `.footer-col h2` có độ ưu tiên cao hơn nên màu trắng vẫn thắng dù quy tắc này nằm trước hay sau theo thứ tự nguồn.
- **(b) Vẫn ở đầu tệp, đổi bộ chọn thành `h2`:**
  - Màu tiêu đề cột: `Xanh mưa (#1f5f8b), màu rgb(31, 95, 139)`
  - Giải thích: Cả `h2` và quy tắc `h1, h2, h3` đều có độ ưu tiên `0-0-1` (0 lớp, 1 thẻ). Khi hai bộ chọn cùng độ ưu tiên, quy tắc `h1, h2, h3` nằm sau trong tệp sẽ ghi đè màu `#ffffff` ở đầu tệp theo cơ chế cascade, nên tiêu đề đổi sang xanh mưa.