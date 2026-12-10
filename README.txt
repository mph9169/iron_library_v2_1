Iron Library PWA
================
فایل‌ها: index.html, sw.js, manifest.webmanifest و آیکن‌ها باید کنار هم و روی HTTPS (یا localhost) باشند.
باز کردن مستقیم index.html با file:// فقط خود برنامه را اجرا می‌کند؛ نصب و آفلاین‌شدن کار نمی‌کند.

روش ۱ (رایگان، آنلاین): پوشه را روی Netlify Drop (app.netlify.com/drop)، GitHub Pages یا Cloudflare Pages آپلود کن و لینک HTTPS را روی گوشی باز کن.
روش ۲ (تست محلی): در پوشه بزن: python3 -m http.server 8000  و آدرس http://localhost:8000 را باز کن.

نصب: اندروید/کروم → دکمهٔ «نصب اپ» یا منوی مرورگر → Install app.
آیفون/Safari → دکمهٔ Share → Add to Home Screen.

به‌روزرسانی: هر بار index.html را عوض کردی، مقدار V در sw.js را عوض کن (مثلاً iron-library-v2.2).
