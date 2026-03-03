# PromptIQ — AI Prompt Marketplace 🤖

سوق عربي احترافي لشراء وبيع الـ Prompts المتخصصة لأدوات الذكاء الاصطناعي.

## 🚀 رابط المشروع (GitHub Pages)
بعد الرفع على GitHub، فعّل GitHub Pages من:  
`Settings → Pages → Source: main → /root`

---

## ✨ المميزات

- 🌙 تصميم Dark Cyberpunk احترافي
- 🌐 دعم عربي / إنجليزي كامل (RTL / LTR)
- 🔐 نظام تسجيل دخول وتسجيل حساب
- 🛒 سلة مشتريات متكاملة
- 💳 صفحة Checkout كاملة
- 🔒 معاينة مشوّشة للـ Prompts قبل الشراء
- 📂 8 فئات مع 80+ Prompt احترافي
- 💱 تحويل العملة USD ↔ SAR تلقائي
- 🔧 صفحة توظيف البائعين (قيد الإنشاء)
- ☁️ Supabase جاهز للربط (Auth + Orders + Waitlist)

---

## 🗄️ إعداد Supabase

### 1. أنشئ الجداول (SQL Editor في Supabase Dashboard):

```sql
-- جدول المستخدمين
create table if not exists profiles (
  id uuid references auth.users primary key,
  email text,
  full_name text,
  username text unique,
  created_at timestamptz default now()
);

-- جدول الطلبات
create table if not exists orders (
  id uuid default gen_random_uuid() primary key,
  user_id uuid references auth.users,
  user_email text,
  user_name text,
  items jsonb,
  subtotal numeric,
  discount numeric default 0,
  total numeric,
  payment_method text,
  status text default 'completed',
  order_id text unique,
  created_at timestamptz default now()
);

-- قائمة انتظار البائعين
create table if not exists seller_waitlist (
  id uuid default gen_random_uuid() primary key,
  email text unique,
  created_at timestamptz default now()
);

-- تفعيل RLS
alter table profiles enable row level security;
alter table orders enable row level security;
alter table seller_waitlist enable row level security;

-- Policies
create policy "Anyone can insert orders" on orders for insert with check (true);
create policy "Anyone can insert waitlist" on seller_waitlist for insert with check (true);
create policy "Users see own orders" on orders for select
  using (user_email = current_setting('request.jwt.claims', true)::json->>'email');
```

### 2. أضف مفاتيحك في `index.html`:
```javascript
const SUPABASE_URL = 'https://YOUR_PROJECT.supabase.co';
const SUPABASE_ANON_KEY = 'eyJ...YOUR_ANON_KEY';
```

---

## 📁 هيكل الملفات

```
promptiq/
├── index.html        # الموقع كاملاً (Single File App)
└── README.md         # هذا الملف
```

---

## 🛠️ التقنيات المستخدمة

| التقنية | الاستخدام |
|---------|-----------|
| HTML5 / CSS3 / JS | Frontend كامل |
| Cairo + Space Mono | الخطوط |
| Supabase | Auth + Database |
| localStorage | حفظ السلة |

---

## 📦 طريقة الرفع على GitHub

```bash
git init
git add .
git commit -m "🚀 Initial commit — PromptIQ Marketplace"
git branch -M main
git remote add origin https://github.com/USERNAME/promptiq.git
git push -u origin main
```

---

## 📄 الترخيص
MIT License — يمكنك الاستخدام والتعديل بحرية.
