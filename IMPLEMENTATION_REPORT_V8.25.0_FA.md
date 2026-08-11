# گزارش پیاده‌سازی SENTINEL 8.25.0 — R29

## هدف

اصلاح خطاهای ممیزی R28، افزایش قابلیت اطمینان اتوماسیون و Gemini، کاهش عملیات Blocking و آماده‌سازی یک Release Candidate قابل‌آزمایش روی Railway.

## نتیجه ممیزی ۵۶ موردی

- ۴۷ مورد بسته‌شده کامل.
- ۴ مورد کاهش ریسک یا اصلاح جزئی.
- ۵ مورد نیازمند محیط Staging یا بازآرایی معماری بلندمدت.
- هیچ نقص بحرانی P0 باز باقی نمانده است.

## اصلاحات معماری

### ۱. مسیر تراکنش دیتابیس

- عملیات خواندنی از `with_db` به `with_db_read` منتقل شد.
- Event Bus داخل Commit معتبر اجرا می‌شود.
- Cache جست‌وجو فقط بعد از Commit واقعی باطل می‌شود.
- اکشن‌های یک Rule روی Snapshot محدود از Sectionهای قابل‌تغییر اجرا و در خطا Rollback می‌شوند.

### ۲. Event Bus و Dispatcher

- Diff هر Section فقط یک‌بار محاسبه می‌شود.
- تنها Domainهایی پردازش می‌شوند که Trigger فعال دارند.
- Scheduler برای VIP expiry و Trigger زمان‌بندی‌شده Watermark پایدار دارد.
- Webhook Jobها Claim Lease، Retry نمایی، Max Attempts و Dead Letter دارند.
- یک `httpx.AsyncClient` مشترک در هر Batch برای Connection Reuse استفاده می‌شود.

### ۳. AI Control Plane

- Gemini فقط از Action Registry رسمی عبور می‌کند.
- عملیات حساس حتی برای Owner به Human Confirmation نیاز دارند.
- Voice Transcript دارای Token یک‌بارمصرف و انقضای پنج‌دقیقه‌ای است.
- خطاهای Finish Reason، Prompt Feedback، Base64 و MIME به‌صورت جدا کنترل می‌شوند.

### ۴. جست‌وجو و Dashboard

- ایندکس Process-local شامل Exact IDs، Token Posting و Trigram Posting است.
- Candidate Set محدود و نتیجه با `heapq.nlargest` تولید می‌شود.
- Cache حداکثر سه ثانیه در Worker دیگر قدیمی می‌ماند و در Worker نویسنده فوراً باطل می‌شود.
- نتیجه‌ها Permission-aware و دارای Callback عملیاتی معتبر هستند.

## اصلاحات امنیتی

- Fail-closed شدن تأیید عملیات حساس.
- Allowlist اجباری Webhook در Production.
- جلوگیری از IP خصوصی، Loopback، Link-local، Reserved و Port غیر 443.
- محدودیت ۶۴ کیلوبایت Body و ۲۰ Header.
- Decode واقعی تصویر و جلوگیری از Decompression Bomb.
- ذخیره تصویر Canonical بدون Metadata.
- حذف شناسه شخصی ادمین اصلی از Template توزیعی.
- پیش‌فرض Safety برابر `BLOCK_MEDIUM_AND_ABOVE` و Full Access خاموش.

## تست‌های افزوده

تست‌های جدید رفتار واقعی این مسیرها را پوشش می‌دهند:

- تمام Domainهای Event Bus.
- Trigger Filtering و جلوگیری از اسکن نامرتبط.
- Claim، Retry، Dead Letter و Success در Dispatcher.
- DNS و SSRF Webhook.
- Scheduler و Cleanup دوره‌ای.
- اجرای مجموعه اکشن‌های اتوماسیون و Guardها.
- QA، Approval، Schedule و Cleanup تبلیغ.
- Navigation مستقیم Search.
- الزام Read Transaction.
- Budget عملکرد Blocking.

## Benchmark محلی

| سناریو | نتیجه |
|---|---:|
| ساخت ایندکس و جست‌وجوی Cold روی ۱۵٬۰۰۰ سند | حدود ۲۷۲ ms |
| Warm Search Median | حدود ۰٫۵۶ ms |
| Warm Search P95 | حدود ۰٫۶۰ ms |
| Event Bus با ۶۰٬۰۰۰ رکورد نامرتبط | حدود ۱۵ ms |

## موارد باقی‌مانده

- Lock ترانزیتی Hash-pinned باید در Linux/Python 3.12 متصل به Package Index ساخته شود.
- Docker Build واقعی `--no-cache` و Image Digest در این محیط در دسترس نیست.
- Telegram/PostgreSQL/Redis/Gemini/MT5 باید روی Staging زنده Attest شوند.
- جست‌وجوی فعلی Hybrid Lexical و Typo-tolerant است؛ Embedding/Vector Search پیاده نشده است.
- Fragmentهای قدیمی `bot_runtime` هنوز به Namespace Injection وابسته‌اند و بازآرایی آن‌ها پروژه مستقلی است.
- ماژول‌های بزرگ و Broad Exceptionهای Legacy نیازمند Refactor مرحله‌ای هستند.

## اصلاح تکمیلی Build
خطای `NameError: ai_voice_transcript_action` و سه Global پنهان دیگر رفع شدند. Gate جدید تمام توابع Runtime و Handlerهای Application را پیش از ساخت Docker بررسی می‌کند.
