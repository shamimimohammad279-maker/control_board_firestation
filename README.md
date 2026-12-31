# B.A Control Board PWA (نسخه کامل v2)

این پکیج شامل تمام فایل‌های استاندارد مورد نیاز برای نصب و اجرای **آنلاین و آفلاین (PWA)** روی اندروید، iOS و دسکتاپ است.

## محتویات فایل زیپ:
- `index.html`: رابط کاربری کامل کنترل برد با متاتگ‌های نصب روی iOS و اندروید + بنر به‌روزرسانی نسخه جدید
- `offline.html`: صفحه پشتیبان در زمان قطع کامل اینترنت
- `manifest.json`: تنظیمات کامل PWA شامل آیکون‌های PNG و Maskable و Shortcut
- `sw.js`: Service Worker پیشرفته با کش‌کردن خودکار تمام فایل‌ها و قابلیت آپدیت نسخه
- `icons/`: آیکون‌های استاندارد `192x192.png`, `512x512.png`, `maskable-512x512.png`, `apple-touch-icon.png` و `icon.svg`
- `_headers` و `.htaccess`: تنظیمات هدر کش و MIME Type برای هاست‌های Netlify، Cloudflare Pages و cPanel/Apache

## نحوه اجرا و نصب:
1. تمام فایل‌ها را روی هاست دارای **HTTPS** (یا روی سیستم با `http://localhost` / Live Server) قرار دهید.
2. با مرورگر Chrome، Edge یا Safari باز کنید و گزینه **نصب اپ (Add to Home Screen / Install)** را بزنید.
