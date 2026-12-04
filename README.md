# منشأیاب هوشمند: مینی‌اپ تلگرام + ربات Serverless

## محتویات
- `index.html`: سایت و مینی‌اپ (حالت نمایشی). با تلگرام تمام‌صفحه می‌شود، لرزش (Haptic) دارد و نام کاربر را نشان می‌دهد.
- `privacy.html`: صفحه حریم خصوصی برای BotFather
- `worker/`: ربات و API روی Cloudflare Workers
  - `worker-single-file.js`: کل کد در یک فایل (برای چسباندن در داشبورد)
  - `src/`: همان کد به‌صورت ماژولی (handlers, services, utils)
  - `wrangler.toml`, `package.json`, `.dev.vars.example`: برای استقرار با CLI (اختیاری)

## مرحله ۱: توکن ربات
در تلگرام: `@BotFather` > `/mybots` > ربات > API Token. اگر ربات نداری: `/newbot`.
توکن مثل رمز است. در گیت‌هاب و فایل HTML ننویسش.

## مرحله ۲: سایت روی GitHub Pages
1. یک repository عمومی بساز (مثلاً `manshayab`).
2. همه فایل‌های این زیپ را آپلود کن (`index.html`، `privacy.html`، `.nojekyll`، پوشه `worker` و `README.md`).
3. Settings > Pages > Deploy from a branch > `main` و `/ (root)` > Save.
4. بعد از ۲ دقیقه: `https://USERNAME.github.io/manshayab/`. اول در مرورگر باز کن.

## مرحله ۳: ربات روی Cloudflare Workers (رایگان)
1. dash.cloudflare.com > Workers & Pages > Create > Create Worker > Deploy.
2. Edit code: همه کد را پاک کن و محتوای `worker/worker-single-file.js` را بچسبان > Deploy.
3. Settings > Variables and Secrets، این‌ها را اضافه کن:
   - `BOT_TOKEN` (Secret): توکن BotFather
   - `WEBHOOK_SECRET` (Secret): رمز دلخواه، فقط حروف انگلیسی، عدد، `_` و `-` (مثلاً `Mn7x_Kp29_Qz41`)
   - `WEBAPP_URL` (Text): آدرس GitHub Pages
   - `ALLOWED_ORIGIN` (Text): فقط دامنه، مثل `https://USERNAME.github.io`
   - `REQUIRE_TELEGRAM` (Text): `false` (بعد از تست `true`)
4. در مرورگر یک‌بار باز کن: `https://آدرس-ورکر.workers.dev/setup?key=رمز-WEBHOOK_SECRET`
   اگر `"ok":true` دیدی، وب‌هوک، دستورها (`/start` و `/help`) و دکمه منوی ربات تنظیم شد. نیازی به Menu Button در BotFather نیست.

## مرحله ۴: BotFather (اختیاری)
- Edit Bot > Edit About و Edit Description
- Privacy Policy: `https://USERNAME.github.io/manshayab/privacy.html`
- لینک مستقیم مینی‌اپ: `/newapp`

## تست
به ربات `/start` بفرست. باید پیام خوش‌آمد و دکمه «باز کردن منشأیاب» بیاید.

## وصل کردن سایت به API ورکر (اختیاری)
در `index.html` بخش `CONFIG`، مقدار `API_URL` را بنویس: `https://آدرس-ورکر.workers.dev` و دوباره آپلود کن.
سایت فایل را به `/api/analyze` می‌فرستد و `initData` تلگرام را برای اعتبارسنجی همراهش می‌فرستد.
فعلاً تحلیل سرور هم نمایشی است (حداکثر ۵ مگابایت). برای تحلیل واقعی `worker/src/services/demoAnalyzer.js` را عوض کن و کلید سرویس‌ها را فقط به‌صورت Secret در Cloudflare بگذار.

## امنیت
- توکن لو رفت؟ BotFather > API Token > Revoke.
- قبل از انتشار عمومی، `REQUIRE_TELEGRAM` را `true` کن تا API فقط از داخل ربات کار کند.

## فایل wrangler.toml و آیدی Cloudflare
فایل `wrangler.toml` در ریشه‌ی پروژه است (یک نسخه‌ی مشابه هم در `worker/`).
اگر Cloudflare را به گیت‌هاب وصل می‌کنی یا با CLI دیپلوی می‌کنی، `account_id` را در آن بنویس.
آیدی را از dash.cloudflare.com > Workers & Pages > Overview (سمت راست، Account ID) کپی کن.
مقدارهای `WEBAPP_URL` و `ALLOWED_ORIGIN` هم همان‌جا اصلاح شوند. توکن و رمز فقط در Secrets.
