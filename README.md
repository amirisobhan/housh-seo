# Housh SEO · هوش سئو

[English](#english) · [فارسی](#فارسی) · [العربية](#العربية)

## English

**A WordPress and WooCommerce toolkit for technical SEO, content planning, and publishing automation.** Housh SEO brings search data, site audits, and editorial workflows into the WordPress dashboard.

- **Find what to work on:** import Google Search Console data via OAuth or CSV, use Google Analytics 4 and PageSpeed Insights, and identify keyword opportunities, competing pages, and declining rankings.
- **Audit the site:** crawl internal URLs for metadata, indexing, broken links, and on-page issues; review findings in the dashboard and branded client reports.
- **Plan and publish:** use a Persian content calendar, generate AI-assisted article and product drafts, and schedule article publishing with configurable limits. Product drafts stay under manual control.
- **Link related content:** process posts in background batches, match published articles by language, and reuse saved link plans on public requests. Link cards are inserted without rewriting stored post content.

**Engineering:** Two PHP plugins separate the WordPress client from the central licensing and update service. The client handles SEO data and editorial workflows. The service manages license activation, distributes plugin updates, and routes AI requests with per-license usage limits. Scheduled content jobs retain their progress across failures so they can resume without starting from scratch.

**Stack:** PHP, WordPress, WooCommerce, JavaScript, WordPress REST API, WP-Cron, Google Search Console, GA4, PageSpeed Insights, AI text and image APIs.

## فارسی

<div dir="rtl" lang="fa">

**ابزار سئوی فنی، برنامه‌ریزی محتوا و اتوماسیون انتشار برای وردپرس و ووکامرس.** هوش سئو داده‌های جست‌وجو، بررسی فنی سایت و مدیریت محتوا رو در پیشخوان وردپرس یک‌جا جمع می‌کنه.

- **تحلیل داده:** ورود دادهٔ Search Console از راه OAuth یا CSV، بررسی داده‌های GA4 و PageSpeed Insights و شناسایی فرصت‌های کلمهٔ کلیدی، رقابت صفحات برای یک عبارت و افت رتبه.
- **بررسی فنی:** خزش صفحات داخلی برای بررسی متادیتا، وضعیت ایندکس و لینک‌های خراب، با نمایش نتیجه در پیشخوان و گزارش قابل ارائه با برند مشتری.
- **برنامه‌ریزی و انتشار:** تقویم محتوای شمسی، پیش‌نویس مقاله و محصول با کمک هوش مصنوعی و انتشار زمان‌بندی‌شدهٔ مقاله با سقف قابل تنظیم. انتشار محصول تحت کنترل کاربر می‌مونه.
- **لینک‌سازی چندزبانه:** افزونه مطالب رو در پس‌زمینه بررسی می‌کنه، مقاله‌های مرتبط و هم‌زبان رو انتخاب می‌کنه و کارت‌ها رو بدون بازنویسی متن ذخیره‌شدهٔ مقاله نمایش می‌ده.

**معماری:** دو افزونهٔ PHP داریم: افزونهٔ مشتری برای تحلیل و تولید محتوا، و سرویس مرکزی برای فعال‌سازی لایسنس، توزیع به‌روزرسانی و مدیریت سقف مصرف هوش مصنوعی برای هر لایسنس. پردازش زمان‌بندی‌شدهٔ محتوا مرحلهٔ انجام کار رو نگه می‌داره تا بعد از خطا از همون‌جا ادامه پیدا کنه.

**فناوری‌ها:** PHP، WordPress، WooCommerce، JavaScript، WordPress REST API، WP-Cron، Google Search Console، GA4، PageSpeed Insights و APIهای تولید متن و تصویر.

</div>

## العربية

<div dir="rtl" lang="ar">

**أداة لتحسين محركات البحث تقنياً وتخطيط المحتوى وأتمتة نشره على WordPress وWooCommerce.** يجمع Housh SEO بيانات البحث وفحص الموقع وسير عمل المحتوى في لوحة تحكم واحدة.

- **تحليل البيانات:** استيراد بيانات Google Search Console عبر OAuth أو CSV، والاستفادة من GA4 وPageSpeed Insights لاكتشاف فرص الكلمات المفتاحية وتنافس الصفحات وتراجع الترتيب.
- **الفحص التقني:** زحف الصفحات الداخلية لفحص البيانات الوصفية والفهرسة والروابط المعطّلة، وعرض النتائج في لوحة التحكم وتقارير مخصّصة للعملاء.
- **تخطيط المحتوى ونشره:** تقويم محتوى هجري شمسي، ومسودات للمقالات والمنتجات بمساعدة الذكاء الاصطناعي، وجدولة نشر المقالات ضمن حدود قابلة للتعديل. يظل نشر المنتجات يدوياً.
- **الربط الداخلي متعدد اللغات:** معالجة المقالات في الخلفية واختيار مقالات منشورة باللغة نفسها، ثم عرض بطاقات الروابط من دون إعادة كتابة المحتوى المخزّن.

**البنية التقنية:** إضافتان بلغة PHP تفصلان وظائف تحليل البيانات والمحتوى عن الخدمة المركزية لتفعيل التراخيص وتوزيع التحديثات وتحديد حصص استخدام الذكاء الاصطناعي. تحتفظ مهام المحتوى بمرحلتها عند حدوث خطأ، لتستأنف العمل من حيث توقفت.

**التقنيات:** PHP وWordPress وWooCommerce وJavaScript وWordPress REST API وWP-Cron وGoogle Search Console وGA4 وPageSpeed Insights وواجهات توليد النصوص والصور.

</div>

## Interface / تصاویر محیط افزونه / صور الواجهة

| WordPress client · افزونهٔ مشتری | License server · سرور لایسنس |
| --- | --- |
| ![SEO dashboard navigation](housh-seo-workflows.png) | ![Empty license creation form](housh-seo-license-form.png) |
