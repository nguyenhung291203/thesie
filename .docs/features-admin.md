# 👨‍💼 Chức Năng Quản Trị (Admin)

> Yêu cầu tài khoản có `role: "admin"` — truy cập qua `/admin`

---

## 1. 📊 Dashboard — Tổng Quan

- Thống kê nhanh:
  - Tổng doanh thu hôm nay / tháng này
  - Số đơn hàng mới (cần xử lý)
  - Số khách hàng mới
  - Số sản phẩm sắp hết hàng
- Biểu đồ doanh thu theo ngày/tháng (line chart)
- Biểu đồ đơn hàng theo trạng thái (pie/bar chart)
- Top 5 sản phẩm bán chạy nhất
- Danh sách đơn hàng mới nhất cần xử lý

---

## 2. 🛍️ Quản Lý Sản Phẩm

### Danh Sách
- Xem danh sách sản phẩm (phân trang, tìm kiếm, lọc)
- Lọc theo danh mục, trạng thái (`isActive`), tồn kho
- Hiển thị: ảnh thumbnail, tên, giá, tồn kho, trạng thái

### Thêm / Sửa Sản Phẩm
- Nhập thông tin cơ bản: tên, slug, mô tả, mô tả ngắn, chất liệu, brand
- Chọn danh mục
- Upload nhiều ảnh sản phẩm (Uploadthing)
- Thiết lập **Variant Options**:
  - Thêm/xóa loại variant (VD: Size, Màu sắc, Chất liệu)
  - Thêm/xóa giá trị cho từng loại
- Tự động tạo tổ hợp **SKU** từ các variant options:
  - Nhập giá cho từng SKU
  - Nhập giá khuyến mãi cho từng SKU
  - Nhập tồn kho cho từng SKU
  - Upload ảnh riêng cho từng SKU (optional)
  - Nhập mã SKU tùy chỉnh
- Bật/tắt hiển thị sản phẩm (`isActive`)
- Đánh dấu sản phẩm nổi bật (`isFeatured`)
- Thêm tags

### Xóa Sản Phẩm
- Soft delete (`isDeleted: true`)
- Sản phẩm bị xóa không hiển thị cho khách hàng
- Admin có thể khôi phục sản phẩm

---

## 3. 🗂️ Quản Lý Danh Mục

- Xem danh sách danh mục (dạng cây 2 cấp)
- Thêm / Sửa / Xóa danh mục
- Upload ảnh danh mục
- Chọn danh mục cha (cấp 2)
- Bật/tắt hiển thị danh mục

---

## 4. 📦 Quản Lý Đơn Hàng

### Danh Sách Đơn Hàng
- Xem tất cả đơn hàng (phân trang)
- Lọc theo: trạng thái, phương thức thanh toán, ngày đặt
- Tìm kiếm theo: mã đơn hàng, tên khách, email
- Hiển thị: mã đơn, khách hàng, tổng tiền, trạng thái, ngày đặt

### Chi Tiết Đơn Hàng
- Xem đầy đủ thông tin đơn hàng
- Xem danh sách sản phẩm đã mua (kèm variant, SKU)
- Xem thông tin giao hàng
- Xem thông tin thanh toán
- Xem timeline lịch sử trạng thái

### Cập Nhật Trạng Thái
| Hành động | Trạng thái chuyển |
|-----------|------------------|
| Xác nhận đơn | `pending` → `confirmed` |
| Bắt đầu xử lý | `confirmed` → `processing` |
| Giao cho vận chuyển | `processing` → `shipped` |
| Xác nhận đã giao | `shipped` → `delivered` |
| Hủy đơn (kèm lý do) | Bất kỳ → `cancelled` |

- Mỗi lần cập nhật tự động ghi vào `timeline`
- Gửi email thông báo cho khách khi cập nhật trạng thái

---

## 5. 👥 Quản Lý Khách Hàng

- Xem danh sách khách hàng (phân trang)
- Tìm kiếm theo tên, email, số điện thoại
- Xem thông tin chi tiết:
  - Thông tin cá nhân
  - Địa chỉ đã lưu
  - Lịch sử đơn hàng
  - Tổng chi tiêu
- Khóa tài khoản (`isActive: false`)
- Mở khóa tài khoản (`isActive: true`)

---

## 6. 🎟️ Quản Lý Mã Giảm Giá

- Xem danh sách coupon
- Thêm / Sửa / Xóa coupon
- Thiết lập:
  - Mã coupon (unique)
  - Loại giảm: **theo %** hoặc **số tiền cố định**
  - Giá trị giảm
  - Giá trị đơn hàng tối thiểu
  - Giảm tối đa (áp dụng khi giảm theo %)
  - Thời hạn sử dụng (startDate - endDate)
  - Giới hạn số lần dùng
- Xem thống kê: đã dùng / còn lại
- Bật/tắt coupon

---

## 7. 📢 Quản Lý Banner

- Xem danh sách banner
- Thêm / Sửa / Xóa banner
- Upload ảnh banner (Uploadthing)
- Thiết lập:
  - Vị trí: `hero` (trang chủ) / `popup` / `sidebar`
  - Đường dẫn khi click
  - Thời gian hiển thị (startDate - endDate)
- Bật/tắt banner

---

## 8. ⭐ Quản Lý Đánh Giá

- Xem tất cả đánh giá sản phẩm
- Lọc theo: sản phẩm, số sao, trạng thái
- Phản hồi đánh giá của khách hàng
- Ẩn đánh giá không phù hợp (soft delete)
- Khôi phục đánh giá đã ẩn

---

## 9. 📧 Email Tự Động

| Sự kiện | Nội dung Email |
|---------|---------------|
| Đăng ký tài khoản | Chào mừng + xác nhận email |
| Đặt hàng thành công | Chi tiết đơn hàng |
| Đơn được xác nhận | Thông báo xác nhận |
| Đơn đang giao | Thông tin vận chuyển |
| Đơn đã giao | Xác nhận + mời đánh giá |
| Đơn bị hủy | Thông báo hủy + lý do |
| Quên mật khẩu | Link reset password |

---

## 🔑 Phân Quyền

| Route | Customer | Admin |
|-------|----------|-------|
| `/admin/*` | ❌ | ✅ |
| `/admin/dashboard` | ❌ | ✅ |
| `/admin/products` | ❌ | ✅ |
| `/admin/orders` | ❌ | ✅ |
| `/admin/users` | ❌ | ✅ |
| `/admin/coupons` | ❌ | ✅ |
| `/admin/banners` | ❌ | ✅ |
| `/admin/reviews` | ❌ | ✅ |
