# Housh SEO · هوش سئو

**SEO intelligence and publishing automation inside WordPress.** For teams that use search data to decide what to fix, what to write, and what to report across WordPress and WooCommerce sites.

[English](#english) · [فارسی](#فارسی) · [العربية](#العربية)

## English

![English dashboard preview with search KPIs and a 90-day Search Console chart](housh-seo-dashboard-en.jpg)

*SEO dashboard — compare clicks, impressions, CTR, and average position, then open the crawl, content workspace, or reports from the same screen. The English visuals in this case study are adapted from the Persian interface and use demo data.*

### How it works

1. **Measure.** Connect Google Search Console or import a CSV, optionally connect GA4, and inspect search and site performance in WordPress.
2. **Prioritize.** Combine crawl findings, ranking changes, keyword opportunities, competitor research, and content gaps into a monthly plan.
3. **Publish.** Turn a selected topic into a calendar item and an AI-assisted draft. Review it manually or schedule articles under rules set by the editor.
4. **Review.** Track search trends and technical issues, link related content, and share a branded report with the client.

### Inside the WordPress plugin

| Area | What it does |
| --- | --- |
| **Dashboard, Search Console, CSV, GA4** | Shows clicks, impressions, click-through rate, average position, technical score, and search trends. Imports query and page data, tracks rankings over time, and adds GA4 sessions, conversions, and landing-page data when connected. |
| **Technical audit, index health, and rankings** | Checks internal URLs for HTTP status, titles, descriptions, headings, canonicals, robots directives, image alt text, and internal links. Reviews sitemap coverage and orphan pages, flags 404s, supports 301 redirects, and tracks drops in keyword position. PageSpeed Insights adds performance metrics. |
| **Strategy, opportunities, competitors, and keyword clusters** | Uses a site's impressions, CTR, ranking, and query intent to rank opportunities. Groups related keywords, flags pages competing for the same query, compares public pages on selected competitor sites, and suggests topics for a monthly plan. |
| **Calendar and publishing** | Shows planned topics, scheduled WordPress posts, and published articles together on a Solar Hijri calendar. Supports due-date based automation with editor-defined settings. Products stay in a manual review workflow. |
| **AI content and media** | Prepares article and WooCommerce product drafts. Provides controls for SEO metadata, links, and product attributes. Supports optional generated article imagery and checks the media library for missing alt text and other image issues. Content checks cover semantic relevance and readiness for answer engines and AI search. |
| **Multilingual internal links** | Detects article language in the background, selects related published articles in the same language, and inserts localized reading cards without rewriting stored post content. Editors control placement and rotation and can preview the card. |
| **Reports and settings** | Combines search KPIs, publishing activity, and audit findings in branded client reports and per-page technical reports. Includes period selection, print layout, and configurable appearance and publishing settings. |

### From the dashboard to publishing

#### Editorial calendar

![English content calendar preview with a Solar Hijri monthly grid and a topic form](housh-seo-calendar-en.jpg)

Schedule a topic with a date, target keyword, and optional brief. The calendar distinguishes what is planned, scheduled, and already published.

#### Smart internal linking

![English smart links preview showing language checks, rotation settings, and a related article card](housh-seo-smart-links-en.jpg)

Match related articles to the reader's language, configure how many cards appear, and rotate destinations. The public page reads a saved plan, so rendering a card does not make an AI request.

### Implementation decisions

- **Keep scheduled jobs recoverable.** Prepare content in stages and store progress so a failed run can resume the same topic. Retries use backoff, and overlapping runs share a lock.
- **Keep AI processing out of page loads.** Detect languages and plan links in background batches. Reuse saved results for unchanged content and rotate among saved destinations.
- **Keep editors in control.** Separate draft creation from publication, expose schedules and limits, and leave WooCommerce product publishing under manual review.
- **Keep insights tied to evidence.** Use imported data for site-specific opportunities. Treat search opportunity scores as relative signals rather than estimates of total search volume.

**Stack:** PHP · WordPress · WooCommerce · JavaScript · MySQL · WP-Cron · Chart.js · Google Search Console · GA4 · PageSpeed Insights.

This repository is a portfolio case study for a commercial WordPress plugin.

## فارسی

<div dir="rtl" lang="fa">

**هوش سئو، افزونهٔ وردپرس و ووکامرس برای تحلیل سئو، برنامه‌ریزی محتوا و اتوماسیون انتشار است.** تیم محتوا می‌تواند از دادهٔ جست‌وجو شروع کند، مشکل فنی و فرصت رشد را تشخیص دهد، موضوع انتخاب کند و نتیجهٔ کار را گزارش دهد.

- **داده و داشبورد:** اتصال Search Console یا ورود CSV، نمایش کلیک، نمایش، نرخ کلیک و میانگین جایگاه، و بررسی روند جست‌وجو؛ با اتصال GA4 می‌توان نشست‌ها، تبدیل‌ها و صفحات فرود را هم بررسی کرد.
- **سئوی فنی و ایندکس:** خزش لینک‌های داخلی، کنترل متادیتا، عنوان، هدینگ، کنونیکال، دستورهای robots و متن جایگزین تصاویر؛ بررسی صفحات یتیم، نقشهٔ سایت، خطای ۴۰۴، ریدایرکت ۳۰۱، PageSpeed و تاریخچهٔ رتبه.
- **فرصت و استراتژی:** اولویت‌بندی عبارت‌ها با داده‌های خود سایت، خوشه‌بندی کلمات، تشخیص رقابت صفحات یک سایت برای یک عبارت، بررسی صفحات عمومی رقبا و پیشنهاد برنامهٔ ماهانه.
- **تقویم، محتوا و رسانه:** تقویم شمسی برای موضوع‌های برنامه‌ریزی‌شده و پست‌های زمان‌بندی یا منتشرشده، پیش‌نویس مقاله و محصول با کمک هوش مصنوعی، تولید اختیاری تصویر و بررسی رسانه‌ها. انتشار خودکار برای مقاله است؛ محصول با بازبینی دستی منتشر می‌شود.
- **لینک‌سازی چندزبانه:** زبان مقاله‌ها در پس‌زمینه تشخیص داده می‌شود؛ کارت مقاله‌های مرتبط و هم‌زبان با چرخش مقصد نمایش داده می‌شود، بدون اینکه متن ذخیره‌شدهٔ مقاله بازنویسی شود.
- **گزارش و تنظیمات:** گزارش اختصاصی مشتری و گزارش فنی صفحه‌به‌صفحه، با امکان انتخاب بازه و نسخهٔ مناسب چاپ؛ تنظیم ظاهر، تقویم و قواعد انتشار از پیشخوان.

**نکتهٔ اجرایی:** وضعیت کارهای زمان‌بندی‌شده ذخیره می‌شود تا پس از خطا از همان مرحله ادامه پیدا کنند. پیشنهاد لینک در پس‌زمینه ساخته می‌شود و هنگام باز شدن صفحهٔ عمومی، افزونه از نتیجهٔ ذخیره‌شده استفاده می‌کند.

در تصاویر انگلیسی، داشبورد، تقویم و لینک‌سازی را با دادهٔ نمونه می‌بینید.

</div>

## العربية

<div dir="rtl" lang="ar">

**Housh SEO إضافة لـ WordPress وWooCommerce لتحليل أداء البحث وتخطيط المحتوى وأتمتة نشره.** تساعد فرق المحتوى على الانتقال من بيانات البحث إلى تحديد الأولويات والتنفيذ وإعداد التقارير.

- **البيانات ولوحة التحكم:** ربط Google Search Console أو استيراد CSV ومتابعة النقرات ومرات الظهور ونسبة النقر ومتوسط الموضع. يعرض الربط مع GA4 الجلسات والتحويلات والصفحات المقصودة.
- **الفحص التقني والفهرسة:** زحف الروابط الداخلية وفحص العناوين والبيانات الوصفية والروابط الأساسية وتعليمات robots والنصوص البديلة. يشمل تتبع الترتيب والصفحات اليتيمة وخرائط الموقع وأخطاء 404 وإعادة التوجيه 301 وقياسات PageSpeed.
- **الفرص والاستراتيجية:** ترتيب فرص الكلمات المفتاحية استناداً إلى بيانات الموقع، وتجميع الكلمات المرتبطة، واكتشاف الصفحات المتنافسة على الاستعلام نفسه، ومقارنة الصفحات العامة للمنافسين لإعداد خطة شهرية.
- **التقويم والمحتوى والوسائط:** تقويم هجري شمسي للموضوعات المخطط لها والمقالات المجدولة والمنشورة، ومسودات للمقالات والمنتجات بمساعدة الذكاء الاصطناعي، وفحص الوسائط وإنشاء صور اختياري. يظل نشر المنتجات خاضعاً للمراجعة اليدوية.
- **الربط الداخلي متعدد اللغات:** تحديد لغة المقالات في الخلفية وعرض بطاقات لمقالات مرتبطة باللغة نفسها، مع تبديل الوجهات دورياً ومن دون إعادة كتابة المحتوى المخزّن.
- **التقارير والإعدادات:** تقارير للعملاء وتقارير تقنية لكل صفحة، مع اختيار الفترة وتنسيق للطباعة وإعدادات للمظهر وقواعد النشر من لوحة التحكم.

**التنفيذ:** تحفظ المهام المجدولة مرحلتها لتستأنف العمل بعد الخطأ، وتُعدّ روابط القراءة في الخلفية ليعرضها الموقع من النتائج المخزّنة.

تعرض الصور الإنجليزية لوحة التحكم والتقويم والربط الداخلي باستخدام بيانات توضيحية.

</div>
