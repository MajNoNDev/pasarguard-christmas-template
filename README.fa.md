# MajNonDev — تمپلیت صفحه اشتراک پاسارگارد

[English](README.md) | [فارسی](README.fa.md)

تمپلیت صفحه اشتراک با تم کریسمسی برای [پاسارگارد](https://github.com/PasarGuard/panel)، با حالت دارک و لایت و پشتیبانی از زبان فارسی و انگلیسی.

[![پیش‌نمایش](https://img.shields.io/badge/Preview-View_Screenshot-e63950?style=for-the-badge)](preview.png)

## پیش‌نمایش

[![پیش‌نمایش](preview.png)](preview.png)

<p align="center">
  <img src="preview-mobile.png" alt="پیش‌نمایش موبایل" width="300">
</p>

اسکریپت نصب یک فایل تکی و کامل است؛ کل تمپلیت داخل خود `install.sh` قرار دارد و موقع نصب نیازی به دانلود اضافه نیست.

## نصب با یک دستور

این دستور را روی سرور پنل پاسارگارد با دسترسی root اجرا کنید:

```bash
bash <(curl -Ls https://raw.githubusercontent.com/MajNoNDev/pasarguard-christmas-template/main/install.sh)
```

یا دستی دانلود و اجرا کنید:

```bash
curl -LO https://raw.githubusercontent.com/MajNoNDev/pasarguard-christmas-template/main/install.sh
sudo bash install.sh
```

## منوی نصب

```text
1 - Temporary Install
2 - Uninstall & Restore Previous
3 - Set Profile Page Link or Path
4 - Set Logo Image (Link or File Path)
0 - Exit
-------------MajNoNDev-------------
```

### گزینه ۱ — نصب موقت

از تمپلیت فعلی صفحه اشتراک و مقدار فعلی `SUBSCRIPTION_PAGE_TEMPLATE` در فایل `.env` بکاپ می‌گیرد (فقط بار اول، تا نصب دوباره بکاپ اصلی را خراب نکند)، تمپلیت MajNonDev را نصب می‌کند، `SUBSCRIPTION_PAGE_TEMPLATE` را روی آن تنظیم می‌کند و پاسارگارد را ری‌استارت می‌کند. لینک پروفایل ذخیره‌شده (گزینه ۳) و عکس لوگو (گزینه ۴) در هر نصب به‌صورت خودکار دوباره اعمال می‌شوند.

### گزینه ۲ — حذف و برگرداندن قبلی

تمپلیت و مقدار `.env` را دقیقاً به حالت قبل از اولین نصب برمی‌گرداند. اگر قبلاً تمپلیتی نبوده باشد، تمپلیت MajNonDev حذف می‌شود و صفحه پیش‌فرض پنل برمی‌گردد. در پایان پاسارگارد ری‌استارت می‌شود.

### گزینه ۳ — تنظیم لینک یا مسیر صفحه پروفایل

- یک لینک صفحه پروفایل مثل `https://sub.example.com` وارد کنید تا لینک‌های اشتراک با همان دامنه نمایش داده شوند.
- یا یک مسیر تمپلیت مثل `subscription/index.html` وارد کنید تا `SUBSCRIPTION_PAGE_TEMPLATE` در `.env` روی همان مسیر تنظیم شود.

### گزینه ۴ — تنظیم عکس لوگو (لینک یا مسیر فایل)

لوگوی سپر کنار اسم برند بالای صفحه را عوض می‌کند. یکی از این‌ها را وارد کنید:

- **لینک مستقیم عکس** که همان‌طور استفاده می‌شود:

  ```text
  https://example.com/logo.png
  ```

- یا **مسیر فایل عکس روی سرور** (PNG، JPG، JPEG، WebP، GIF، SVG یا ICO، حداکثر ۵ مگابایت). فایل داخل خود تمپلیت جاسازی می‌شود و حتی اگر فایل اصلی پاک شود، لوگو سر جایش می‌ماند:

  ```text
  /root/logo.png
  ```

- یا بنویسید `default` تا لوگوی سپر پیش‌فرض برگردد.

لوگوی انتخاب‌شده ذخیره می‌شود و هر بار که با گزینه ۱ تمپلیت را نصب یا آپدیت کنید، به‌صورت خودکار دوباره اعمال می‌شود.

### گزینه ۰ — خروج

بدون هیچ تغییری از اسکریپت نصب خارج می‌شود.

## استفاده از خط فرمان

```bash
sudo bash install.sh              # منوی تعاملی
sudo bash install.sh install      # نصب موقت
sudo bash install.sh restore      # حذف و برگرداندن قبلی
sudo bash install.sh profile      # تنظیم لینک یا مسیر صفحه پروفایل
sudo bash install.sh logo         # تنظیم عکس لوگو (لینک یا مسیر فایل)
sudo bash install.sh logo https://example.com/logo.png   # تنظیم لوگو با لینک مستقیم
sudo bash install.sh logo /root/logo.png                 # تنظیم لوگو با فایل روی سرور
sudo bash install.sh logo default                        # برگرداندن لوگوی سپر پیش‌فرض
bash install.sh --dry-run         # فقط پیش‌نمایش، بدون تغییر
bash install.sh --help            # راهنما
```

## متغیرهای محیطی اختیاری

| متغیر | پیش‌فرض |
| --- | --- |
| `PASARGUARD_DIR` | `/opt/pasarguard` |
| `TEMPLATE_DIR` | `/var/lib/pasarguard/templates/subscription` |
| `ENV_FILE` | `$PASARGUARD_DIR/.env` |
| `BACKUP_DIR` | `/var/lib/pasarguard/.majnondev-backup` |
| `MAJNONDEV_DRY_RUN=1` | مثل `--dry-run` |
| `MAJNONDEV_NO_RESTART=1` | رد کردن ری‌استارت خودکار پنل |
| `NO_COLOR=1` | غیرفعال کردن خروجی رنگی |

مثال با مسیر سفارشی پنل:

```bash
PASARGUARD_DIR=/path/to/pasarguard sudo -E bash install.sh
```

## قابلیت‌ها

- حالت دارک و لایت با دکمه تغییر تم (تزئین‌های کریسمسی در هر دو حالت)
- تغییر زبان فارسی (فونت وزیرمتن) و انگلیسی (فونت Outfit)
- لوگوی سفارشی برند با لینک مستقیم عکس یا فایل عکس روی سرور (گزینه ۴ منو)
- تزئین‌های کریسمسی با تصویرهای بدون پس‌زمینه و بارش برف
- وضعیت کاربر، مصرف حجم، حجم باقی‌مانده و شمارش معکوس انقضا
- لینک اشتراک با دکمه کپی و کد QR
- لیست کانفیگ‌ها با پرچم کشور، کپی و QR برای هر کانفیگ و کپی همه
- لینک دانلود برنامه‌ها برای هر سیستم‌عامل (اندروید، آیفون، ویندوز، مک، لینوکس، Apple TV و Android TV) با دکمه افزودن اشتراک
- پاپ‌آپ اعلان و لینک پشتیبانی از تنظیمات پنل
- اطلاعات حساب: آخرین اتصال، تاریخ ساخت حساب، نام ادمین و نوع ریست حجم

## پیش‌نیازها

- پنل پاسارگارد نصب‌شده
- دسترسی root روی سرور (`sudo`)
- `bash` و `base64` (روی بیشتر توزیع‌های لینوکس از قبل نصب‌اند)
- `python3` یا `perl` (فقط برای اعمال لینک پروفایل یا عکس لوگوی سفارشی)

---

-------------MajNoNDev-------------
