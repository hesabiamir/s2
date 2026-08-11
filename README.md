# SENTINEL 8.25.0

نسخهٔ یکپارچهٔ ربات تلگرام و Mini App سنتینل برای استقرار روی Railway. مسیرهای سیگنال، پرداخت، ژورنال، پشتیبانی، کمپین و پنل مدیریت از دیتابیس و سرویس‌های مشترک استفاده می‌کنند.

> این بسته **Release Candidate** است. تأیید نهایی Production به تست زنده Telegram، PostgreSQL، Redis و Docker روی محیط Railway نیاز دارد.

## تغییر مهم نسخه 8.25.0 — Admin Command OS R29

- بازطراحی مرکز فرماندهی ادمین به داشبورد عملیاتی زنده با اقدام‌های اولویت‌دار، شاخص‌ها، پیشنهادها و دکمه‌های مستقیم.
- تبدیل Gemini مدیر به دستیار اجرایی مبتنی بر Action Registry؛ گزارش، پیش‌نویس، اجرای مجاز، Audit، Idempotency، Undo و صف تأیید انسانی.
- اجبار پیش‌نمایش و تأیید انسانی برای پرداخت، حذف، تغییر دسترسی و انتشار عمومی؛ حتی برای ادمین اصلی.
- فرمان صوتی فارسی/انگلیسی در گفت‌وگوی ادمین با تبدیل صوت به متن و اجرای همان مسیر امن فرمان متنی.
- جست‌وجوی سراسری Permission-aware در کاربران، پرداخت، سیگنال، تیکت، CRM، تبلیغ، آموزش، مسابقه، اتوماسیون، ژورنال، ادمین، لاگ و سیستم.
- موتور اتوماسیون V2 با Trigger، شرط‌های تو‌در‌تو، Action، Guard، Dry Run، Idempotency، Cooldown، سقف اجرا، Audit و توقف پس از خطا.
- مدیریت تبلیغات Gemini: تولید سه متن، انتخاب نسخه، ساخت تصویر، ذخیره امن، Hash/QA، تأیید انسانی، زمان‌بندی و ارسال تصویر به کانال و کاربران.
- گروه‌بندی کامل پنل در ۱۱ حوزه بدون حذف هیچ ماژول قدیمی و ارائه فرم‌های مشترک در Telegram و Mini App.

## تغییر مهم نسخه 8.22.4

- رفع خطای عمومی گفت‌وگوی Gemini که با پیام «خطای پیش‌بینی‌نشده» و شناسه پیگیری نمایش داده می‌شد.
- نگه‌داشتن Conversation State هنگام خطای Provider، Parser، دیتابیس یا اجرای ابزار.
- افزودن پاسخ بازیابی محلی بر پایه داده‌های واقعی Sentinel؛ برای تیکت‌ها، وضعیت، اولویت و موارد اخیر نمایش داده می‌شود.
- هدایت خودکار درخواست ادمین اصلی از حوزه عمومی مدیریت به حوزه مرتبط مانند تیکت، سیگنال، کانال، CRM، ریسک و سیستم.
- حذف ادعای نادرست «عملیات ذخیره شد» از Error Handler عمومی؛ رخداد با شناسه بازیابی ثبت می‌شود.
- حفظ کنترل مجوز مدیران فرعی و جلوگیری از عبور خودکار آن‌ها میان حوزه‌های مدیریتی.

## تغییرات رابط تلگرام نسخه قبلی

- Reply Keyboard پایین چت به‌طور کامل حذف شده است.
- هر کیبورد ذخیره‌شده از نسخه‌های قبلی با `ReplyKeyboardRemove` پاک می‌شود.
- دکمه سمت چپ کادر پیام تلگرام به منوی Commandهای ربات اختصاص یافته است.
- Mini App دیگر جای منوی Command را نمی‌گیرد و از دکمه داخل پیام یا فرمان `/miniapp` باز می‌شود.
- دکمه‌های «شروع مجدد» و «لغو عملیات» از منوی اصلی داخل پیام حذف شده‌اند.
- فرمان‌های فارسی و انگلیسی برای Start، Menu، VIP، قیمت بازار، ماشین‌حساب، رفرال، حساب، مرکز معاملات، سیگنال، پشتیبانی، Mini App، زبان، شناسه و لغو عملیات ثبت می‌شوند.

## معماری داده

- **سیگنال:** ربات/Mini App → صف مشترک → انتشار کانال → Feed مشترک.
- **VIP و Billing:** سفارش و رسید → تأیید ادمین → Entitlement مشترک.
- **ژورنال:** معامله دستی یا سیگنال گرفته‌شده → Repository مشترک → آمار و PDF.
- **پشتیبانی:** ربات/Mini App → تیکت مشترک → Outbox اعلان تلگرام.
- **کمپین و دوره:** دوره‌های نام‌دار، آرشیو، گزارش PDF و تحلیل کمپین در هر دو رابط.

## بررسی آفلاین

```bash
PYTHONPATH=. python -m pytest -q
python scripts/build_webapp_assets.py
python scripts/staging_smoke.py --offline
python scripts/server_preflight.py
python scripts/security_scan.py
```

در محیطی که `python-telegram-bot` نصب نیست، تست‌ها از Shim محدود استفاده می‌کنند. این Shim وارد Runtime یا Docker Image نمی‌شود.

## تأیید زنده Staging

```bash
export TEST_DATABASE_URL='postgresql://...'
export TEST_REDIS_URL='redis://...'
export TEST_BOT_TOKEN='...'
export TEST_PUBLIC_CHANNEL_ID='-100...'
export TEST_PRIVATE_CHANNEL_ID='-100...'
python scripts/live_staging_attestation.py
```

نبود این متغیرها با وضعیت `NOT_ATTESTED` ثبت می‌شود و به‌معنای تست زنده نیست.

## Docker و Railway

```bash
docker build --no-cache -t sentinel:8.25.0 .
docker build --no-cache -f Dockerfile.quality -t sentinel-quality:8.25.0 .
```

- Start Command دستی تنظیم نکنید؛ Dockerfile و `railway.toml` مسیر اجرا را تعیین می‌کنند.
- در Polling فقط یک Replica اجرا شود؛ برای چند Replica از Webhook استفاده شود.
- Liveness: `/healthz`
- Readiness: `/readyz`
- داده‌ها و رسیدها باید روی PostgreSQL/Volume پایدار یا فضای خصوصی سازگار نگهداری شوند.

## فایل‌های نسخه

- `RELEASE_NOTES_V8.25.0_FA.md`
- `IMPLEMENTATION_REPORT_V8.25.0_FA.md`
- `FINAL_AUDIT_V8.25.0_FA.md`
- `QUALITY_PROOF.json`
- `RELEASE_MANIFEST.json`
- `SHA256SUMS.txt`

## Gemini AI Command Center — R29 Safety Model

Gemini uses the shared Action Registry for management, CRM, channel content, tickets, signals, risk, system monitoring, education and commerce. Read-only analysis and low-risk operations can run through the normal permission path. Payments, public publication, deletion, permission changes, VIP changes and other sensitive operations are always routed to human confirmation in the backend—even for the primary administrator.

Every action passes authenticated administrator identity, a closed payload schema, permission validation, risk classification, idempotency and security audit. Delegated administrators remain permission-bound. Human-attestation and approval endpoints are not recursively exposed as Gemini tools.

Raw shell execution, arbitrary SQL, secret extraction, unrestricted file-system access, direct deployment and direct MT5 order execution are not model tools.

Configure Gemini only through Railway server variables. Never place the API key in Mini App JavaScript or a downloadable package. See `GEMINI_RAILWAY_VARIABLES_TEMPLATE.txt`.

End users remain isolated from administrator tools and other users' data. Their AI access can be set to `VIP only` or `all users` from the bot or Mini App.
