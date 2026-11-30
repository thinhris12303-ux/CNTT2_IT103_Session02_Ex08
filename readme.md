# BÀI LÀM IT103 – SESSION 02 – EX08

---

# KHU VỰC REPORT

## Bước 1: Gán tầng chữ & Tính Line-height

Quy tắc `line-height`:
- H1, H2, H3 (> 16px): hệ số `1.2` đến `1.35`, làm tròn thành số nguyên `px`.
- Body (16px), Caption (12px): hệ số `1.4` đến `1.6`, làm tròn thành số nguyên `px`.

### 8 dòng nội dung hóa đơn & Tầng chữ
1. **Tổng thanh toán — 68.400đ** → **H1 (32px)**: nổi bật nhất để Quỳnh nhìn thấy tổng tiền ngay lần đầu.
2. **Cước 12 km — 57.000đ** → **Body (16px)**: khoản mục dòng tiền, 1 dòng, tên căn trái, số căn phải.
3. **Phụ phí giờ cao điểm x1.2 — +11.400đ** → **Body (16px)**: khoản mục dòng tiền, 1 dòng, tên căn trái, số căn phải.
4. **Lộ trình: 85 Hàng Nón đến Sân bay Nội Bài** → **Body (16px)**: tối đa 2 dòng, dài hơn cắt `...`.
5. **Tên tài xế: Lê Quang Minh** → **Body (16px)**: thông tin chuyến đi rõ ràng, dễ dò.
6. **Biển số xe: 30K-108.01** → **H3 (20px)** (kết hợp font Monospace): mã định danh quan trọng cần tách bạch ký tự.
7. **Mã chuyến: GR-20108K** → **H3 (20px)** (kết hợp font Monospace): mã định danh đối chiếu với tin nhắn.
8. **Ghi chú: Hóa đơn điện tử đã gửi về email của bạn** → **Caption (12px)**: thông tin phụ, tối đa 2 dòng, dài hơn cắt `...`.

### Phép tính Line-height từng tầng (làm tròn số nguyên `px`)
- **H1 (`32px`)**: chọn hệ số `1.25` → $32 \times 1.25 = 40\text{px}$ (nằm trong khoảng $38.4\text{px} - 43.2\text{px}$).
- **H2 (`24px`)**: chọn hệ số `1.25` → $24 \times 1.25 = 30\text{px}$ (nằm trong khoảng $28.8\text{px} - 32.4\text{px}$).
- **H3 (`20px`)**: chọn hệ số `1.3` → $20 \times 1.3 = 26\text{px}$ (nằm trong khoảng $24\text{px} - 27\text{px}$).
- **Body (`16px`)**: chọn hệ số `1.5` → $16 \times 1.5 = 24\text{px}$ (nằm trong khoảng $22.4\text{px} - 25.6\text{px}$).
- **Caption (`12px`)**: chọn hệ số `1.5` → $12 \times 1.5 = 18\text{px}$ (nằm trong khoảng $16.8\text{px} - 19.2\text{px}$).

---

## Bước 3: Kiểm tra mã định danh (Biển số & Mã chuyến)

- **Dữ liệu kiểm tra:**
  - Biển số xe: `30K-108.01`
  - Mã chuyến: `GR-20108K`
- **Đếm ký tự dễ nhầm (`0`, `O`, `1`, `I`) trong mã chuyến `GR-20108K`:**
  - Trong chuỗi `GR-20108K` có **3 ký tự dễ nhầm**:
    - `0` (số không) xuất hiện **2 lần** (tại vị trí thứ 5 và thứ 7: `20108K`), dễ nhầm với chữ `O` in hoa.
    - `1` (số một) xuất hiện **1 lần** (tại vị trí thứ 6: `20108K`), dễ nhầm với chữ `I` in hoa hoặc `l` thường.
    - Chữ `O` và chữ `I` xuất hiện **0 lần**.
- **Lưu ý hiển thị:** Dùng font **Monospace** (ví dụ `JetBrains Mono` / `Space Mono`), in hoa, giãn nhẹ khoảng cách ký tự (`letter-spacing`) và đặt tách biệt để tránh đọc nhầm khi đối chiếu với tin nhắn.

---

## Bước 4: Áp dụng cho màn hình ứng dụng thực tế

- **Mình đã áp dụng ở đâu:** Mình áp dụng cho màn hình **Chi tiết đơn đặt đồ ăn / Hóa đơn giao hàng** trong ứng dụng đặt đồ ăn (ví dụ: ShopeeFood / GrabFood — dựng lại cấu trúc không dùng logo hay ảnh có bản quyền).
- **Mình đã áp dụng ở đâu:** Mình gán 4 nội dung thật vào 4 tầng chữ gồm **Tổng thanh toán (`89.000đ` - H1 `32px`, line-height `40px`)**, **Tên món & phí giao hàng (Body `16px`, line-height `24px`)**, **Mã đơn hàng `FD-90418B` (H3 `20px`, Monospace, line-height `26px`)**, và **Ghi chú giao hàng (Caption `12px`, line-height `18px`)**.

---
---

# KHU VỰC DESIGN (HƯỚNG DẪN DỰNG TRÊN FIGJAM)

## 1. Thiết lập khung & lưới (Grid) trên FigJam
- **Khung màn hình (Frame / Rectangle):** `375px` (rộng) x `812px` (cao), nền sáng `#FFFFFF` hoặc `#F8FAFC`.
- **Lưới dọc (Columns) bằng các dải hình chữ nhật mờ (`rgba(59, 130, 246, 0.12)`):**
  - Số cột: `4` cột
  - Lề trái / phải (Margin): `16px` mỗi bên
  - Rãnh giữa các cột (Gutter): `12px`
  - Chiều rộng mỗi cột: $(375 - 16 \times 2 - 12 \times 3) / 4 = 76.75\text{px}$ (hoặc đặt `16px` lề, `12px` rãnh, `4` cột đều nhau trên FigJam).
- **Ghi số đo (px) cạnh phần tử:** Ghi rõ các thông số `375px`, `812px`, margin `16px`, gap/khoảng cách dòng, cỡ chữ, độ đậm, line-height và mã màu ngay cạnh từng khối trên bảng FigJam.

## 2. Bộ font & màu sắc gợi ý
- **Họ font chính (tối đa 2 họ):** `Inter` (hoặc `Plus Jakarta Sans`) — hỗ trợ đầy đủ dấu tiếng Việt và hiển thị rõ ở cỡ `12px`.
- **Font Monospace (mã định danh):** `JetBrains Mono` (hoặc kiểu chữ đơn cách gần nhất trên FigJam) cho `30K-108.01` và `GR-20108K`.
- **Độ đậm (Weight):**
  - `H1` (`68.400đ`): `Bold (700)`, màu nhấn `#0F172A` (hoặc xanh nổi bật `#0D9488` / `#111827`).
  - `Body` (khoản mục & thông tin): `Regular (400)` cho nhãn/mô tả, `Medium (500)` hoặc `SemiBold (600)` cho số tiền/tên tài xế/lộ trình, màu `#1E293B`.
  - `H3` (`30K-108.01`, `GR-20108K`): `SemiBold (600)` hoặc `Bold (700)`, font Monospace, màu `#0F172A`, đặt trong khối/hàng tách biệt.
  - `Caption` (`12px`): `Regular (400)`, màu phụ `#64748B`.

## 3. Bố cục các khối bên trong khung `375 x 812`
1. **Khối Tổng thanh toán (Nổi bật nhất – H1 `32px` / `lh 40px`):**
   - Nhãn `Tổng thanh toán` căn lề trái (`Body 16px`), giá trị `68.400đ` căn lề phải (`H1 32px`, `Bold`) thẳng hàng ngang.
2. **Khối Dòng tiền (Mỗi khoản mục 1 dòng, tên căn trái — số căn phải thẳng lề phải):**
   - Hàng 1: `Cước 12 km` (trái, `Body 16px`) — `57.000đ` (phải, `Body 16px`)
   - Hàng 2: `Phụ phí giờ cao điểm x1.2` (trái, `Body 16px`) — `+11.400đ` (phải, `Body 16px`)
3. **Khối Mã định danh (H3 `20px` / `lh 26px`, Monospace):**
   - `Biển số xe`: `30K-108.01`
   - `Mã chuyến`: `GR-20108K` (phóng to/nhấn mạnh rõ từng ký tự `0` và `1`).
4. **Khối Thông tin chuyến & Ghi chú:**
   - `Tên tài xế`: `Lê Quang Minh` (`Body 16px` / `lh 24px`)
   - `Lộ trình`: `85 Hàng Nón đến Sân bay Nội Bài` (`Body 16px` / `lh 24px`, tối đa 2 dòng, quá dài cắt `...`)
   - `Ghi chú`: `Hóa đơn điện tử đã gửi về email của bạn` (`Caption 12px` / `lh 18px`, tối đa 2 dòng, quá dài cắt `...`)
5. **Khung phụ Bước 4 (Ứng dụng thực tế):**
   - Dựng thêm 1 khung màn hình mẫu bên cạnh (không dùng logo/ảnh bản quyền) với tối thiểu 4 nội dung thật thuộc 4 tầng khác nhau và ghi chú đầy đủ thông số bên cạnh.