<div dir="rtl">

# صفحهٔ کیلومتر و نمایشگر روی شیشه (HUD)

[بازگشت به راهنمای اصلی](../README.md) · [همهٔ راهنماها](../README.md#documentation)

- **راهنمای مسیر** — فلش پیچ، فاصله، نام خیابان و خطوط مسیر روی [صفحه‌های سازگار](#clusters) و در بسیاری از خودروهای 6WA و مدل‌های 6WB مجهز به نمایشگر روی شیشه (HUD) دیده می‌شوند. [جزئیات هر مدل](CLUSTER-GUIDANCE.md)
- **مسیریاب‌های دارای فلش راهنما** — در CarPlay از Apple Maps، Google Maps، Waze و Yandex و در Android Auto از Google Maps و Waze پشتیبانی می‌شود.

| پیچ، فاصله و خطوط مسیر روی صفحهٔ کیلومتر | خروجی میدان و فاصله روی شیشه |
| --- | --- |
| ![صفحهٔ کیلومتر در شب](images/cluster-night.jpg) | ![نمایشگر روی شیشه در شب](images/hud-night.jpg) |

<a name="clusters"></a>

## کدام صفحهٔ کیلومتر را دارم؟

یک مدل خودرو ممکن است چند نوع صفحهٔ کیلومتر داشته باشد. عکس‌ها را ملاک قرار دهید. 6WA و 6WB کد آپشن‌های BMW هستند و داشتن HUD نام مدل را عوض نمی‌کند.

| مدل و نشانه | تصویر |
| --- | --- |
| **ساده** — نمایشگر کوچکی پایین و بین دو عقربه است. در [MINI داخل سرعت‌سنج](images/cluster-type-basic-mini.jpg) قرار دارد. هنوز فلش مسیر گوشی را نشان نمی‌دهد. | ![ساده](images/cluster-type-basic.jpg) |
| **6WA-extended** — نمایشگر در نیمهٔ راست و زیر دور موتور قرار دارد. در F30، F31، F32، F33، F34، F36 و F82 دیده شده است. | ![نمایشگر سمت راست](images/cluster-type-6wa-extended.jpg) |
| **6WA-full** — نمایشگر زیر هر دو عقربه امتداد دارد. نمونه‌ها شامل F10، F11، F15 و F25 هستند. | ![نمایشگر سرتاسری](images/cluster-type-6wa-full.jpg) |
| **6WB** — کل صفحه، از جمله عقربه‌ها، دیجیتال است. در F02، F07، F10 و F11 دیده شده است. | ![صفحهٔ دیجیتال](images/cluster-type-6wb.jpg) |

[تشخیص مدل از گزارش دستگاه](CLUSTER-GUIDANCE.md#what-it-finds-out-by-itself)

عکس‌ها از [stanislavnastasiu-dev](https://github.com/stanislavnastasiu-dev) برای مدل ساده، [kaiserdj](https://github.com/kaiserdj) برای MINI، [logisk](https://github.com/logisk) برای 6WA-extended، [tofandao-stack](https://github.com/tofandao-stack) برای 6WA-full و [BH5HDJ](https://github.com/BH5HDJ) برای 6WB هستند.

## فعال کردن راهنمای مسیر

در صفحهٔ افزونه **OPTION** را بزنید و به **Settings → Navigation** بروید. گزینهٔ **Show directions in cluster / HUD** را فعال و یک مسیر را شروع کنید.

| نشانه | اولین بررسی |
| --- | --- |
| فلش مسیر روی کیلومتر یا HUD نمی‌آید | **Show directions in cluster / HUD** را فعال و یک مسیر را شروع کنید. [بعضی مدل‌های 6WA به فایل دیگری نیاز دارند.](CLUSTER-GUIDANCE.md#options) |
| روی 6WB که بعداً نصب شده فلش نمی‌بینم | پیش از گزارش مشکل، [دو مقدار کدگذاری](TROUBLESHOOTING.md#retrofitted-6wb-no-arrows) را یکی در دستگاه و دیگری در صفحهٔ کیلومتر بررسی کنید. بدون آن‌ها فلش‌های بزرگ نمایش داده نمی‌شوند. |

</div>
