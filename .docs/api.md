# 🔌 Danh Sách API

> Base URL: `/api`  
> Tất cả response theo format: `{ success: boolean, data?: any, message?: string, error?: string }`

---

## 🔐 Auth — `/api/auth`

| Method | Endpoint | Mô tả | Auth |
|--------|----------|-------|------|
| `POST` | `/api/auth/register` | Đăng ký tài khoản mới | ❌ |
| `POST` | `/api/auth/login` | Đăng nhập email/password | ❌ |
| `POST` | `/api/auth/logout` | Đăng xuất | ✅ |
| `POST` | `/api/auth/forgot-password` | Gửi email reset password | ❌ |
| `POST` | `/api/auth/reset-password` | Đặt lại mật khẩu | ❌ |
| `GET` | `/api/auth/me` | Lấy thông tin user hiện tại | ✅ |
| `[...]` | `/api/auth/[...nextauth]` | Next-Auth handler (Google OAuth) | ❌ |

---

## 👤 Users — `/api/users`

| Method | Endpoint | Mô tả | Auth |
|--------|----------|-------|------|
| `GET` | `/api/users` | Danh sách tất cả users | 👑 Admin |
| `GET` | `/api/users/:id` | Chi tiết một user | 👑 Admin |
| `PUT` | `/api/users/profile` | Cập nhật thông tin cá nhân | ✅ |
| `PUT` | `/api/users/change-password` | Đổi mật khẩu | ✅ |
| `PUT` | `/api/users/:id/status` | Khóa/mở tài khoản | 👑 Admin |
| `PUT` | `/api/users/preferences` | Cập nhật theme & language | ✅ |
| `GET` | `/api/users/wishlist` | Danh sách sản phẩm yêu thích | ✅ |
| `POST` | `/api/users/wishlist/:productId` | Thêm vào yêu thích | ✅ |
| `DELETE` | `/api/users/wishlist/:productId` | Xóa khỏi yêu thích | ✅ |
| `GET` | `/api/users/addresses` | Danh sách địa chỉ | ✅ |
| `POST` | `/api/users/addresses` | Thêm địa chỉ mới | ✅ |
| `PUT` | `/api/users/addresses/:id` | Sửa địa chỉ | ✅ |
| `DELETE` | `/api/users/addresses/:id` | Xóa địa chỉ | ✅ |
| `PUT` | `/api/users/addresses/:id/default` | Đặt địa chỉ mặc định | ✅ |

---

## 🗂️ Categories — `/api/categories`

| Method | Endpoint | Mô tả | Auth |
|--------|----------|-------|------|
| `GET` | `/api/categories` | Danh sách tất cả danh mục | ❌ |
| `GET` | `/api/categories/:slug` | Chi tiết danh mục theo slug | ❌ |
| `POST` | `/api/categories` | Tạo danh mục mới | 👑 Admin |
| `PUT` | `/api/categories/:id` | Cập nhật danh mục | 👑 Admin |
| `DELETE` | `/api/categories/:id` | Xóa danh mục (soft delete) | 👑 Admin |

---

## 💍 Products — `/api/products`

| Method | Endpoint | Mô tả | Auth |
|--------|----------|-------|------|
| `GET` | `/api/products` | Danh sách sản phẩm (filter, sort, paginate) | ❌ |
| `GET` | `/api/products/:slug` | Chi tiết sản phẩm theo slug | ❌ |
| `GET` | `/api/products/featured` | Sản phẩm nổi bật | ❌ |
| `GET` | `/api/products/best-sellers` | Sản phẩm bán chạy | ❌ |
| `GET` | `/api/products/new-arrivals` | Sản phẩm mới nhất | ❌ |
| `GET` | `/api/products/search` | Tìm kiếm sản phẩm | ❌ |
| `POST` | `/api/products` | Tạo sản phẩm mới | 👑 Admin |
| `PUT` | `/api/products/:id` | Cập nhật sản phẩm | 👑 Admin |
| `DELETE` | `/api/products/:id` | Xóa sản phẩm (soft delete) | 👑 Admin |

### Query Params `/api/products`
| Param | Mô tả | Ví dụ |
|-------|-------|-------|
| `page` | Trang hiện tại | `?page=1` |
| `limit` | Số item mỗi trang | `?limit=12` |
| `category` | Lọc theo slug danh mục | `?category=vong-tay-vang` |
| `minPrice` | Giá tối thiểu | `?minPrice=100000` |
| `maxPrice` | Giá tối đa | `?maxPrice=5000000` |
| `sort` | Sắp xếp | `?sort=price_asc` / `price_desc` / `newest` / `best_seller` |
| `rating` | Lọc theo sao (≥) | `?rating=4` |
| `material` | Lọc theo chất liệu | `?material=Bạc 925` |
| `q` | Từ khóa tìm kiếm | `?q=vong+tay+vang` |

---

## 🛒 Orders — `/api/orders`

| Method | Endpoint | Mô tả | Auth |
|--------|----------|-------|------|
| `GET` | `/api/orders` | Tất cả đơn hàng | 👑 Admin |
| `GET` | `/api/orders/my-orders` | Đơn hàng của user hiện tại | ✅ |
| `GET` | `/api/orders/:id` | Chi tiết một đơn hàng | ✅ |
| `POST` | `/api/orders` | Tạo đơn hàng mới | ✅ |
| `PUT` | `/api/orders/:id/status` | Cập nhật trạng thái đơn | 👑 Admin |
| `PUT` | `/api/orders/:id/cancel` | Hủy đơn hàng | ✅ |

---

## ⭐ Reviews — `/api/reviews`

| Method | Endpoint | Mô tả | Auth |
|--------|----------|-------|------|
| `GET` | `/api/reviews` | Tất cả đánh giá | 👑 Admin |
| `GET` | `/api/reviews/product/:productId` | Đánh giá của một sản phẩm | ❌ |
| `POST` | `/api/reviews` | Tạo đánh giá mới | ✅ |
| `PUT` | `/api/reviews/:id` | Sửa đánh giá | ✅ |
| `DELETE` | `/api/reviews/:id` | Xóa đánh giá (soft delete) | ✅ |
| `POST` | `/api/reviews/:id/reply` | Admin phản hồi đánh giá | 👑 Admin |
| `POST` | `/api/reviews/:id/like` | Like đánh giá | ✅ |

---

## 🎟️ Coupons — `/api/coupons`

| Method | Endpoint | Mô tả | Auth |
|--------|----------|-------|------|
| `GET` | `/api/coupons` | Danh sách tất cả coupon | 👑 Admin |
| `POST` | `/api/coupons` | Tạo coupon mới | 👑 Admin |
| `PUT` | `/api/coupons/:id` | Cập nhật coupon | 👑 Admin |
| `DELETE` | `/api/coupons/:id` | Xóa coupon (soft delete) | 👑 Admin |
| `POST` | `/api/coupons/validate` | Kiểm tra coupon hợp lệ | ✅ |

---

## 💳 Payment — `/api/payment`

| Method | Endpoint | Mô tả | Auth |
|--------|----------|-------|------|
| `POST` | `/api/payment/stripe/create-intent` | Tạo Stripe Payment Intent | ✅ |
| `POST` | `/api/payment/stripe/webhook` | Stripe Webhook (nhận event) | ❌ |

---

## 📢 Banners — `/api/banners`

| Method | Endpoint | Mô tả | Auth |
|--------|----------|-------|------|
| `GET` | `/api/banners` | Danh sách banner đang active | ❌ |
| `GET` | `/api/banners/all` | Tất cả banner (kể cả ẩn) | 👑 Admin |
| `POST` | `/api/banners` | Tạo banner mới | 👑 Admin |
| `PUT` | `/api/banners/:id` | Cập nhật banner | 👑 Admin |
| `DELETE` | `/api/banners/:id` | Xóa banner (soft delete) | 👑 Admin |

---

## 📊 Dashboard — `/api/dashboard`

| Method | Endpoint | Mô tả | Auth |
|--------|----------|-------|------|
| `GET` | `/api/dashboard/stats` | Thống kê tổng quan | 👑 Admin |
| `GET` | `/api/dashboard/revenue` | Thống kê doanh thu theo khoảng thời gian | 👑 Admin |
| `GET` | `/api/dashboard/top-products` | Top sản phẩm bán chạy | 👑 Admin |
| `GET` | `/api/dashboard/recent-orders` | Đơn hàng mới nhất | 👑 Admin |

---

## 📤 Upload — `/api/upload`

| Method | Endpoint | Mô tả | Auth |
|--------|----------|-------|------|
| `POST` | `/api/uploadthing` | Upload ảnh (Uploadthing handler) | ✅ |

---

## 📋 Chuẩn Format Response

### ✅ Thành công
```json
{
  "success": true,
  "data": { },
  "message": "Thao tác thành công"
}
```

### ✅ Thành công có phân trang
```json
{
  "success": true,
  "data": [],
  "pagination": {
    "page": 1,
    "limit": 12,
    "total": 100,
    "totalPages": 9
  }
}
```

### ❌ Thất bại
```json
{
  "success": false,
  "error": "Mô tả lỗi"
}
```

---

## 🔑 Chú Thích

| Ký hiệu | Mô tả |
|---------|-------|
| ❌ | Không cần đăng nhập (Public) |
| ✅ | Cần đăng nhập (Customer hoặc Admin) |
| 👑 Admin | Chỉ tài khoản Admin mới được truy cập |
