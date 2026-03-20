# 🗄️ Cấu Trúc Database MongoDB

## Sơ Đồ Quan Hệ

```
Users
 ├── Orders       (1 user → nhiều orders)
 ├── Reviews      (1 user → nhiều reviews)
 └── Wishlist     (1 user → nhiều sản phẩm)

Products
 ├── Category     (nhiều product → 1 category)
 ├── SKUs         (1 product → nhiều skus) [embedded]
 ├── Variants     (1 product → nhiều variants) [embedded]
 └── Reviews      (1 product → nhiều reviews)

Orders
 ├── OrderItems   (1 order → nhiều items) [embedded]
 ├── User         (nhiều orders → 1 user)
 └── Coupon       (nhiều orders → 1 coupon)
```

---

## 📋 Base Fields (Áp dụng cho tất cả Collections)

| Field | Type | Mô tả |
|-------|------|-------|
| `createdAt` | `Date` | Thời điểm tạo — tự tạo bởi `timestamps: true` |
| `createdBy` | `ObjectId / null` | User tạo (null nếu system tự tạo) |
| `updatedAt` | `Date` | Thời điểm cập nhật — tự cập nhật bởi `timestamps: true` |
| `updatedBy` | `ObjectId / null` | User cập nhật gần nhất |
| `isDeleted` | `Boolean` | Soft delete flag — mặc định `false` |
| `deletedAt` | `Date / null` | Thời điểm xóa |
| `deletedBy` | `ObjectId / null` | User thực hiện xóa |

> **Lưu ý:** `createdAt` & `updatedAt` được quản lý tự động bởi `{ timestamps: true }` trong Mongoose Schema.

---

## 📦 Collections

### 1. 👤 Users

| Field | Type | Mô tả |
|-------|------|-------|
| `name` | `String` | Họ tên |
| `email` | `String` | Email (unique) |
| `password` | `String` | Mật khẩu đã hash (bcryptjs) |
| `phone` | `String` | Số điện thoại |
| `avatar` | `String` | URL ảnh đại diện |
| `role` | `String` | `customer` / `admin` |
| `isActive` | `Boolean` | Trạng thái tài khoản |
| `addresses` | `Array` | Danh sách địa chỉ [embedded] |
| `wishlist` | `Array<ObjectId>` | Danh sách sản phẩm yêu thích |
| `preferredLanguage` | `String` | Ngôn ngữ ưa thích: `vi` / `en` |
| `preferredTheme` | `String` | Giao diện: `light` / `dark` / `system` |

#### Address (Embedded trong Users)

| Field | Type | Mô tả |
|-------|------|-------|
| `fullName` | `String` | Họ tên người nhận |
| `phone` | `String` | Số điện thoại |
| `province` | `String` | Tỉnh/Thành phố |
| `district` | `String` | Quận/Huyện |
| `ward` | `String` | Phường/Xã |
| `street` | `String` | Số nhà, tên đường |
| `isDefault` | `Boolean` | Địa chỉ mặc định |

---

### 2. 🗂️ Categories

| Field | Type | Mô tả |
|-------|------|-------|
| `name` | `String` | Tên danh mục |
| `slug` | `String` | Slug URL (unique) |
| `image` | `String` | URL ảnh danh mục |
| `description` | `String` | Mô tả |
| `parentId` | `ObjectId / null` | Danh mục cha (null nếu root) |
| `isActive` | `Boolean` | Hiển thị/ẩn |

---

### 3. 💍 Products

| Field | Type | Mô tả |
|-------|------|-------|
| `name` | `String` | Tên sản phẩm |
| `slug` | `String` | Slug URL (unique) |
| `description` | `String` | Mô tả chi tiết |
| `shortDescription` | `String` | Mô tả ngắn |
| `basePrice` | `Number` | Giá gốc thấp nhất |
| `salePrice` | `Number` | Giá khuyến mãi |
| `images` | `Array<String>` | Danh sách URL ảnh |
| `category` | `ObjectId` | → Categories |
| `tags` | `Array<String>` | Tags tìm kiếm |
| `material` | `String` | Chất liệu chính |
| `brand` | `String` | Thương hiệu |
| `variantOptions` | `Array` | Loại variant [embedded] |
| `skus` | `Array` | Tổ hợp variant [embedded] |
| `ratings` | `Object` | `{ average: Number, count: Number }` |
| `totalSold` | `Number` | Tổng đã bán |
| `isActive` | `Boolean` | Hiển thị/ẩn |
| `isFeatured` | `Boolean` | Sản phẩm nổi bật |

#### VariantOption (Embedded trong Products)

| Field | Type | Mô tả |
|-------|------|-------|
| `name` | `String` | Tên loại variant (VD: "Size", "Màu sắc") |
| `values` | `Array<String>` | Các giá trị (VD: ["S", "M", "L"]) |

#### SKU (Embedded trong Products)

| Field | Type | Mô tả |
|-------|------|-------|
| `combination` | `Map<String, String>` | VD: `{ "Size": "M", "Màu sắc": "Đỏ" }` |
| `price` | `Number` | Giá SKU |
| `salePrice` | `Number` | Giá khuyến mãi SKU |
| `stock` | `Number` | Tồn kho |
| `sku` | `String` | Mã SKU (unique) |
| `image` | `String` | URL ảnh riêng SKU |

---

### 4. 🛒 Orders

| Field | Type | Mô tả |
|-------|------|-------|
| `orderCode` | `String` | Mã đơn hàng (unique, VD: `ORD-2024-00001`) |
| `user` | `ObjectId` | → Users |
| `items` | `Array` | Danh sách sản phẩm [embedded] |
| `shippingAddress` | `Object` | Địa chỉ giao hàng [embedded] |
| `coupon` | `Object / null` | Thông tin coupon áp dụng [embedded] |
| `subtotal` | `Number` | Tổng tiền hàng |
| `shippingFee` | `Number` | Phí vận chuyển |
| `discountAmount` | `Number` | Số tiền giảm |
| `totalPrice` | `Number` | Tổng thanh toán |
| `paymentMethod` | `String` | `stripe` / `cod` / `momo` |
| `paymentStatus` | `String` | `pending` / `paid` / `failed` / `refunded` |
| `paymentId` | `String` | ID giao dịch Stripe |
| `orderStatus` | `String` | `pending` / `confirmed` / `processing` / `shipped` / `delivered` / `cancelled` |
| `timeline` | `Array` | Lịch sử trạng thái [embedded] |
| `note` | `String` | Ghi chú đơn hàng |

#### OrderItem (Embedded trong Orders)

| Field | Type | Mô tả |
|-------|------|-------|
| `product` | `ObjectId` | → Products |
| `skuId` | `ObjectId` | ID của SKU |
| `name` | `String` | Tên sản phẩm (lưu snapshot) |
| `image` | `String` | Ảnh sản phẩm (lưu snapshot) |
| `selectedVariant` | `Object` | Variant đã chọn (lưu snapshot) |
| `sku` | `String` | Mã SKU (lưu snapshot) |
| `price` | `Number` | Giá tại thời điểm mua |
| `quantity` | `Number` | Số lượng |
| `subtotal` | `Number` | Thành tiền |

#### Timeline (Embedded trong Orders)

| Field | Type | Mô tả |
|-------|------|-------|
| `status` | `String` | Trạng thái |
| `description` | `String` | Mô tả |
| `timestamp` | `Date` | Thời điểm |
| `updatedBy` | `ObjectId` | Admin thực hiện |

---

### 5. ⭐ Reviews

| Field | Type | Mô tả |
|-------|------|-------|
| `product` | `ObjectId` | → Products |
| `user` | `ObjectId` | → Users |
| `order` | `ObjectId` | → Orders |
| `rating` | `Number` | Số sao (1-5) |
| `comment` | `String` | Nội dung đánh giá |
| `images` | `Array<String>` | Ảnh đánh giá |
| `selectedVariant` | `Object` | Variant đã mua |
| `isVerifiedPurchase` | `Boolean` | Đã mua hàng thật |
| `likes` | `Number` | Lượt thích |
| `reply` | `Object / null` | Phản hồi của shop [embedded] |

#### Reply (Embedded trong Reviews)

| Field | Type | Mô tả |
|-------|------|-------|
| `content` | `String` | Nội dung phản hồi |
| `repliedAt` | `Date` | Thời điểm phản hồi |
| `repliedBy` | `ObjectId` | → Users (admin) |

---

### 6. 🎟️ Coupons

| Field | Type | Mô tả |
|-------|------|-------|
| `code` | `String` | Mã giảm giá (unique) |
| `description` | `String` | Mô tả |
| `discountType` | `String` | `percent` / `fixed` |
| `discountValue` | `Number` | Giá trị giảm |
| `minOrderValue` | `Number` | Giá trị đơn tối thiểu |
| `maxDiscountAmount` | `Number` | Giảm tối đa (chỉ dùng khi `percent`) |
| `usageLimit` | `Number` | Giới hạn số lần dùng |
| `usedCount` | `Number` | Đã sử dụng |
| `startDate` | `Date` | Ngày bắt đầu |
| `endDate` | `Date` | Ngày kết thúc |
| `isActive` | `Boolean` | Kích hoạt/tắt |

---

### 7. 📢 Banners

| Field | Type | Mô tả |
|-------|------|-------|
| `title` | `String` | Tiêu đề banner |
| `image` | `String` | URL ảnh banner |
| `link` | `String` | Đường dẫn khi click |
| `position` | `String` | `hero` / `popup` / `sidebar` |
| `isActive` | `Boolean` | Hiển thị/ẩn |
| `startDate` | `Date` | Ngày bắt đầu |
| `endDate` | `Date` | Ngày kết thúc |

---

## 📊 Tổng Hợp Collections

| Collection | Mô tả | Quan hệ |
|-----------|-------|---------|
| `users` | Tài khoản khách hàng & admin | Trung tâm |
| `categories` | Danh mục sản phẩm (2 cấp) | Độc lập |
| `products` | Sản phẩm + variants + SKUs | → categories |
| `orders` | Đơn hàng + timeline | → users, products |
| `reviews` | Đánh giá sản phẩm | → users, products, orders |
| `coupons` | Mã giảm giá | Độc lập |
| `banners` | Banner quảng cáo | Độc lập |

---

## 💡 Ghi Chú Thiết Kế

| Quyết định | Lý do |
|-----------|-------|
| SKUs **embedded** trong Products | Query nhanh hơn, tránh join |
| Addresses **embedded** trong Users | Ít thay đổi, query đơn giản |
| OrderItems **embedded** trong Orders | Bảo toàn data khi sản phẩm bị xóa/thay đổi giá |
| Reviews **tách collection riêng** | Dễ query, phân trang, thống kê |
| **Soft delete** toàn bộ | Bảo toàn dữ liệu, có thể khôi phục |
| `preferredLanguage` & `preferredTheme` trong Users | Lưu setting theo tài khoản |
