# 🌍 Biến Môi Trường (.env.local)

> **Lưu ý:** Không bao giờ commit file `.env.local` lên Git!  
> Tạo file `.env.example` để làm template cho team.

---

## 📋 Toàn Bộ Biến Môi Trường

```bash
# ================================
# 🗄️ DATABASE
# ================================
MONGODB_URI=mongodb+srv://<username>:<password>@cluster0.xxxxx.mongodb.net/thesie?retryWrites=true&w=majority

# ================================
# 🔐 NEXT-AUTH
# ================================
NEXTAUTH_SECRET=your_super_secret_key_min_32_chars
NEXTAUTH_URL=http://localhost:3000

# Google OAuth
GOOGLE_CLIENT_ID=your_google_client_id.apps.googleusercontent.com
GOOGLE_CLIENT_SECRET=your_google_client_secret

# ================================
# 💳 STRIPE
# ================================
STRIPE_SECRET_KEY=sk_test_xxxxxxxxxxxxxxxxxxxx
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_test_xxxxxxxxxxxxxxxxxxxx
STRIPE_WEBHOOK_SECRET=whsec_xxxxxxxxxxxxxxxxxxxx

# ================================
# 📤 UPLOADTHING
# ================================
UPLOADTHING_SECRET=sk_live_xxxxxxxxxxxxxxxxxxxx
UPLOADTHING_APP_ID=xxxxxxxxxxxxxxxxxxxx

# ================================
# 📧 EMAIL (Nodemailer)
# ================================
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_SECURE=false
EMAIL_USER=your_email@gmail.com
EMAIL_PASS=your_app_password         # Dùng App Password của Google

# Email gửi đi
EMAIL_FROM=Thesie Store <noreply@thesie.com>

# ================================
# 🌐 APP
# ================================
NEXT_PUBLIC_APP_URL=http://localhost:3000
NEXT_PUBLIC_APP_NAME=Thesie Bracelet Store
```

---

## 📖 Hướng Dẫn Lấy Từng Key

### 🗄️ MongoDB URI
1. Truy cập [MongoDB Atlas](https://cloud.mongodb.com)
2. Tạo cluster miễn phí (M0)
3. `Database > Connect > Connect your application`
4. Copy connection string và thay `<username>`, `<password>`

---

### 🔐 NextAuth Secret
```bash
# Tạo secret ngẫu nhiên
openssl rand -base64 32
```

---

### 🔐 Google OAuth
1. Truy cập [Google Cloud Console](https://console.cloud.google.com)
2. Tạo project mới → `APIs & Services > Credentials`
3. `Create Credentials > OAuth 2.0 Client IDs`
4. Authorized redirect URIs: `http://localhost:3000/api/auth/callback/google`
5. Copy `Client ID` và `Client Secret`

---

### 💳 Stripe
1. Truy cập [Stripe Dashboard](https://dashboard.stripe.com)
2. Chế độ Test: lấy key ở `Developers > API keys`
3. Webhook: `Developers > Webhooks > Add endpoint`
   - URL: `https://your-domain.com/api/payment/stripe/webhook`
   - Events: `payment_intent.succeeded`, `payment_intent.payment_failed`

---

### 📤 Uploadthing
1. Truy cập [uploadthing.com](https://uploadthing.com)
2. Tạo app mới
3. Copy `Secret` và `App ID` từ dashboard

---

### 📧 Gmail App Password
1. Bật **2-Step Verification** cho Gmail
2. Vào `Google Account > Security > App passwords`
3. Tạo App Password cho `Mail`
4. Dùng password đó cho `EMAIL_PASS` (không phải mật khẩu Gmail)

---

## 📄 File `.env.example` (Commit lên Git)

```bash
# ================================
# 🗄️ DATABASE
# ================================
MONGODB_URI=mongodb+srv://<username>:<password>@cluster0.xxxxx.mongodb.net/thesie

# ================================
# 🔐 NEXT-AUTH
# ================================
NEXTAUTH_SECRET=                    # Run: openssl rand -base64 32
NEXTAUTH_URL=http://localhost:3000

GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=

# ================================
# 💳 STRIPE
# ================================
STRIPE_SECRET_KEY=
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=
STRIPE_WEBHOOK_SECRET=

# ================================
# 📤 UPLOADTHING
# ================================
UPLOADTHING_SECRET=
UPLOADTHING_APP_ID=

# ================================
# 📧 EMAIL
# ================================
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_SECURE=false
EMAIL_USER=
EMAIL_PASS=
EMAIL_FROM=Thesie Store <noreply@thesie.com>

# ================================
# 🌐 APP
# ================================
NEXT_PUBLIC_APP_URL=http://localhost:3000
NEXT_PUBLIC_APP_NAME=Thesie Bracelet Store
```

---

## 🔒 Lưu Ý Bảo Mật

| Quy tắc | Mô tả |
|---------|-------|
| Không commit `.env.local` | Đã có trong `.gitignore` |
| Prefix `NEXT_PUBLIC_` | Chỉ dùng cho biến an toàn phía client |
| Stripe key test/live | Dùng `sk_test_` khi development, `sk_live_` khi production |
| Rotate secret định kỳ | Đặc biệt là `NEXTAUTH_SECRET` và `STRIPE_WEBHOOK_SECRET` |
| Dùng App Password Gmail | Không dùng mật khẩu Gmail thật |
