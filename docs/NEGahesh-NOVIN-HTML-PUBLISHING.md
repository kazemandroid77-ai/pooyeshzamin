# انتشار محتوای نگرش نوین

این مخزن برای ساخت و انتشار نسخه‌های نصب پویش زمین استفاده می‌شود. محتوای نگرش نوین از مسیر API اختصاصی Supabase منتشر می‌شود؛ این سند فقط راهنمای اتصال مخزن انتشار به فرایند محتوای اصلی است.

## مرجع فنی

مستند کامل و قرارداد OpenAPI در مخزن اصلی قرار دارند:
- \`ModernOutlook/pooyeshzamin/docs/CHATGPT-CONTENT-PUBLISHING.md\`
- \`ModernOutlook/pooyeshzamin/docs/chatgpt-content-publisher.openapi.yaml\`

Endpoint انتشار:
\`POST https://xuztzwprmswemmutgnvf.supabase.co/functions/v1/content-api/api/content/showcase\`

## Secret ناشر

توکن خام ناشر نباید در این مخزن، GitHub Actions Secretهای عمومی ساخت APK، فایل HTML یا commit ذخیره شود. رجیستری hashها در Supabase Edge Function Secret با نام \`PZ_CONTENT_PUBLISH_TOKENS\` نگهداری می‌شود.

قالب توکن:
\`pzcp_<key-id>.<random-secret>\`

برای هر GPT/حساب ChatGPT یک شناسه و secret مستقل بسازید. فقط SHA-256 بخش random-secret در رجیستری Supabase ذخیره می‌شود. برای افزودن یا لغو دسترسی یک ناشر، همان Secret را در Supabase به‌روزرسانی کنید.

## انتشار

1. محتوای HTML فارسی و راست‌چین را آماده و پیش‌نمایش کنید.
2. در ChatGPT Action، OpenAPI مخزن اصلی را وارد کنید و Bearer token همان ناشر را تنظیم کنید.
3. پیش از هر انتشار تأیید صریح بگیرید و برای هر نسخه یک \`Idempotency-Key\` جدید بفرستید.
4. پاسخ موفق باید \`ok: true\` و \`contentId\` معتبر داشته باشد.
5. پس از انتشار، محتوای فعال و آرشیو را در هر سه پنل بررسی کنید.

## محدودیت‌ها

- حداکثر HTML: ۲۵۰٬۰۰۰ نویسه.
- حداکثر متن ساده: ۴٬۰۰۰ نویسه.
- حداکثر ۳ تلاش در دقیقه برای هر کلید.
- سقف آرشیو: ۵۰۰۰ نسخه.
- محتوای HTML در iframe محدودشده نمایش داده می‌شود؛ به اجرای JavaScript اتکا نکنید.

این فرایند به فایل‌های ساخت/انتشار APK یا Windows وابسته نیست و انتشار محتوا نباید به اجرای workflow نصب‌کننده‌ها گره بخورد.
