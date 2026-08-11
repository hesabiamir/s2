# یادداشت انتشار SENTINEL 8.25.0 — R29 Performance & Reliability

## وضعیت انتشار

این بسته یک **Release Candidate آفلاین** است. همه بررسی‌های قابل‌اجرا در محیط فعلی انجام می‌شوند، اما استقرار Production همچنان به Build واقعی Docker روی Python 3.12، PostgreSQL، Redis، Telegram، Gemini و MT5 در Staging نیاز دارد.

## مهم‌ترین تغییرات

### اتوماسیون مدیریتی V2

- اتصال Event Bus واقعی به ثبت‌نام، پرداخت، تیکت، سیگنال، کمپین، لینک، مسابقه، مأموریت، Incident، Provider و MT5.
- استانداردسازی `automation_outbox` و رفع تعارض list/dict.
- جداسازی Idempotency اجرای آزمایشی و واقعی.
- امکان Retry پس از خطا و انتقال Webhook ناموفق به Dead Letter Queue.
- اجرای اتمیک اکشن‌های هر Rule با Rollback بخش‌های تغییرکرده.
- Cooldown بر اساس Entity، شمارش خطاهای متوالی و توقف خودکار Rule خراب.
- اعتبارسنجی یکسان Create و Update Rule.
- محدودسازی Webhook به HTTPS، Allowlist تولید، جلوگیری از SSRF، محدودیت Header و Body و پاسخ حداکثر ۸ کیلوبایت.
- اجرای Trigger-aware برای جلوگیری از اسکن تاریخچه‌های نامرتبط.

### دستیار اجرایی Gemini

- تأیید انسانی عملیات حساس به سیاست Backend غیرقابل‌دورزدن تبدیل شد.
- فرمان صوتی پس از نمایش Transcript و تأیید یک‌بارمصرف ادمین اجرا می‌شود.
- Retry، Backoff، Safety Settings و کنترل خطای Provider برای صوت و تصویر یکپارچه شد.
- مدل‌های پیش‌فرض به `gemini-3.5-flash`، `gemini-3.1-flash-image` و `gemini-3.1-flash-lite-image` ارتقا یافتند.
- دسترسی کامل و حالت Autonomous به‌صورت پیش‌فرض خاموش هستند.

### تبلیغات Gemini

- Decode و Verify واقعی PNG/JPEG/WebP با Pillow.
- حذف EXIF و Metadata و ذخیره Canonical PNG با مجوز فایل محدود.
- کنترل حجم، رزولوشن، Pixel Bomb، Animation و Hash زنده فایل.
- قفل QA به نسخه دقیق متن و Asset؛ هر تغییر تأیید قبلی را باطل می‌کند.
- بررسی ادعاهای مالی ممنوع و طول Caption.
- الزام مسیر پایدار در Production و پاک‌سازی دوره‌ای Assetهای قدیمی.
- محدودیت کل فضای ذخیره‌سازی و حذف Prompt Preview در Production.

### مرکز فرماندهی و جست‌وجو

- اصلاح شمارش VIP فعال، تیکت و سیگنال تکراری، کاربر فعال ۳۰ روزه و شاخص‌های امروز.
- جست‌وجوی Permission-aware با ایندکس کش‌شده Exact/Token/Trigram.
- Top-K به‌جای Sort کامل و خروج اجرای سنگین از Event Loop.
- Transactionهای فقط‌خواندنی برای Dashboard، Search، Rule List و Ad Summary.
- دکمه مستقیم برای بازکردن CRM، تیکت، سیگنال، کمپین، آموزش، مأموریت و ادمین مرتبط.
- Invalidation فوری Cache پس از Commit و TTL سه‌ثانیه‌ای برای چند Worker.

### بسته‌بندی و Quality Gate

- اجرای کامل تمام تست‌ها به‌جای زیرمجموعه ۴۶۱ تستی.
- اضافه‌شدن تست‌های رفتاری R29 برای اتوماسیون، Webhook، Voice، Ads، Search و Performance.
- پوشش فایل‌های R29 در فهرست Critical Coverage.
- Budget عملکرد R29 به Quality Gate اضافه شد.
- Runtime Bundle مستقل شد و تست‌های مخصوص Outer Package از Runtime حذف شدند.
- گزارش‌های قدیمی و متناقض Railway از بسته نهایی حذف می‌شوند.
- Recovery قطعی Coverage پس از Teardown معیوب با استفاده از داده Parallel معتبر.

## نتیجه محلی پیش از بسته‌بندی

- ۵۴۵ تست موفق، صفر شکست و صفر Skip.
- پوشش کل Branch-aware: ۲۸٪.
- پوشش مسیرهای بحرانی: ۷۶٪.
- جست‌وجوی مصنوعی ۱۵٬۰۰۰ رکورد: Cold حدود ۲۷۲ میلی‌ثانیه، Warm P95 حدود ۰٫۶ میلی‌ثانیه.
- Event Bus روی ۶۰٬۰۰۰ رکورد نامرتبط: حدود ۱۵ میلی‌ثانیه.

اعداد عملکرد، Benchmarks مصنوعی محیط فعلی هستند و جایگزین Load Test زنده Railway نیستند.

## Railway Runtime Binding Fix R2
- ثبت callback فرمان صوتی در رجیستری Feature Export.
- رفع Globalهای تعریف‌نشده در Jobهای نگه‌داری و ثبت ژورنال.
- افزودن آزمون مونتاژ کامل Application و اسکن Bytecode Runtime.

## R37 — مسابقه در Mini App
- بخش «مسابقه‌ها» به Mini App اضافه شد.
- کاربر می‌تواند از داخل Mini App در پیش‌بینی قیمت، مسابقه چارت، مسابقه کندل و جهت بازار بعد از خبر شرکت کند.
- پاسخ‌ها مستقیماً در همان دیتابیس و موتور مسابقات ربات تلگرام ثبت می‌شوند؛ دیتابیس موازی ایجاد نشده است.
- وضعیت شرکت قبلی، تعداد شرکت‌کنندگان، پایان مسابقه و امتیاز جایزه نمایش داده می‌شود.
- نتایج اخیر مسابقه‌های خود کاربر و امتیاز/رتبه قابل مشاهده است.
- تصاویر مسابقه قیمت و چارت از طریق API احراز هویت‌شده Mini App نمایش داده می‌شوند و Telegram file_id به کلاینت افشا نمی‌شود.
