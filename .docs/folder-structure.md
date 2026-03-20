# 📁 Cấu Trúc Thư Mục Dự Án

```
thesie/
├── .docs/                          ← Tài liệu dự án
│   ├── README.md
│   ├── overview.md
│   ├── tech-stack.md
│   ├── database.md
│   ├── features-customer.md
│   ├── features-admin.md
│   ├── features-ui.md
│   ├── api.md
│   ├── folder-structure.md
│   └── env.md
│
├── messages/                       ← File ngôn ngữ (next-intl)
│   ├── vi.json                     ← Tiếng Việt
│   └── en.json                     ← English
│
├── public/                         ← Static files
│   ├── images/
│   └── icons/
│
├── src/
│   ├── app/                        ← Next.js App Router
│   │   ├── [locale]/               ← i18n dynamic segment
│   │   │   ├── layout.tsx          ← Root layout có locale
│   │   │   ├── page.tsx            ← Trang chủ
│   │   │   │
│   │   │   ├── products/
│   │   │   │   ├── page.tsx        ← Danh sách sản phẩm
│   │   │   │   └── [slug]/
│   │   │   │       └── page.tsx    ← Chi tiết sản phẩm
│   │   │   │
│   │   │   ├── cart/
│   │   │   │   └── page.tsx        ← Giỏ hàng
│   │   │   │
│   │   │   ├── checkout/
│   │   │   │   └── page.tsx        ← Thanh toán
│   │   │   │
│   │   │   ├── account/
│   │   │   │   ├── page.tsx        ← Thông tin tài khoản
│   │   │   │   ├── orders/
│   │   │   │   │   ├── page.tsx    ← Danh sách đơn hàng
│   │   │   │   │   └── [id]/
│   │   │   │   │       └── page.tsx← Chi tiết đơn hàng
│   │   │   │   ├── wishlist/
│   │   │   │   │   └── page.tsx    ← Sản phẩm yêu thích
│   │   │   │   └── addresses/
│   │   │   │       └── page.tsx    ← Quản lý địa chỉ
│   │   │   │
│   │   │   ├── auth/
│   │   │   │   ├── login/
│   │   │   │   │   └── page.tsx
│   │   │   │   ├── register/
│   │   │   │   │   └── page.tsx
│   │   │   │   └── forgot-password/
│   │   │   │       └── page.tsx
│   │   │   │
│   │   │   └── admin/              ← Khu vực quản trị
│   │   │       ├── layout.tsx      ← Admin layout (check role)
│   │   │       ├── page.tsx        ← Dashboard
│   │   │       ├── products/
│   │   │       │   ├── page.tsx    ← Danh sách sản phẩm
│   │   │       │   ├── create/
│   │   │       │   │   └── page.tsx← Thêm sản phẩm
│   │   │       │   └── [id]/
│   │   │       │       └── page.tsx← Sửa sản phẩm
│   │   │       ├── categories/
│   │   │       │   └── page.tsx
│   │   │       ├── orders/
│   │   │       │   ├── page.tsx
│   │   │       │   └── [id]/
│   │   │       │       └── page.tsx
│   │   │       ├── users/
│   │   │       │   └── page.tsx
│   │   │       ├── coupons/
│   │   │       │   └── page.tsx
│   │   │       ├── banners/
│   │   │       │   └── page.tsx
│   │   │       └── reviews/
│   │   │           └── page.tsx
│   │   │
│   │   └── api/                    ← API Routes
│   │       ├── auth/
│   │       │   ├── [...nextauth]/
│   │       │   │   └── route.ts    ← Next-Auth handler
│   │       │   ├── register/
│   │       │   │   └── route.ts
│   │       │   ├── forgot-password/
│   │       │   │   └── route.ts
│   │       │   └── reset-password/
│   │       │       └── route.ts
│   │       ├── users/
│   │       │   ├── route.ts
│   │       │   ├── profile/
│   │       │   │   └── route.ts
│   │       │   ├── preferences/
│   │       │   │   └── route.ts
│   │       │   ├── wishlist/
│   │       │   │   └── route.ts
│   │       │   └── addresses/
│   │       │       └── route.ts
│   │       ├── categories/
│   │       │   └── route.ts
│   │       ├── products/
│   │       │   ├── route.ts
│   │       │   ├── featured/
│   │       │   │   └── route.ts
│   │       │   ├── best-sellers/
│   │       │   │   └── route.ts
│   │       │   └── [slug]/
│   │       │       └── route.ts
│   │       ├── orders/
│   │       │   ├── route.ts
│   │       │   └── [id]/
│   │       │       ├── route.ts
│   │       │       ├── status/
│   │       │       │   └── route.ts
│   │       │       └── cancel/
│   │       │           └── route.ts
│   │       ├── reviews/
│   │       │   └── route.ts
│   │       ├── coupons/
│   │       │   ├── route.ts
│   │       │   └── validate/
│   │       │       └── route.ts
│   │       ├── payment/
│   │       │   └── stripe/
│   │       │       ├── create-intent/
│   │       │       │   └── route.ts
│   │       │       └── webhook/
│   │       │           └── route.ts
│   │       ├── banners/
│   │       │   └── route.ts
│   │       ├── dashboard/
│   │       │   └── route.ts
│   │       └── uploadthing/
│   │           └── route.ts
│   │
│   ├── components/                 ← Shared Components
│   │   ├── ui/                     ← Base UI components (shadcn-like)
│   │   │   ├── Button.tsx
│   │   │   ├── Input.tsx
│   │   │   ├── Modal.tsx
│   │   │   ├── Badge.tsx
│   │   │   ├── Spinner.tsx
│   │   │   └── Pagination.tsx
│   │   │
│   │   ├── layout/                 ← Layout components
│   │   │   ├── Navbar.tsx
│   │   │   ├── Footer.tsx
│   │   │   ├── Sidebar.tsx         ← Admin sidebar
│   │   │   └── AdminLayout.tsx
│   │   │
│   │   ├── theme/
│   │   │   └── ThemeToggle.tsx     ← Dark/Light toggle button
│   │   │
│   │   ├── i18n/
│   │   │   └── LanguageSwitcher.tsx← Language switcher button
│   │   │
│   │   ├── product/
│   │   │   ├── ProductCard.tsx
│   │   │   ├── ProductGrid.tsx
│   │   │   ├── ProductDetail.tsx
│   │   │   ├── ProductGallery.tsx
│   │   │   ├── VariantSelector.tsx
│   │   │   └── ProductFilter.tsx
│   │   │
│   │   ├── cart/
│   │   │   ├── CartDrawer.tsx
│   │   │   ├── CartItem.tsx
│   │   │   └── CartSummary.tsx
│   │   │
│   │   ├── checkout/
│   │   │   ├── CheckoutForm.tsx
│   │   │   ├── PaymentForm.tsx
│   │   │   └── OrderSummary.tsx
│   │   │
│   │   ├── review/
│   │   │   ├── ReviewList.tsx
│   │   │   ├── ReviewCard.tsx
│   │   │   └── ReviewForm.tsx
│   │   │
│   │   └── home/
│   │       ├── HeroBanner.tsx
│   │       ├── FeaturedProducts.tsx
│   │       └── CategoryGrid.tsx
│   │
│   ├── lib/                        ← Utilities & configs
│   │   ├── mongoose/
│   │   │   ├── connect.ts          ← Kết nối MongoDB
│   │   │   └── plugins/
│   │   │       └── basePlugin.ts   ← Base fields plugin
│   │   ├── auth/
│   │   │   └── authOptions.ts      ← Next-Auth config
│   │   ├── stripe/
│   │   │   └── index.ts            ← Stripe config
│   │   ├── uploadthing/
│   │   │   └── index.ts            ← Uploadthing config
│   │   ├── email/
│   │   │   ├── nodemailer.ts       ← Nodemailer config
│   │   │   └── templates/          ← Email templates
│   │   │       ├── orderConfirm.ts
│   │   │       └── resetPassword.ts
│   │   └── utils.ts                ← Helper functions
│   │
│   ├── models/                     ← Mongoose Models
│   │   ├── User.ts
│   │   ├── Category.ts
│   │   ├── Product.ts
│   │   ├── Order.ts
│   │   ├── Review.ts
│   │   ├── Coupon.ts
│   │   └── Banner.ts
│   │
│   ├── stores/                     ← Zustand Stores
│   │   ├── cartStore.ts            ← Giỏ hàng
│   │   ├── uiStore.ts              ← UI state (drawer, modal...)
│   │   └── userStore.ts            ← User preferences
│   │
│   ├── hooks/                      ← Custom Hooks
│   │   ├── useCart.ts
│   │   ├── useWishlist.ts
│   │   ├── useProducts.ts
│   │   └── useOrders.ts
│   │
│   ├── types/                      ← TypeScript Types
│   │   ├── index.ts
│   │   ├── product.ts
│   │   ├── order.ts
│   │   ├── user.ts
│   │   └── api.ts
│   │
│   ├── providers.tsx               ← App Providers (Theme, Query...)
│   └── middleware.ts               ← Next.js Middleware (auth, i18n)
│
├── i18n/
│   ├── routing.ts                  ← next-intl routing config
│   └── request.ts                  ← next-intl request config
│
├── .env.local                      ← Biến môi trường (không commit)
├── .env.example                    ← Template biến môi trường
├── .gitignore
├── next.config.ts
├── tailwind.config.ts
├── tsconfig.json
├── postcss.config.mjs
├── eslint.config.mjs
└── package.json
```
