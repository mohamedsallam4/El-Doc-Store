<div align="center">

<!-- Animated Main Title Banner -->
<a href="https://eldoc-store.vercel.app">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=800&size=38&duration=2500&pause=2000&color=0F172A&center=true&vCenter=true&width=860&height=65&lines=EL+DOC+SNEAKERS+ATELIER;LUXURY+E-COMMERCE+%26+ADMIN+SUITE" alt="EL DOC Store" />
</a>

<!-- Animated Subtitle Typing SVG -->
<a href="https://eldoc-store.vercel.app">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=19&duration=3200&pause=1000&color=10B981&center=true&vCenter=true&multiline=true&repeat=true&width=860&height=70&lines=Real-Time+Inventory+%E2%80%A2+Live+USD%2FEGP+Currency+%E2%80%A2+Dynamic+Promo+Codes;Instant+WhatsApp+Dispatch+%E2%80%A2+PDF+Invoices+%E2%80%A2+CSV+Sales+Export" alt="Typing SVG" />
</a>

<br/>

<!-- Language Switcher Buttons (Default: English | Toggle: Arabic) -->
<p align="center">
  <a href="#-english-documentation">
    <img src="https://img.shields.io/badge/🌐_Language-English_(Default)-0F172A?style=for-the-badge" alt="English" />
  </a>
  &nbsp;&nbsp;
  <a href="#-النسخة-العربية-arabic-version">
    <img src="https://img.shields.io/badge/🌐_اللغة-التبديل_إلى_العربية_(Arabic)-10B981?style=for-the-badge" alt="Arabic" />
  </a>
</p>

<!-- Tech & Platform Badges -->
<p align="center">
  <img src="https://img.shields.io/badge/Flutter-Web%203.x-02569B?style=for-the-badge&logo=flutter&logoColor=white" alt="Flutter Web" />
  <img src="https://img.shields.io/badge/Dart-3.2%2B-0175C2?style=for-the-badge&logo=dart&logoColor=white" alt="Dart" />
  <img src="https://img.shields.io/badge/Backend-Supabase%20%26%20PostgreSQL-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white" alt="Supabase" />
  <img src="https://img.shields.io/badge/Hosting-Vercel%20Production-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Vercel" />
  <img src="https://img.shields.io/badge/Documents-PDF%20Invoices%20%26%20CSV-DC2626?style=for-the-badge&logo=adobeacrobatreader&logoColor=white" alt="PDF & CSV" />
</p>

<p align="center">
  <b>A modern, full-stack luxury sneaker E-commerce web platform & executive management dashboard engineered with Flutter Web and Supabase—featuring real-time inventory sync, dynamic promo codes, automated PDF receipts, and instant WhatsApp order dispatch.</b>
</p>

[Live Demo](https://eldoc-store.vercel.app) • [Key Features](#-key-features) • [E-Commerce Workflow](#-end-to-end-e-commerce-workflow) • [Pricing & Discount Engine](#-pricing--dynamic-promo-engine) • [Project Architecture](#-project-architecture) • [Quick Start](#-installation--quick-start)

</div>

---

<div id="-english-documentation">

## 🎬 Live Storefront Preview

<div align="center">
  <img src="https://placehold.co/1000x480/0A0A0A/FFFFFF.png?text=EL+DOC+SNEAKERS+ATELIER+%7C+Luxury+Storefront+%26+Executive+Admin+Dashboard" alt="EL DOC Store Preview" width="92%" />
  <br/>
  <sub><i>Minimalist Monochromatic Storefront with Dark/Light Mode, Bilingual Support (EN/AR), Live Currency Conversion, and Real-Time Control Suite.</i></sub>
</div>

---

## 🚀 Key Features

| Module | Capabilities & Technical Highlights |
| :--- | :--- |
| **👟 Luxury Storefront & Smart Catalog** | Responsive grid architecture tailored for mobile and desktop. Features predictive live search, EU size filtering (`40–45`), gender/collection sorting (`Men`, `Women`, `New Arrivals`, `Best Sellers`), and full **Dark/Light Mode** & **English/Arabic (RTL/LTR)** toggling. |
| **💱 Live Currency Converter (`USD` / `EGP`)** | Instantaneous storefront-wide currency switching between US Dollars (`$`) and Egyptian Pounds (`EGP`), dynamically updating product cards, shopping bag totals, digital receipts, and PDF invoices. |
| **🛍️ Persistent Bag & Wishlist Engine** | Powered by `SharedPreferences` and `ChangeNotifier` state management to retain customer cart items, quantities, selected sizes, and wishlisted sneakers across browser sessions and page reloads. |
| **🎟️ Dynamic Promo Code Engine** | Real-time discount validation against Supabase (`promo_codes` table). Automatically verifies active status, usage limits (`max_uses`), calculates percentage discounts, and increments usage counters upon checkout. |
| **📲 Instant WhatsApp Dispatch & PDF Invoices** | Automated Cash-on-Delivery (COD) checkout that deducts variant stock in real time, generates a pre-formatted **WhatsApp order confirmation message**, and exports downloadable **Official PDF Invoices** via `pdf` & `printing`. |
| **📦 Real-Time Order Tracking Portal** | Self-service customer portal allowing shoppers to track their order lifecycle (`Confirmed` ➔ `On The Way` ➔ `Delivered`) via a visual timeline using their registered phone number. |
| **🎛️ Executive Admin Control Suite** | Password-protected dashboard featuring **Supabase Realtime WebSockets** for instant new-order alerts, multi-image sneaker suite uploader (`Supabase Storage`), live stock management, promo code creator, store link settings, and **1-Click CSV Order Export**. |

---

## 🔄 End-to-End E-Commerce Workflow

```mermaid
flowchart LR
    A[👟 Customer Browsing<br/>Filter / Search / USD-EGP] --> B[🛍️ Persistent Bag<br/>Size Selection & Wishlist]
    B --> C{🎟️ Promo Code<br/>Supabase Validation}
    C -->|Valid| D[📝 COD Checkout<br/>Auto Stock Deduction]
    D --> E[📄 Official PDF Invoice<br/>Client-Side Generation]
    D --> F[📲 WhatsApp Dispatch<br/>Pre-filled Order Summary]
    D -->|Realtime Stream| G[🎛️ Admin Control Suite<br/>Status Update & CSV Export]

    style A fill:#0F172A,stroke:#38BDF8,color:#fff
    style B fill:#1E293B,stroke:#94A3B8,color:#fff
    style C fill:#B45309,stroke:#F59E0B,color:#fff
    style D fill:#059669,stroke:#34D399,color:#fff
    style E fill:#DC2626,stroke:#F87171,color:#fff
    style F fill:#16A34A,stroke:#4ADE80,color:#fff
    style G fill:#7C3AED,stroke:#C084FC,color:#fff
```

---

## 🧮 Pricing & Dynamic Promo Engine

<details>
<summary><b>Click to expand the Checkout Calculation & Inventory Deduction Logic</b></summary>
<br/>

### 1. Dynamic Checkout & Promo Formula
When a customer applies a promo code in the shopping drawer, the system queries Supabase in real time to verify `is_active == true` and `times_used < max_uses`:

$$\text{Subtotal} = \sum_{i=1}^{n} (\text{Item Price}_i \times \text{Quantity}_i)$$

$$\text{Discount Amount} = \text{Subtotal} \times \left(\frac{\text{Discount Percentage}}{100}\right)$$

$$\text{Final Payable} = \text{Subtotal} - \text{Discount Amount}$$

### 2. Automated Stock & Promo Synchronization
Upon clicking **Confirm Order**:
1. An order record is inserted into the `orders` table alongside itemized rows in `order_items`.
2. Each purchased variant's `stock_quantity` in `product_variants` is atomically decremented (`max(0, currentStock - orderedQty)`).
3. If a promo code was used, `times_used` increments by `1`, and `is_active` automatically flips to `false` if `times_used >= max_uses`.

</details>

---

## 🗂️ Project Architecture

```text
eldoc_store/
├── lib/
│   ├── main.dart                  # App initialization, Supabase setup, Theme & State restoration
│   ├── home_screen.dart           # Main Storefront, Hero Slider, Catalog, Cart/Wishlist Drawers & PDF Engine
│   ├── admin_dashboard.dart       # Executive Control Suite, Inventory CRUD, Realtime Orders, Promo & CSV Export
│   ├── cart_manager.dart          # Persistent Shopping Cart state & local storage serialization
│   └── wishlist_manager.dart      # Persistent Wishlist state & favorite toggling logic
├── web/
│   ├── index.html                 # Flutter Web entry point & SEO metadata
│   └── _redirects                 # SPA routing fallback rules
└── pubspec.yaml                   # Dependencies (supabase_flutter, pdf, printing, shimmer, google_fonts, ionicons)
```

---

## 🛠️ Installation & Quick Start

### Prerequisites
- **Flutter SDK** (`>= 3.2.0`) & **Dart SDK** (`>= 3.2.0`)
- **Supabase Project** with the following tables configured:
  - `products` & `product_variants`
  - `orders` & `order_items`
  - `promo_codes`
  - `product_reviews`
  - `store_settings`
- **Supabase Storage Bucket** named `eldoc-store` (set to **Public**)

### Run Locally & Deploy

```bash
# 1. Clone the repository
git clone https://github.com/mohamedsallam4/El-Doc-Store.git
cd El-Doc-Store

# 2. Install dependencies
flutter pub get

# 3. Run locally on Chrome
flutter run -d chrome

# 4. Build for Production Web
flutter build web --release

# 5. Deploy to Vercel
cd build/web
vercel --prod
```

</div>

---

<div dir="rtl" align="right" id="-النسخة-العربية-arabic-version">

## 🇪🇬 النسخة العربية — متجر EL DOC للأحذية الرياضية الفاخرة

> **تبديل اللغة:** [العودة إلى النسخة الإنجليزية (Back to English) ⬆️](#-english-documentation)

### 🚀 أبرز مميزات المتجر ولوحة الإدارة
- **👟 واجهة متجر فاخرة ومتجاوبة:** تصميم عصري متوافق مع شاشات الكمبيوتر والهواتف الذكية، يدعم الوضع الليلي والنهاري (`Dark/Light Mode`) والتبديل الفوري بين اللغة العربية والإنجليزية.
- **💱 محوّل عملات تفاعلي (`USD` / `EGP`):** إمكانية تغيير العملة في كامل المتجر بين الدولار الأمريكي والجنيه المصري بضغطة زر، مع تحديث تلقائي للأسعار في البطاقات والسلة والفواتير.
- **🛍️ سلة تسوق ومفضلة دائمة:** حفظ المنتجات والمقاسات المختارة في ذاكرة المتصفح (`SharedPreferences`) لضمان عدم ضياعها عند تحديث الصفحة.
- **🎟️ نظام كوبونات خصم ديناميكي:** التحقق من صلاحية أكواد الخصم مباشرة من قاعدة بيانات **Supabase**، وتحديث عداد مرات الاستخدام تلقائياً عند إتمام كل طلب.
- **📲 تأكيد فوري عبر واتساب وفواتير PDF:** بمجرد تأكيد الطلب بنظام الدفع عند الاستلام، يتم خصم الكميات من المخزون آلياً، وتوليد فاتورة رسمية بصيغة **PDF** قابلة للتحميل، مع زر لإرسال تفاصيل الطلب منسقة مباشرة إلى واتساب المتجر.
- **📦 بوابة تتبع الشحنات للعملاء:** يتيح للعميل إدخال رقم هاتفه لمتابعة حالة طلبه لحظياً (`تم التأكيد` ➔ `في الشحن` ➔ `تم التسليم`).
- **🎛️ لوحة تحكم تنفيذية (Admin Dashboard):**
  - تنبيهات صوتية وبصرية فورية عند وصول أي طلب جديد عبر **Supabase Realtime**.
  - إضافة وتعديل المنتجات ورفع صور متعددة لكل موديل وتحديد مخزون كل مقاس (`40 - 45`).
  - إنشاء وإدارة كوبونات الخصم وتفعيلها أو إيقافها لحظياً.
  - تصدير كشوف الطلبات وبيانات الشحن بضغطة زر إلى ملف **Excel / CSV**.

</div>

---

<div align="center">

### **Engineered & Developed by [Eng Mohamed Sallam](https://www.linkedin.com/in/mohamedsallam4/)**
*EL DOC — Luxury Sneakers E-Commerce & Executive Control Suite*

<br/>

<a href="https://eldoc-store.vercel.app">
  <img src="https://img.shields.io/badge/Live_Demo-eldoc--store.vercel.app-0F172A?style=for-the-badge&logo=vercel&logoColor=10B981" alt="Live Demo" />
</a>
&nbsp;&nbsp;
<a href="https://www.linkedin.com/in/mohamedsallam4/">
  <img src="https://img.shields.io/badge/LinkedIn-Eng_Mohamed_Sallam-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
</a>
&nbsp;&nbsp;
<a href="https://github.com/mohamedsallam4/El-Doc-Store">
  <img src="https://img.shields.io/badge/GitHub-Repository-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub Repository" />
</a>

<br/><br/>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,100:10B981&height=85&section=footer" width="100%" alt="Footer Wave" />

</div>
