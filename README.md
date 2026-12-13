# گل‌رسان | Vue 3 + Vite

برای اجرای محلی از Node.js 22 استفاده کنید.

```sh
npm ci
npm run dev
```

برای ساخت خروجی استاتیک لیارا دستور `npm run build` را اجرا کنید. محتویات داخل dist را زیپ کنید.

برای GitHub Pages تمام محتویات این پوشه شامل .github را در ریشه مخزن بگذارید. در Settings → Pages گزینه GitHub Actions را انتخاب کنید و از بخش Actions گردش کار Deploy Golresan را روی main اجرا کنید. پس از تغییر Custom domain گردش کار را دوباره اجرا کنید تا مسیر فایل‌ها به‌روز شود.

متن اسلایدها در src/slides.js، حرکت و برش‌ها در src/Hero.vue و محتوای صفحات در src/pages قرار دارد. برش‌های CSS مخصوص همین تصاویر است.
