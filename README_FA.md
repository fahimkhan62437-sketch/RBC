# اپلیکیشن مدیریت فروش و حسابداری RBC Company

نسخه امن‌شده و بهبودیافته (HTML + Capacitor)

## تغییرات امنیتی و معماری این نسخه

### ۱. XSS
- تابع `table()` حالا داده‌های متنی را با `esc()` امن می‌کند.
- سلول‌های حاوی HTML معتبر (دکمه‌ها و چک‌باکس) دست‌نخورده می‌مانند.

### ۲. اعتبارسنجی بکاپ
- ساختار فایل و فیلدهای ضروری قبل از بازیابی بررسی می‌شوند.
- نقش نامعتبر از فایل پشتیبان پذیرفته نمی‌شود.

### ۳. منطق Sync + Tombstone
- حذف‌ها به صورت soft-delete (`deleted: true` + `deletedAt`) انجام می‌شوند.
- تابع `mergeArraysById` tombstone را بین دستگاه‌ها منتقل می‌کند.
- نمایش و محاسبات فقط رکوردهای فعال (`activeOnly`) را در نظر می‌گیرند.

### ۴. نقش‌ها
- کنترل نقش همچنان سمت کلاینت است (برای سازگاری با نسخه فعلی).
- برای امنیت واقعی باید از **Firebase Auth + Custom Claims** استفاده شود.
- قوانین نمونه در `firestore.rules` و `database.rules.json` آماده شده‌اند.

### ۵. پوشه Dart
- پوشه ناقص `liib` حذف شد (اپ واقعی HTML است).

### ۶. ورک‌فلو APK
- `|| true` حذف شد.
- `package-lock.json` اضافه شد.
- ساختار آماده‌سازی برای امضای Release توضیح داده شده.

### ۷. ذخیره‌سازی تصاویر
- تصاویر فاکتور/رسید به‌صورت لحظه‌ای ساخته می‌شوند و در localStorage ذخیره نمی‌شوند (وضعیت مناسب).

## هشدار امنیتی مهم درباره همگام‌سازی

حالت فعلی (آدرس باز Firebase Realtime Database + کد تیم) **امن نیست**.
هر کسی که آدرس و کد تیم را داشته باشد می‌تواند داده‌ها را بخواند و تغییر دهد.

### مسیر پیشنهادی برای امنیت واقعی:
1. فعال‌سازی Firebase Authentication (ایمیل/رمز یا Google).
2. استفاده از Custom Claims برای نقش `admin` / `staff`.
3. تغییر قوانین `database.rules.json` به نسخه مبتنی بر `auth.uid` و عضویت در تیم.
4. ارسال توکن Auth در درخواست‌های sync.

قوانین نمونه در فایل‌های `database.rules.json` و `firestore.rules` موجود است.

## ساخت APK

```bash
npm install
npx cap add android   # فقط بار اول
npx cap sync android
cd android && ./gradlew assembleDebug
```

یا از GitHub Actions روی push به main استفاده کنید.

## ساختار پروژه

- `www/index.html` — اپ اصلی
- `capacitor.config.json`
- `package.json` + `package-lock.json`
- `.github/workflows/build-apk.yml`
- `database.rules.json` — قوانین Realtime Database
- `firestore.rules` — قوانین Firestore (در صورت مهاجرت آینده)
- `assets/icon.png`

