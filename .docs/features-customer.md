# 👤 Chức Năng Khách Hàng (Customer)

## 1. 🏠 Trang Chủ

- Hiển thị banner/slider quảng cáo (Swiper)
- Danh sách danh mục sản phẩm
- Sản phẩm nổi bật (`isFeatured: true`)
- Sản phẩm mới nhất (sort `createdAt` desc)
- Sản phẩm bán chạy (sort `totalSold` desc)

---

## 2. 🔍 Tìm Kiếm & Lọc Sản Phẩm

- Tìm kiếm theo tên sản phẩm (full-text search)
- Lọc theo danh mục
- Lọc theo khoảng giá (min - max)
- Lọc theo chất liệu (vàng, bạc, đá quý...)
- Lọc theo đánh giá (≥ 4 sao...)
- Sắp xếp theo:
  - Giá tăng dần / giảm dần
  - Mới nhất
  - Bán chạy nhất
  - Đánh giá cao nhất
- Phân trang kết quả

---

## 3. 📦 Trang Sản Phẩm

### Danh Sách Sản Phẩm
- Hiển thị dạng grid/list
- Hiển thị ảnh, tên, giá, đánh giá
- Badge: "Mới", "Sale", "Bán chạy"
- Phân trang

### Chi Tiết Sản Phẩm
- Gallery ảnh sản phẩm (có thể zoom)
- Thông tin chi tiết (tên, mô tả, chất liệu...)
- Chọn variant (Size, Màu sắc, Chất liệu)
  - Tự động cập nhật giá theo variant đã chọn
  - Hiển thị tồn kho của từng variant
  - Disable variant hết hàng (có gạch ngang)
  - Hiển thị ảnh riêng của SKU nếu có
- Chọn số lượng
- Nút "Thêm vào giỏ" / "Mua ngay"
- Nút yêu thích
- Sản phẩm liên quan (cùng danh mục)
- Xem đánh giá sản phẩm (có phân trang)

---

## 4. 🛒 Giỏ Hàng

> Sử dụng **Zustand + localStorage** — không mất khi tắt trình duyệt

- Thêm sản phẩm vào giỏ (phân biệt theo `skuId`)
- Xóa từng sản phẩm khỏi giỏ
- Cập nhật số lượng (tăng/giảm)
- Xem tổng tiền tạm tính
- Hiển thị số lượng item trên icon giỏ hàng (Navbar)
- Sidebar giỏ hàng (drawer) hoặc trang riêng
- Chuyển sang trang thanh toán

---

## 5. ❤️ Yêu Thích (Wishlist)

- Thêm/xóa sản phẩm yêu thích (toggle)
- Yêu cầu đăng nhập — nếu chưa đăng nhập hiển thị modal login
- Xem trang danh sách sản phẩm yêu thích
- Thêm trực tiếp từ wishlist vào giỏ hàng

---

## 6. 💳 Thanh Toán (Checkout)

### Bước 1 — Thông Tin Giao Hàng
- Chọn địa chỉ đã lưu hoặc nhập địa chỉ mới
- Nhập ghi chú đơn hàng

### Bước 2 — Phương Thức Thanh Toán
- **Stripe** — Thanh toán thẻ quốc tế (Visa, Mastercard)
- **COD** — Thanh toán khi nhận hàng

### Bước 3 — Xác Nhận
- Xem tóm tắt đơn hàng
- Áp dụng mã giảm giá (coupon)
- Xem tổng thanh toán (subtotal + ship - discount)
- Xác nhận đặt hàng
- Nhận email xác nhận đơn hàng (Nodemailer)

---

## 7. 📋 Quản Lý Đơn Hàng

- Xem lịch sử đơn hàng (có phân trang)
- Xem chi tiết từng đơn hàng:
  - Danh sách sản phẩm đã mua
  - Địa chỉ giao hàng
  - Phương thức thanh toán
  - Tổng tiền
- Theo dõi trạng thái đơn hàng theo timeline:

| Trạng thái | Mô tả |
|-----------|-------|
| `pending` | Chờ xác nhận |
| `confirmed` | Đã xác nhận |
| `processing` | Đang chuẩn bị hàng |
| `shipped` | Đang giao hàng |
| `delivered` | Đã giao hàng |
| `cancelled` | Đã hủy |

- Hủy đơn hàng (chỉ khi trạng thái `pending`)

---

## 8. ⭐ Đánh Giá Sản Phẩm

- Đánh giá sản phẩm (1-5 sao)
- Viết nhận xét
- Upload ảnh đánh giá (Uploadthing)
- Chỉ đánh giá sản phẩm đã mua (`isVerifiedPurchase: true`)
- Xem đánh giá của người khác (có phân trang, lọc theo sao)
- Like đánh giá hữu ích
- Xem phản hồi của shop

---

## 9. 🔐 Tài Khoản

### Đăng Ký / Đăng Nhập
- Đăng ký tài khoản mới (email + password)
- Đăng nhập bằng email/mật khẩu
- Đăng nhập bằng **Google** (OAuth via next-auth)
- Quên mật khẩu — gửi link reset qua email
- Đặt lại mật khẩu

### Thông Tin Cá Nhân
- Xem & cập nhật họ tên, số điện thoại
- Upload/thay đổi ảnh đại diện (Uploadthing)
- Đổi mật khẩu

### Địa Chỉ Giao Hàng
- Xem danh sách địa chỉ đã lưu
- Thêm địa chỉ mới
- Sửa địa chỉ
- Xóa địa chỉ
- Đặt địa chỉ mặc định

### Cài Đặt Giao Diện
- Chuyển đổi **Dark/Light Mode**
- Chuyển đổi **Ngôn Ngữ** (Tiếng Việt / English)
- Setting được lưu theo tài khoản (`preferredTheme`, `preferredLanguage`)
