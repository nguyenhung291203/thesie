# 🎨 Dark/Light Mode & Đa Ngôn Ngữ

## 🌙 Dark / Light Mode

### Thư Viện Sử Dụng
- **`next-themes`** — quản lý theme cho Next.js App Router

### Cài Đặt
```bash
npm install next-themes
```

### Cách Hoạt Động
| Hành động | Kết quả |
|-----------|---------|
| Lần đầu truy cập | Lấy từ setting hệ thống (`prefers-color-scheme`) |
| Đăng nhập | Áp dụng `preferredTheme` lưu trong tài khoản |
| Chuyển theme thủ công | Lưu vào `localStorage` + cập nhật DB nếu đã đăng nhập |

### Các Theme Hỗ Trợ
| Giá trị | Mô tả |
|---------|-------|
| `light` | Giao diện sáng |
| `dark` | Giao diện tối |
| `system` | Theo cài đặt hệ thống |

### Cấu Hình ThemeProvider

```tsx
// app/providers.tsx
"use client";

import { ThemeProvider } from "next-themes";

export function Providers({ children }: { children: React.ReactNode }) {
  return (
    <ThemeProvider
      attribute="class"        // Thêm class "dark" vào <html>
      defaultTheme="system"    // Mặc định theo hệ thống
      enableSystem             // Bật theo dõi system theme
      disableTransitionOnChange
    >
      {children}
    </ThemeProvider>
  );
}
```

```tsx
// app/layout.tsx
import { Providers } from "./providers";

export default function RootLayout({ children }) {
  return (
    <html lang="vi" suppressHydrationWarning>
      <body>
        <Providers>{children}</Providers>
      </body>
    </html>
  );
}
```

### Nút Chuyển Theme

```tsx
// components/ThemeToggle.tsx
"use client";

import { useTheme } from "next-themes";
import { Sun, Moon, Monitor } from "lucide-react";

export function ThemeToggle() {
  const { theme, setTheme } = useTheme();

  return (
    <button
      onClick={() => setTheme(theme === "dark" ? "light" : "dark")}
      aria-label="Toggle theme"
    >
      {theme === "dark" ? <Sun size={20} /> : <Moon size={20} />}
    </button>
  );
}
```

### Tailwind CSS — Dark Mode Config

```css
/* globals.css */
@layer base {
  :root {
    --background: 0 0% 100%;
    --foreground: 222 47% 11%;
    --primary: 346 77% 50%;      /* Màu chủ đạo — hồng/đỏ */
    --muted: 210 40% 96%;
    --border: 214 32% 91%;
  }

  .dark {
    --background: 222 47% 11%;
    --foreground: 0 0% 98%;
    --primary: 346 77% 60%;
    --muted: 217 33% 17%;
    --border: 217 33% 25%;
  }
}
```

---

## 🌐 Đa Ngôn Ngữ (i18n)

### Thư Viện Sử Dụng
- **`next-intl`** — i18n cho Next.js App Router

### Cài Đặt
```bash
npm install next-intl
```

### Ngôn Ngữ Hỗ Trợ
| Mã | Ngôn ngữ | Mặc định |
|----|---------|----------|
| `vi` | Tiếng Việt | ✅ |
| `en` | English | ❌ |

### Cấu Trúc File Ngôn Ngữ

```
messages/
  vi.json      ← Tiếng Việt
  en.json      ← English
```

```json
// messages/vi.json
{
  "common": {
    "addToCart": "Thêm vào giỏ",
    "buyNow": "Mua ngay",
    "outOfStock": "Hết hàng",
    "search": "Tìm kiếm...",
    "loading": "Đang tải...",
    "save": "Lưu",
    "cancel": "Hủy",
    "delete": "Xóa",
    "edit": "Chỉnh sửa",
    "back": "Quay lại"
  },
  "nav": {
    "home": "Trang chủ",
    "products": "Sản phẩm",
    "cart": "Giỏ hàng",
    "wishlist": "Yêu thích",
    "account": "Tài khoản",
    "admin": "Quản trị"
  },
  "home": {
    "hero": {
      "title": "Vòng Tay Cao Cấp",
      "subtitle": "Tinh tế, sang trọng cho mọi dịp"
    },
    "featured": "Sản phẩm nổi bật",
    "newArrivals": "Hàng mới về",
    "bestSellers": "Bán chạy nhất"
  },
  "product": {
    "material": "Chất liệu",
    "size": "Kích thước",
    "color": "Màu sắc",
    "quantity": "Số lượng",
    "inStock": "Còn hàng",
    "reviews": "Đánh giá",
    "relatedProducts": "Sản phẩm liên quan"
  },
  "cart": {
    "title": "Giỏ hàng",
    "empty": "Giỏ hàng trống",
    "subtotal": "Tạm tính",
    "checkout": "Thanh toán"
  },
  "auth": {
    "login": "Đăng nhập",
    "register": "Đăng ký",
    "logout": "Đăng xuất",
    "email": "Email",
    "password": "Mật khẩu",
    "forgotPassword": "Quên mật khẩu?",
    "loginWithGoogle": "Đăng nhập với Google"
  },
  "order": {
    "status": {
      "pending": "Chờ xác nhận",
      "confirmed": "Đã xác nhận",
      "processing": "Đang xử lý",
      "shipped": "Đang giao hàng",
      "delivered": "Đã giao hàng",
      "cancelled": "Đã hủy"
    }
  }
}
```

```json
// messages/en.json
{
  "common": {
    "addToCart": "Add to Cart",
    "buyNow": "Buy Now",
    "outOfStock": "Out of Stock",
    "search": "Search...",
    "loading": "Loading...",
    "save": "Save",
    "cancel": "Cancel",
    "delete": "Delete",
    "edit": "Edit",
    "back": "Back"
  },
  "nav": {
    "home": "Home",
    "products": "Products",
    "cart": "Cart",
    "wishlist": "Wishlist",
    "account": "Account",
    "admin": "Admin"
  },
  "home": {
    "hero": {
      "title": "Premium Bracelets",
      "subtitle": "Elegant and sophisticated for every occasion"
    },
    "featured": "Featured Products",
    "newArrivals": "New Arrivals",
    "bestSellers": "Best Sellers"
  },
  "product": {
    "material": "Material",
    "size": "Size",
    "color": "Color",
    "quantity": "Quantity",
    "inStock": "In Stock",
    "reviews": "Reviews",
    "relatedProducts": "Related Products"
  },
  "cart": {
    "title": "Shopping Cart",
    "empty": "Your cart is empty",
    "subtotal": "Subtotal",
    "checkout": "Checkout"
  },
  "auth": {
    "login": "Login",
    "register": "Register",
    "logout": "Logout",
    "email": "Email",
    "password": "Password",
    "forgotPassword": "Forgot password?",
    "loginWithGoogle": "Login with Google"
  },
  "order": {
    "status": {
      "pending": "Pending",
      "confirmed": "Confirmed",
      "processing": "Processing",
      "shipped": "Shipped",
      "delivered": "Delivered",
      "cancelled": "Cancelled"
    }
  }
}
```

### Cấu Hình next-intl

```ts
// i18n/routing.ts
import { defineRouting } from "next-intl/routing";

export const routing = defineRouting({
  locales: ["vi", "en"],
  defaultLocale: "vi",
});
```

```ts
// i18n/request.ts
import { getRequestConfig } from "next-intl/server";
import { routing } from "./routing";

export default getRequestConfig(async ({ requestLocale }) => {
  let locale = await requestLocale;
  if (!locale || !routing.locales.includes(locale as "vi" | "en")) {
    locale = routing.defaultLocale;
  }
  return {
    locale,
    messages: (await import(`../../messages/${locale}.json`)).default,
  };
});
```

### Cấu Trúc Thư Mục Với i18n (App Router)

```
app/
  [locale]/               ← Dynamic segment cho locale
    layout.tsx
    page.tsx              ← Trang chủ
    products/
      page.tsx
      [slug]/
        page.tsx
    cart/
      page.tsx
    checkout/
      page.tsx
    account/
      page.tsx
    admin/
      page.tsx
```

### Nút Chuyển Ngôn Ngữ

```tsx
// components/LanguageSwitcher.tsx
"use client";

import { useLocale } from "next-intl";
import { useRouter, usePathname } from "next/navigation";

export function LanguageSwitcher() {
  const locale = useLocale();
  const router = useRouter();
  const pathname = usePathname();

  const switchLocale = (newLocale: string) => {
    const newPath = pathname.replace(`/${locale}`, `/${newLocale}`);
    router.push(newPath);
  };

  return (
    <div className="flex gap-2">
      <button
        onClick={() => switchLocale("vi")}
        className={locale === "vi" ? "font-bold underline" : "opacity-60"}
      >
        🇻🇳 VI
      </button>
      <span>|</span>
      <button
        onClick={() => switchLocale("en")}
        className={locale === "en" ? "font-bold underline" : "opacity-60"}
      >
        🇺🇸 EN
      </button>
    </div>
  );
}
```

### Sử Dụng Trong Component

```tsx
// Bất kỳ component nào
import { useTranslations } from "next-intl";

export function ProductCard() {
  const t = useTranslations("product");

  return (
    <div>
      <button>{t("addToCart")}</button>
      <span>{t("inStock")}</span>
    </div>
  );
}
```

---

## 🔗 Kết Hợp Theme + i18n Trong Navbar

```tsx
// components/Navbar.tsx
import { ThemeToggle } from "./ThemeToggle";
import { LanguageSwitcher } from "./LanguageSwitcher";

export function Navbar() {
  return (
    <nav className="flex items-center justify-between px-6 py-4">
      <Logo />
      <NavLinks />
      <div className="flex items-center gap-4">
        <LanguageSwitcher />
        <ThemeToggle />
        <CartIcon />
        <UserMenu />
      </div>
    </nav>
  );
}
```

---

## 📋 Tổng Kết

| Tính năng | Thư viện | Lưu trữ |
|-----------|---------|---------|
| Dark/Light Mode | `next-themes` | `localStorage` + DB (`preferredTheme`) |
| Đa ngôn ngữ | `next-intl` | URL prefix (`/vi`, `/en`) + DB (`preferredLanguage`) |
| Theme khi đăng nhập | `next-themes` + API | Đồng bộ từ `users.preferredTheme` |
| Locale khi đăng nhập | `next-intl` + API | Đồng bộ từ `users.preferredLanguage` |

> **Lưu ý:**
> - URL dạng `thesie.com/vi/products` hoặc `thesie.com/en/products`
> - Sau khi đăng nhập, tự động áp dụng theme & ngôn ngữ đã lưu trong tài khoản
> - Khi chưa đăng nhập, lưu setting vào `localStorage`
