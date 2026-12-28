<div dir="rtl">

# نصب CarPlay و Android Auto روی BMW NBT

با این افزونه می‌توانید نقشه، موسیقی و برنامه‌های سازگار گوشی را روی نمایشگر اصلی خودرو ببینید و با کنترلر iDrive کار کنید. با نگه داشتن دکمهٔ **BACK** بین گوشی و محیط اصلی خودرو جابه‌جا می‌شوید.

[بررسی سازگاری](#compatibility) · [نصب با فلش](#install) · [اتصال گوشی](#after-installing) · [دانگل‌های سازگار](#wi-fi-adapters) · [رفع مشکل](#troubleshooting) · [حذف](docs/TROUBLESHOOTING.fa.md#remove) · [امکانات](#features) · [گزارش مشکل](#reporting-problems) · [مستندات](#documentation) · [مشارکت‌کنندگان](#wall-of-fame) · [English](README.en.md)

[![نسخهٔ پروژهٔ اصلی](https://img.shields.io/github/v/release/valinet/nbt-aacp?label=release&color=0a84ff)](https://github.com/valinet/nbt-aacp/releases/latest)
[![تعداد دانلودها](https://img.shields.io/github/downloads/valinet/nbt-aacp/total?label=downloads&color=2ea44f)](https://github.com/valinet/nbt-aacp/releases)
[![مدل دستگاه](https://img.shields.io/badge/NBT-iDrive%204-8e5cf7)](#compatibility)
[![مجوز](https://img.shields.io/badge/PolyForm%20NC-GPL--3.0-5b7083)](#credits-and-license)

این افزونه رایگان و کد آن در همین مخزن در دسترس است. برای استفاده با کابل به جعبه یا نمایشگر اضافه روی داشبورد نیاز ندارید.

![نمای کارپلی روی نمایشگر اصلی خودرو](docs/images/carplay-on-nbt.jpg)

**قبل از شروع بخوانید.** این پروژه آزمایشی و غیررسمی است. نصب ممکن است دستگاه چندرسانه‌ای خودرو را از کار بیندازد یا در دوربین عقب، حسگرهای پارک و هشدارها اختلال ایجاد کند. فقط در حالت پارک و با باتری کافی نصب و آزمایش کنید. اگر در عملکرد ایمن خودرو اختلالی دیدید، پیش از رانندگی آن را برطرف کنید. [هشدارها و مسئولیت استفاده](#disclaimer-and-limitation-of-liability)

<a name="features"></a>

<details>
<summary><b>چه امکاناتی اضافه می‌شود؟ تصاویر نمایشگر، صفحهٔ کیلومتر و HUD</b></summary>

![کارپلی و اندروید اتو روی NBT، صفحهٔ کیلومتر و نمایشگر روی شیشه](docs/images/hero.jpg)

- **تصویر** — تمام‌صفحه، تقسیم صفحه یا متناسب با صفحهٔ گرد MINI، تا ۶۰ فریم در ثانیه. با روشن شدن چراغ‌های جلو نقشه به حالت شب می‌رود.
- **کنترل و صدا** — با کنترلر iDrive و در مدل Touch با کشیدن انگشت روی پد کار کنید. دکمهٔ صوتی را برای Siri یا دستیار گوگل نگه دارید. موسیقی، مسیریابی و تماس‌های CarPlay از بلندگوها، میکروفون و دکمه‌های فرمان خودرو استفاده می‌کنند.
- **راهنمای مسیر** — فلش پیچ، فاصله، نام خیابان و خطوط مسیر روی [صفحه‌های سازگار](#clusters) و در بسیاری از خودروهای 6WA و مدل‌های 6WB مجهز به نمایشگر روی شیشه (HUD) دیده می‌شوند. [جزئیات هر مدل](docs/CLUSTER-GUIDANCE.md)
- **مسیریاب‌های دارای فلش راهنما** — در CarPlay از Apple Maps، Google Maps، Waze و Yandex و در Android Auto از Google Maps و Waze پشتیبانی می‌شود.
- **پارک** — هنگام دنده‌عقب، تصویر گوشی جای خود را به دوربین و نمای پارک می‌دهد و پس از آن برمی‌گردد.
- **بازگشت خودکار** — نسخهٔ جدید کنار نسخهٔ قبلی نصب می‌شود. اگر اولین اجرا ناموفق باشد، دستگاه در صورت وجود نسخهٔ سالم قبلی به آن برمی‌گردد.

| پیچ، فاصله و خطوط مسیر روی صفحهٔ کیلومتر | خروجی میدان و فاصله روی شیشه |
| --- | --- |
| ![صفحهٔ کیلومتر در شب](docs/images/cluster-night.jpg) | ![نمایشگر روی شیشه در شب](docs/images/hud-night.jpg) |

</details>

<a name="compatibility"></a>

## <img src="docs/images/icons/check.svg" width="26" alt=""> ۱. از کجا بفهمم به ماشین من می‌خورد؟

۱. در iDrive دکمهٔ **MENU** را بزنید و وارد **Navigation** شوید.

۲. دکمهٔ **OPTION** را بزنید، پایین بروید و **Navigation system version** را باز کنید.

۳. دنبال کلمهٔ **NEXT** در نام نقشه و پیشوند `NBT_` در ابتدای خط آخر بگردید. اگر هر دو را می‌بینید، دستگاه شما از نوع موردنظر است. اگر مطمئن نیستید، فعلاً نصب نکنید و [گزارش خودروها و نسخه‌ها](docs/COMPATIBILITY.md) را ببینید.

<img src="docs/images/nbt-version.jpg" width="560" alt="نمونهٔ نسخهٔ سازگار با نقشهٔ Next و کد NBT_O16255A">

در این عکس عدد `16` بعد از حرف `O` یعنی نرم‌افزار دستگاه مربوط به سال ۲۰۱۶ است. سال نقشه و سال ساخت خودرو ملاک نیستند.

| نوع دستگاه یا سال نرم‌افزار | نتیجهٔ گزارش‌شده |
| --- | --- |
| NBT با iDrive 4، سال‌های ۲۰۱۴ تا ۲۰۱۶ | روی چندین مدل کار کرده است. در یک X5 مدل F15 پخش موسیقی مشکل داشته است. |
| NBT سال ۲۰۱۳ | ممکن است برای موسیقی به تنظیم [Legacy (F6)](docs/TROUBLESHOOTING.fa.md#sound) نیاز داشته باشید. |
| NBT سال ۲۰۱۲ | تصویر، تماس و صدای مسیریاب گزارش شده، اما موسیقی پخش نمی‌شود و کنترلر نیاز به تغییر دستی دارد. |
| Alpine | برای برخی نسخه‌ها از جمله `ALB095` و `ALB1166` گزارش موفق وجود دارد. |
| CIC، EntryNav، NBT Evo و نسل‌های جدیدتر | پشتیبانی نمی‌شوند. ادامه ندهید. |

<details>
<summary><b>کدام نسخه‌ها و مدل‌های خودرو آزمایش شده‌اند؟</b></summary>

در کدهایی که با `NBT_` شروع می‌شوند، بخش بعد از این پیشوند را با جدول مقایسه کنید.

| سال نرم‌افزار | نسخه‌هایی که مالکان گزارش کرده‌اند |
| --- | --- |
| ۲۰۱۶ | M16044A, N16094A, O16255A |
| ۲۰۱۵ | K15072A, L15181A, L15184A, L15325B, M15392A |
| ۲۰۱۴ | G14024I, H14163B, H14174A, H14202A, I14275A, I14375A, I14472A, L14275A, L14472A |
| ۲۰۱۳ | B13185A, B13222A, B13322A |
| ۲۰۱۲ | A12201I, C12341I, D12505I |
| Alpine | ALB095, ALB1166, N135675 |

برای Alpine تا زمان تهیهٔ راهنمای اصلی دو مالک گزارش داده‌اند. در مدل‌های ۲۰۱۲ عملکرد Siri هم گزارش شده است.

**مدل‌های دارای گزارش موفق**

<div dir="ltr">

F01, F02, F06, F07, F10, F11, F13, F15, F16, F18, F20, F22, F25, F26, F30, F31, F32, F33, F34, F35, F36, F45, F80, F82, F85, i3 (I01), MINI F56

</div>

اگر مدل شما در فهرست نیست، نوع دستگاه را ملاک قرار دهید. CIC مربوط به iDrive 3 و NBT Evo مربوط به iDrive 5 و 6 است. در خودروهای بازار استرالیا و هنگ‌کنگ، بیرون از حالت پارک تصویر برخی برنامه‌ها سیاه می‌شود. طبق [گفت‌وگوی ۳۲۰](https://github.com/valinet/nbt-aacp/discussions/320) این افزونه استثناست و تنظیم جداگانه نمی‌خواهد.

[۱۳۳ گزارش سازگاری در نسخهٔ اصلی](docs/COMPATIBILITY.md) · [ثبت تجربهٔ خودتان](https://github.com/valinet/nbt-aacp/discussions/new?category=compatibility-reports)

</details>

<a name="install"></a>
<a name="requirements-before-you-start"></a>

## <img src="docs/images/icons/install.svg" width="26" alt=""> ۲. وسایل را آماده کنید و فایل درست را بگیرید

**برای شروع ساده، [با فلش نصب کنید](#with-a-usb-stick) و بعد گوشی را با کابل وصل کنید.** فلش فقط برای نصب است. برای استفادهٔ روزمره یک کابل کوتاه USB با قابلیت انتقال داده کافی است. اگر از قبل دسترسی SSH و کابل ENET دارید، [روش نصب با لپ‌تاپ](#over-the-network-cable-ssh) سابقهٔ آزمایش بیشتری دارد.

- یک فلش FAT32 آماده کنید و از فایل‌هایش کپی بگیرید. برای نصب با فلش به SSH یا لپ‌تاپ داخل ماشین نیازی ندارید.
- در [صفحهٔ دانلود پروژهٔ اصلی](https://github.com/valinet/nbt-aacp/releases) بخش **Assets** نسخهٔ دلخواه را باز کنید. نسخه‌های **Pre-release** اصلاحات تازه‌تری دارند و روی خودروهای کمتری آزمایش شده‌اند. نصب با فلش از نسخهٔ `2026.12.24` اضافه شده است.
- در ویندوز فایل `NBT-AndroidAuto-Installer-…exe` را بگیرید و اجرا کنید. همین برنامه برای آیفون هم هست. در مک و لینوکس فایل با پسوند `-python.zip` را بگیرید و [این سه دستور](docs/INSTALL.fa.md#python) را اجرا کنید. فایل‌های **Source code** بستهٔ نصب آماده نیستند.

**گزینهٔ Install with SRM را بزنم؟** اگر هر دو گزینهٔ `REMOTE_HMI` و `TERMINAL_UI` در تنظیمات کدگذاری خودرو با E-Sys یا ابزار مشابه (`HU_NBT`) فعال‌اند، تیک را خالی بگذارید. اگر فعال نیستند، روش آزمایشی **Install with SRM (without REMOTE_HMI coding)** در هر دو روش نصب قابل استفاده است.

**احتیاط** — روش SRM فایل قبلی `/var/opt/sys/srm.cfg` را جایگزین می‌کند و ممکن است دسترسی SSH روی پورت ۳۱ را از بین ببرد. اگر از HU Tool استفاده کرده‌اید یا وضعیت دستگاه را نمی‌دانید، [پیش از انتخاب SRM این بخش را بخوانید](docs/INSTALL.fa.md#srm).

<a name="over-the-network-cable-ssh"></a>

<details>
<summary><b>مقایسهٔ دو روش و مراحل نصب با کابل شبکه (SSH)</b></summary>

| نیازمندی | فلش USB | کابل ENET |
| --- | --- | --- |
| لپ‌تاپ داخل خودرو | خیر | بله |
| دسترسی مدیریتی SSH از قبل | خیر | بله |
| نمایش خطاهای نصب روی دستگاه | خیر | بله |
| سابقهٔ آزمایش | از دسامبر ۲۰۲۶، روی خودروهای کمتر | از اولین انتشار |

برای روش شبکه به دسترسی مجاز `root` نیاز دارید. در راهنمای اصلی به FeatureInstaller با کد فعال‌سازی، فایل USB ساخته‌شده با HU Tool و [درگاه سریال](docs/SSH-ACCESS-SERIAL.md) اشاره شده است. اگر دسترسی ندارید، بخش نصب با فلش را دنبال کنید.

۱. [نصاب را بگیرید](https://github.com/valinet/nbt-aacp/releases/latest)، لپ‌تاپ را با کابل ENET به درگاه OBD وصل کنید و سوئیچ را باز کنید. اگر شارژ باتری کم است، شروع نکنید.

۲. در نصاب، **Method** را روی **SSH (head unit)** بگذارید و وضعیت SRM را مطابق توضیح بالا بررسی کنید.

| فیلد | مقدار |
| --- | --- |
| NBT IP address | معمولاً `169.254.199.99`؛ پس از راه‌اندازی ممکن است آدرس دیگری در محدودهٔ `169.254.x.x` بگیرد. |
| Port | معمولاً `22`، برای دستگاه‌هایی که با HU Tool تنظیم شده‌اند معمولاً `31` |
| User و Password | `root` و رمز دستگاه خودتان |
| Slot | `the one not running (default)` |

۳. **Install / Update** را بزنید. چند دقیقه تا پیام `Done. Now restart iDrive` صبر کنید. اگر متوقف شد، [نوع خطا](docs/TROUBLESHOOTING.fa.md#errors) را بررسی کنید. در صورت قطع انتقال، پس از رفع مشکل همین دکمه را بزنید تا از محل توقف ادامه دهد.

۴. روی **Reboot head unit** بزنید و به [مرحلهٔ ۴، بررسی نصب و اتصال گوشی](#after-installing) بروید.

[راهنمای تکمیلی نصب در ویندوز، مک و لینوکس](docs/INSTALL.fa.md) · [اجرای دستی با پایتون](installer/README.md#without-the-app-windows-macos-linux)

</details>

<a name="with-a-usb-stick"></a>

## ۳. فلش را بسازید و در خودرو نصب کنید

۱. در برنامهٔ نصب، **Method** را روی **USB stick** بگذارید. نام و ظرفیت درایو را بررسی و فلش خودتان را انتخاب کنید. **Slot** را روی **the one not running (default)** بگذارید تا نسخهٔ در حال اجرا حفظ شود.

۲. وضعیت **Install with SRM** را طبق مرحلهٔ قبل مشخص کنید. اگر فلش از قبل FAT32 است، تیک **Format the drive as FAT32 first** را نزنید. **فرمت کردن همهٔ اطلاعات درایو انتخاب‌شده را پاک می‌کند.**

۳. روی **Write USB update** بزنید. پس از پایان کار، در صفحهٔ اول فلش باید فایل `UPD12345.BIN` را ببینید. فلش را به‌صورت ایمن جدا کنید.

۴. فلش را به درگاه USB خودرو وصل کنید. در iDrive از **MENU** به **Settings** بروید و **Software update** را اجرا کنید. صبر کنید تا عملیات تمام شود.

۵. در پایان ممکن است پیام `Operation currently not available` ببینید. این پیام در این روش انتظار می‌رود چون بسته امضای BMW را ندارد. موفقیت نصب را بعد از راه‌اندازی مجدد بررسی کنید. اگر فلش اصلاً شناسایی نشد، [عیب‌یابی](docs/TROUBLESHOOTING.fa.md#usb) را ببینید.

۶. فلش را بیرون بیاورید. خودرو را قفل کنید، سوئیچ را دور نگه دارید و ۱۰ تا ۳۰ دقیقه صبر کنید تا چراغ دکمهٔ Start/Stop و کلید چراغ‌ها خاموش شوند. سپس سوئیچ را باز کنید. خاموش و روشن کردن سریع سوئیچ کافی نیست.

اگر کابل ENET دارید، برای راه‌اندازی مجدد سریع‌تر از دکمهٔ **Reboot head unit** نصاب استفاده کنید. برای همین کار به SSH نیاز ندارید. [روش‌های دیگر راه‌اندازی مجدد](docs/TROUBLESHOOTING.md#restarting-the-head-unit)

<a name="after-installing"></a>

## ۴. نصب را بررسی و گوشی را وصل کنید

۱. **دو دقیقهٔ اول سوئیچ را باز نگه دارید.** صبر کنید شمارش معکوس پایین صفحه تمام و کادر سبز شود. اگر دستگاه در این فاصله خاموش شود، ممکن است به نسخهٔ قبلی برگردد. در این صورت برای امتحان دوباره، نسخهٔ جدید را از **System → About** انتخاب یا دوباره نصب کنید.

۲. گوشی را با کابل داده مستقیم به خودرو وصل کنید. دکمهٔ **BACK** را نگه دارید. باید صفحهٔ **CarPlay / Android Auto** باز شود. راه دیگر، انتخاب همین نام از **Multimedia** در منوی اصلی است.

۳. در صفحهٔ افزونه **OPTION** را بزنید و مسیر زیر را بروید. **کنار نام گوشی‌تان تیک بزنید** تا اجازهٔ اتصال داشته باشد.

<div dir="ltr">

**Settings → Connections → Wired**

</div>

۴. درخواست‌های اتصال را روی گوشی تأیید کنید. در آیفون اگر **Trust** ظاهر شد، آن را بزنید و رمز گوشی را وارد کنید. بار اول تا ۳ دقیقه فرصت بدهید. دفعات بعد معمولاً ۱۰ تا ۳۰ ثانیه طول می‌کشد.

۵. در حالت پارک پخش صدا، کنترلر و بازگشت به iDrive را امتحان کنید. اگر صفحه باز نشد یا صدا نداشتید، از [راهنمای رفع مشکل](docs/TROUBLESHOOTING.fa.md) شروع کنید.

<a name="wi-fi-adapters"></a>

### <img src="docs/images/icons/wifi.svg" width="26" alt=""> برای اتصال بی‌سیم کدام دانگل را بخرم؟

هر شش مدل زیر با **CarPlay و Android Auto** روی باند ۵ گیگاهرتز کار می‌کنند. دانگل را به درگاه USB خودرو وصل کنید و همان‌جا بگذارید. درایور همراه افزونه است.

| مدل دقیق | راهنمای انتخاب | ردهٔ وای‌فای | شناسهٔ USB | تراشه | حداکثر سرعت روی NBT (مگابیت‌برثانیه) | حداقل نسخهٔ افزونه |
| --- | --- | --- | --- | --- | --- | --- |
| TP-Link Archer T3U | سریع | AC1300 | `2357:012d` | `RTL8812BU` | 300 | `2026.12.24.150` |
| TP-Link Archer T3U Nano | سریع و بسیار کوچک | AC1300 | `2357:012e` | `RTL8812BU` | 300 | `2026.12.24.150` |
| Mercusys MA30N | سریع و بسیار کوچک | AC1300 Nano | `2c4e:010a` | `RTL8812BU` | 300 | `2026.12.24.150` |
| TP-Link Archer T2U Nano | کوچک و پرطرفدار؛ کندتر از سه مدل اول ولی برای تصویر و صدا کافی است | AC600 | `2357:011e` | `RTL8821AU` | 72 | `2026.12.24.150` |
| TP-Link Archer T2U v3 | همان تراشهٔ T2U Nano | AC600 | `2357:011f` | `RTL8821AU` | 72 | `2026.12.26.166` |
| TP-Link Archer T2U Plus | همان تراشهٔ T2U Nano با آنتن خارجی | AC600 | `2357:0120` | `RTL8821AU` | 72 | `2026.12.26.166` |

اگر فضای کنار درگاه USB کم است، **T3U Nano** و **MA30N** کوچک‌اند و سرعت بالاتری دارند. **T2U Nano** هم برای پخش تصویر و صدا کافی است. **T2U Plus** آنتن خارجی دارد.

**قبل از خرید، شناسهٔ USB را با جدول تطبیق دهید.** مثلاً مدل **T3U Plus** با **T3U** فرق دارد. برای پیدا کردن شناسه در ویندوز، جفت کردن گوشی و رفع مشکل اتصال، [راهنمای بی‌سیم](docs/WIRELESS.fa.md) را ببینید.

**برای اتصال** دانگل را در USB خودرو بگذارید، وای‌فای و بلوتوث گوشی را روشن و گوشی را با بلوتوث خودرو جفت کنید. در مرحلهٔ ۴ به‌جای Wired، وارد **Wireless** شوید و گوشی را تیک بزنید. بدون دانگل، افزونه از وای‌فای داخلی NBT استفاده می‌کند که کندتر است و به آنتنی نیاز دارد که روی بسیاری از خودروها نصب نشده است.

<details>
<summary><b>کدام مدل‌ها را نخریم؟ چطور شناسه را بررسی کنیم؟</b></summary>

| مدل | علت ناسازگاری در نسخهٔ مستندشده |
| --- | --- |
| Archer T2U معمولی و T3U Plus | شناسهٔ USB متفاوت است و شناسایی نمی‌شوند. |
| TP-Link TX10UB Nano، T600UB Nano، TL-WN823N و TX1U | تراشهٔ متفاوت و نبود درایور. [آزمایش TL-WN823N](https://github.com/valinet/nbt-aacp/pull/237) |
| دانگل‌های ارزان ۲٫۴ گیگاهرتزی b/g/n | درایور سازگار ندارند. |
| باکس‌های Carlinkit، Ottocast، Keetec و نمونه‌های مشابه | تغییر نقش USB موردنیاز CarPlay روی NBT ممکن نیست. [بعضی مدل‌ها با Android Auto کار می‌کنند.](docs/WIRELESS.md#wired-to-wireless-adapters) |

سازنده ممکن است تراشه را بدون تغییر نام مدل عوض کند. دانگل را به رایانهٔ ویندوزی وصل کنید و در **Device Manager** روی آن راست‌کلیک کنید. در **Properties → Details** گزینهٔ **Hardware Ids** را باز کنید. برای نمونه `USB\VID_2357&PID_012D` همان `2357:012d` در ردیف اول است.

[راهنمای کامل بی‌سیم به فارسی](docs/WIRELESS.fa.md) · [مرجع انگلیسی](docs/WIRELESS.md)

</details>

<a name="usage"></a>
<a name="settings"></a>

## <img src="docs/images/icons/controller.svg" width="26" alt=""> ۵. دکمه‌ها و تنظیمات پرکاربرد

| کاری که می‌خواهید انجام دهید | روش |
| --- | --- |
| رفت‌وبرگشت بین گوشی و iDrive | **BACK** را نگه دارید. فشار کوتاه در محیط گوشی یک مرحله به عقب می‌رود. |
| انتخاب برنامه | کنترلر را بچرخانید یا به طرفین حرکت دهید و برای انتخاب فشار دهید. |
| استفاده از دستیار صوتی | دکمهٔ فرمان صوتی را نگه دارید. |
| باز کردن منوی خودرو بدون قطع گوشی | **MENU** را بزنید. |
| تغییر تنظیمات افزونه | در صفحهٔ افزونه **OPTION** و سپس **Settings** را بزنید. |
| فعال کردن صفحهٔ لمسی روی کنترلر | در **Interaction** گزینهٔ **Use controller touchpad in CarPlay / Android Auto** را فعال کنید. |
| نمایش مسیر روی صفحهٔ کیلومتر یا شیشه | در **Navigation** گزینهٔ **Show directions in cluster / HUD** را فعال و یک مسیر را شروع کنید. |
| باز کردن برنامه‌های گوشی با **MEDIA**، **TEL** و **NAV** | در **Interaction** گزینهٔ **Forward controller buttons when a session is running** را فعال کنید. در حالت عادی این دکمه‌ها صفحهٔ متناظر iDrive را باز می‌کنند. |
| انتخاب گوشی‌های مجاز | در **Connections** وارد **Wired** یا **Wireless** شوید و کنار گوشی‌های دلخواه تیک بزنید. |
| جلوگیری از قطع شدن آیفون با کابل | در **Connections → Wired** گزینهٔ **Limit supplied power for connected device** را فعال کنید. |
| رفع مشکل پخش موسیقی | در **Sound → Playback method** گزینهٔ **Legacy (F6)** را امتحان و دستگاه را دوباره راه‌اندازی کنید. برای سیستم سرگرمی عقب، [محدودیت‌ها](#known-limitations) را ببینید. |

در **Multimedia** افزونه جای **Online Entertainment** را می‌گیرد. بعد از هر بار روشن شدن خودرو، اولین اتصال گوشی صفحهٔ افزونه را خودکار باز می‌کند. بدون گوشی، نگه داشتن **BACK** وضعیت اتصال را نشان می‌دهد. روی صفحه‌های خود iDrive دکمه‌ها مثل قبل کار می‌کنند. [توضیح همهٔ تنظیمات](docs/SETTINGS.md)

<a name="clusters"></a>

<details>
<summary><b>کدام صفحهٔ کیلومتر را دارم؟ مقایسهٔ تصویری چهار مدل</b></summary>

یک مدل خودرو ممکن است چند نوع صفحهٔ کیلومتر داشته باشد. عکس‌ها را ملاک قرار دهید. 6WA و 6WB کد آپشن‌های BMW هستند و داشتن HUD نام مدل را عوض نمی‌کند.

| مدل و نشانه | تصویر |
| --- | --- |
| **ساده** — نمایشگر کوچکی پایین و بین دو عقربه است. در [MINI داخل سرعت‌سنج](docs/images/cluster-type-basic-mini.jpg) قرار دارد. هنوز فلش مسیر گوشی را نشان نمی‌دهد. | ![ساده](docs/images/cluster-type-basic.jpg) |
| **6WA-extended** — نمایشگر در نیمهٔ راست و زیر دور موتور قرار دارد. در F30، F31، F32، F33، F34، F36 و F82 دیده شده است. | ![نمایشگر سمت راست](docs/images/cluster-type-6wa-extended.jpg) |
| **6WA-full** — نمایشگر زیر هر دو عقربه امتداد دارد. نمونه‌ها شامل F10، F11، F15 و F25 هستند. | ![نمایشگر سرتاسری](docs/images/cluster-type-6wa-full.jpg) |
| **6WB** — کل صفحه، از جمله عقربه‌ها، دیجیتال است. در F02، F07، F10 و F11 دیده شده است. | ![صفحهٔ دیجیتال](docs/images/cluster-type-6wb.jpg) |

[تشخیص مدل از گزارش دستگاه](docs/CLUSTER-GUIDANCE.md#what-it-finds-out-by-itself)

عکس‌ها از [stanislavnastasiu-dev](https://github.com/stanislavnastasiu-dev) برای مدل ساده، [kaiserdj](https://github.com/kaiserdj) برای MINI، [logisk](https://github.com/logisk) برای 6WA-extended، [tofandao-stack](https://github.com/tofandao-stack) برای 6WA-full و [BH5HDJ](https://github.com/BH5HDJ) برای 6WB هستند.

</details>

## به‌روزرسانی، حذف و بازگشت

- **به‌روزرسانی** — همان مراحل نصب را با بستهٔ جدید انجام دهید. تنظیمات باقی می‌مانند. اگر از `2026.12.14.48` یا قدیمی‌تر ارتقا می‌دهید، گوشی را دوباره تیک بزنید.
- **بازگشت** — از **Settings → System → About** نسخهٔ جایگاه دیگر را بررسی و در صورت سالم بودن با **Reboot and use slot B** یا معادل آن برای A انتخاب کنید.
- **حذف** — از **Settings → System → Uninstall** یا دکمهٔ **Uninstall** نصاب استفاده کنید، سپس دستگاه را از نو راه بیندازید. در روش USB ابتدا باید فایل حذف را با فلش روی خودرو اجرا کنید. [مراحل دقیق حذف](docs/TROUBLESHOOTING.fa.md#remove)
- **اگر iDrive بالا نمی‌آید** — در ریشهٔ یک فلش FAT32 فایل خالی `disable_aacp.txt` بسازید، فلش را وصل و دستگاه را دوباره راه‌اندازی کنید. این روش برای غیرفعال کردن موقت افزونه تا زمان جدا شدن فلش طراحی شده و [طبق راهنمای نصاب](installer/README.md#slots-and-the-usb-stick) هنوز در خودرو تأیید نشده است.

<a name="troubleshooting"></a>

## <img src="docs/images/icons/help.svg" width="26" alt=""> اگر کار نکرد چه کنم؟

| نشانه | اولین بررسی |
| --- | --- |
| گوشی وصل است اما چیزی باز نمی‌شود | در **Connections** تیک گوشی را بررسی کنید. [رفع مشکل بی‌سیم](docs/WIRELESS.md#if-it-doesnt-connect) |
| کارپلی قطع می‌شود یا پیام Trust ناپدید می‌شود | کابل دادهٔ کوتاه و سالم را مستقیم وصل کنید. اگر ادامه داشت، محدودیت برق را در [تنظیمات](#settings) فعال کنید. |
| صدای تماس و مسیریاب هست ولی موسیقی ندارم | روش **Legacy (F6)** را طبق جدول بالا امتحان کنید. [پیگیری مشکل باقی‌مانده](https://github.com/valinet/nbt-aacp/discussions/238) |
| کنترلر در CarPlay روی نسخهٔ ۲۰۱۲ کار نمی‌کند | [تجربهٔ مالکان برای تغییر یک خط در فایل boot.sh](https://github.com/JayJay3071/nbt-android-auto/issues/203) را ببینید. |
| در Multimedia چیزی نیست و BACK واکنش ندارد | [کدگذاری، راه‌اندازی مجدد و نصب دوباره](docs/TROUBLESHOOTING.fa.md#usb) را بررسی کنید. [متن اصلی](docs/TROUBLESHOOTING.md#it-isnt-there-at-all) |
| فلش مسیر روی کیلومتر یا HUD نمی‌آید | **Show directions in cluster / HUD** را فعال و یک مسیر را شروع کنید. [بعضی مدل‌های 6WA به فایل دیگری نیاز دارند.](docs/CLUSTER-GUIDANCE.md#options) |
| روی 6WB که بعداً نصب شده فلش نمی‌بینم | پیش از گزارش مشکل، [دو مقدار کدگذاری](docs/TROUBLESHOOTING.md#retrofitted-6wb-no-arrows) را یکی در دستگاه و دیگری در صفحهٔ کیلومتر بررسی کنید. بدون آن‌ها فلش‌های بزرگ نمایش داده نمی‌شوند. |

<a name="installer-messages"></a>

[پیام‌های نصاب به فارسی](docs/TROUBLESHOOTING.fa.md#errors) · [فهرست کامل پیام‌ها به انگلیسی](docs/TROUBLESHOOTING.md#installer-messages)

<a name="known-limitations"></a>

### محدودیت‌های شناخته‌شده

- در نرم‌افزار ۲۰۱۲ موسیقی گوشی پخش نمی‌شود و کنترلر نیاز به تغییر دستی دارد.
- باکس‌های تبدیل CarPlay کابلی به بی‌سیم به دلیل محدودیت USB روی NBT کار نمی‌کنند.
- اگر سیستم سرگرمی صندلی عقب دارید، روش پخش را روی **Automatic** بگذارید. در حالت Legacy صدای گوشی به عقب نمی‌رسد و در یک F02 صدای موسیقی جلو هم قطع شده است.
- تماس CarPlay از خود CarPlay عبور می‌کند. اگر مشکل دارید، در **Connections → Keep phone connected** گزینهٔ **Always** را انتخاب و دستگاه را دوباره راه‌اندازی کنید.

<a name="reporting-problems"></a>

### <img src="docs/images/icons/report.svg" width="26" alt=""> گزارش مشکل

۱. پیش از خاموش کردن خودرو در نصاب **Save diagnostic logs** را بزنید. اگر دستگاه خودبه‌خود ریست شده، گزارش را زود ذخیره کنید تا اطلاعات باقی‌مانده از ریست هم در ZIP باشد.

۲. فایل ZIP را از نظر اطلاعات شخصی بررسی کنید و پس از حذف موارد حساس، همراه مدل خودرو، نسخهٔ NBT و نوع گوشی به [گزارش خطا در پروژهٔ اصلی](https://github.com/valinet/nbt-aacp/discussions/new?category=bug-reports) پیوست کنید. [راهنمای فارسی گزارش](docs/TROUBLESHOOTING.fa.md#report)

<details>
<summary><b>اگر با فلش نصب کرده‌ام و SSH ندارم چطور گزارش بگیرم؟</b></summary>

در راهنمای اصلی این روش هنوز روی خودرو آزمایش نشده است. در شبکهٔ خصوصی خودتان، از **Settings → System → Developer Options** گزینهٔ **Enable SSH and SFTP on port 8000** را فعال کنید. در نصاب پورت `8000` و نام کاربری `admin` را وارد کنید. رمز اولیه `admin` است. طبق [راهنمای دسترسی از راه دور](docs/REMOTE.md) پیش از استفاده روی وای‌فای رمز پیش‌فرض را تغییر دهید و پس از جمع‌آوری گزارش، دسترسی غیرضروری را خاموش کنید.

</details>

<a name="documentation"></a>

## <img src="docs/images/icons/docs.svg" width="26" alt=""> راهنماهای تکمیلی

**فارسی** · [نصب و تنظیم SRM](docs/INSTALL.fa.md) · [اتصال بی‌سیم](docs/WIRELESS.fa.md) · [عیب‌یابی و حذف](docs/TROUBLESHOOTING.fa.md)

<details>
<summary><b>فهرست راهنماهای استفاده از خودرو و نصاب (منابع انگلیسی)</b></summary>

| راهنما | موضوع |
| --- | --- |
| [سازگاری](docs/COMPATIBILITY.md) | تجربهٔ مالکان به تفکیک خودرو و نسخهٔ NBT |
| [بی‌سیم](docs/WIRELESS.md) | خرید دانگل، راه‌اندازی و رفع مشکل اتصال |
| [تنظیمات](docs/SETTINGS.md) | همهٔ گزینه‌های داخل خودرو |
| [عیب‌یابی](docs/TROUBLESHOOTING.md) | راه‌حل‌ها و پیام‌های نصاب |
| [صفحهٔ کیلومتر و HUD](docs/CLUSTER-GUIDANCE.md) | امکانات و تنظیمات هر مدل |
| [فهرست‌های صفحهٔ کیلومتر](docs/CLUSTER-LISTS.md) | تماس‌ها، آهنگ و منوی روی تصویر |
| [نصاب](installer/README.md) | روش‌ها، جایگاه‌های نصب و خط فرمان |
| [نصب بدون کدگذاری](docs/SRM.md) | روش SRM و سازوکار به‌روزرسانی با فلش |
| [پورت ۸۰۰۰](docs/REMOTE.md) | نمایش iDrive در مرورگر لپ‌تاپ و دسترسی SSH و SFTP |
| [تغییرات](CHANGELOG.md) | تغییرات هر نسخه |

</details>

<details>
<summary><b>افزونه چطور کار می‌کند؟</b></summary>

- [کارپلی با کابل](docs/CARPLAY.md) — USB، تراشهٔ اپل، iAP2 و AirPlay
- [شبکهٔ محلی](docs/WIRELESS-LOCAL-WIFI.md) — درایور دانگل‌ها، وای‌فای داخلی، بلوتوث و `wifi.conf`
- [اندروید اتوی بی‌سیم](docs/WIRELESS-ANDROID-AUTO.md)
- [کارپلی بی‌سیم با برد واسط Radxa ZERO 3W](docs/WIRELESS-BRIDGE.md)
- [رمزگشای تصویر](docs/DECODER.md) — فایل‌های تنظیمات، پردازش سخت‌افزاری تصویر و کادر اطلاعات سفر
- [تغییرات فورک](docs/FORK-CHANGES.md) — کنترلر، فرمان، منابع صوتی، میکروفون و صفحهٔ iDrive
- [گزارش توسعهٔ Android Auto](docs/ANDROID-AUTO.md) — راه‌اندازی USB و TLS

</details>

<details>
<summary><b>توسعه و مشارکت در پروژه</b></summary>

- [روش مشارکت](CONTRIBUTING.md)
- [محیط توسعه](docs/DEVELOPMENT.md) — ابزارهای QNX 6.5، ساخت و کار روی خودرو
- [دستورهای روزمره](docs/WORKFLOW.md) — ساخت، نصب و اشکال‌زدایی
- [نقشهٔ کد منبع](src/README.md) — فایل‌های سازندهٔ هر برنامه روی دستگاه
- [داده‌های موردنیاز از خودرو](docs/CAR_INPUTS.md) — مقادیر موردنیاز و روش جمع‌آوری

پس از آماده‌سازی ابزارهای QNX SDP 6.5.0، دستور `python scripts/build_all.py` همهٔ بخش‌ها را می‌سازد. افزودن `--install` برنامه را روی خودرو نصب و دستگاه را دوباره راه‌اندازی می‌کند.

</details>

<a name="wall-of-fame"></a>

## <img src="docs/images/icons/trophy.svg" width="26" alt=""> کسانی که پروژه را ساختند

این پروژه حاصل شب‌بیداری جمعی از مالکان BMW است. از همه ممنونیم. شرح کارها از تاریخچهٔ تغییرات و گفت‌وگوها آمده است. لقب‌ها و مدال‌ها را به حساب شوخی تیم بگذارید.

<details>
<summary><b>🏁 تیم اصلی</b></summary>

**<img src="https://avatars.githubusercontent.com/u/6503598?v=4&amp;s=144" width="32" alt="valinet"> [valinet](https://github.com/valinet) — رئیس آخر**

مدیریت و ساخت بیشتر پروژه. اجرای مستقیم CarPlay از تراشهٔ احراز هویت تا تصویر، صدای کابلی Android Auto، نمایش سخت‌افزاری ۶۰ فریم و دستیار گوگل با میکروفون خودرو. تماس و Siri با حذف پژواک BMW حتی با بلوتوث خاموش. منبع موسیقی در Multimedia، محدودکنندهٔ صدا، رفع خش بین آهنگ‌ها و درخواست دوبارهٔ بسته‌های بی‌سیم گمشده. کارپلی با دانگل یا وای‌فای داخلی، GPS خودرو و تخمین موقعیت در تونل. تماس، علاقه‌مندی‌ها، آهنگ، چیدمان 6WA-full و تابلوی سرعت Waze روی کیلومتر. منوی تنظیمات، کادر سفر و صدا، بازگشت از پارک، iDrive و شبیه‌سازی مسیر و کیلومتر در مرورگر. دو جایگاه نصب، فلش غیرفعال‌سازی، بررسی دستورهای نصاب، نصب بدون کدگذاری، ساخت ویندوز، انتشار و شبیه‌ساز.

🏆 خودش ساختش! کابل حالا فقط شارژر است. بالاخره صدا می‌آید، در تونل هم گم نمی‌شود و یک نسخهٔ یدکی دارد. کادر سفر دقیقاً ۳۰ پیکسل چپ‌تر، نه ۲۸! بیش از ۶۰۰ کامیت در شش هفته، خواب اختیاری بود.

**<img src="https://avatars.githubusercontent.com/u/41547798?v=4&amp;s=144" width="32" alt="ghreyy59"> [ghreyy59](https://github.com/ghreyy59) — کمال‌گرا**

فلش‌ها، خطوط، میدان‌ها، نمای نزدیک و فاصله‌ها با قالب اصلی BMW روی کیلومتر و شیشه. خواندن پیچ، فاصله و خیابان از تصویر Waze حتی برای میدان بسته و حروف اعراب‌دار. نصف کردن مصرف پردازنده برای موسیقی، کاهش بیدارشدن صوت بیکار از ۱۰۰۰ به ۵۰ بار و خواندن فایل از ۱۳۰ تا ۱۸۰ به ۱۰ بار در ثانیه. آزادسازی ۱۹۲ کیلوبایت حافظه، رفع انباشت منو و پر شدن دیسک حافظه از گزارش‌ها. شروع هم‌زمان دانگل و USB آیفون با iDrive و حذف مکث‌های ۵، ۳ و ۲ ثانیه‌ای. درایور T3U، تحمل اختلال شبکه و جلوگیری از جایگزینی گوشی توسط آیفون دیگر. بازنمونه‌گیری بدون تغییر بیت‌های موسیقی در صفر دسی‌بل، صدای تماس‌ها، WhatsApp، FaceTime و کلیدهای رادیو. رفع صفحات خالی، ۵۹ فریم زیر اعلان‌ها، میان‌برهای گوشی و اولویت دوربین‌ها. رفع دو ایراد حافظه پیش از جفت‌سازی و حذف اطلاعات تماس از گزارش‌ها. پد لمسی، مسیرهای بیش از ۶۴ پیچ، الفباهای مختلف، ده‌ها اصلاح، حدود ۲۰ درخواست ادغام و مستندات.

🏆 BMW فلش‌هایش را پس می‌خواهد! فکر Waze را می‌خواند، ۱۹۲ کیلوبایت کم کرد و کسی نفهمید. پنج ثانیه هم زیاد است، صفحهٔ خالی توهین شخصی است و هیچ باگی جان به در نبرد. دربارهٔ خروجی سوم میدان نظر دارد. بیش از ۲۰۰ کامیت در دو هفته، آخر هفته کجاست؟

**<img src="https://avatars.githubusercontent.com/u/32216967?v=4&amp;s=144" width="32" alt="JayJay3071"> [JayJay3071](https://github.com/JayJay3071) — بنیان‌گذار**

پروژهٔ پایه و اولین انتشار عمومی Android Auto روی NBT در ۹ نوامبر ۲۰۲۶. مسیر گوگل روی کیلومتر، نصاب، ساخت با یک دستور، کاهش قطعی و پایان درست اتصال. پشتیبانی USB از iOS 27، جفت‌سازی ماندگار، راهنمای مسیر و خطوط CarPlay.

🥇 اولین نفر بود. دسترسی مدیریتی را به سادگی نصب چاپگر کرد و همه را دنبال خودش کشاند.

**<img src="https://avatars.githubusercontent.com/u/159700800?v=4&amp;s=144" width="32" alt="nanaisu"> [nanaisu](https://github.com/nanaisu) — موتورساز**

هستهٔ پروتکل ارتباط با گوشی اندرویدی در [NBT-AAD](https://github.com/Sq00ky/Supra-iDrive6-Android-Auto) و بخشی از کد کنترلر.

🧠 اندرویدی را بدون زیرنویس می‌فهمد. این دیوار باربر است!

**<img src="https://avatars.githubusercontent.com/u/47313950?v=4&amp;s=144" width="32" alt="Kammelleon"> [Kammelleon](https://github.com/Kammelleon) — مکانیک**

رفع ریست هنگام دنده‌عقب، ترکیب صدا در ۴۴٫۱ کیلوهرتز بدون دو تبدیل، حرکت انتخابگر با خم کردن کنترلر، پیام‌های واضح اتصال، بررسی محدوده‌ها در رمزگشا، زمان واقعی در گزارش، اولین راهنما و فرم‌های خطا و سازگاری.

🛟 دندهٔ R برای ریست نیست! از دسامبر با رادیوی روشن پارک می‌کنیم. راهنما را نوشت و گوش طلایی‌اش حتی یک تبدیل اضافی را شنید.

**<img src="https://avatars.githubusercontent.com/u/99185487?v=4&amp;s=144" width="32" alt="Metsavend"> [Metsavend](https://github.com/Metsavend) — کاوشگر**

سازوکار، چیدمان و سطر بالای HUD رنگی 6WA، فلش خطوط، خواندن محدودیت سرعت از نقشه و نمایش تابلو روی کیلومتر و شیشه، GPS خودرو و اتصال بی‌سیم Android Auto، اصلاح و تسریع درایور دانگل‌های سریع و اولویت نام خیابان بر شمارهٔ جاده. [#56](https://github.com/valinet/nbt-aacp/discussions/56)

🚦 دیگر نمی‌شود گفت تابلو را ندیدم! نارنجی تکراری شد و با دو آنتن لذت سرعت دو برابر است.

**<img src="https://avatars.githubusercontent.com/u/85842185?v=4&amp;s=144" width="32" alt="logisk"> [logisk](https://github.com/logisk) — زبان‌شناس صفحهٔ کیلومتر**

تشخیص خودکار نوع، محل و نمایش مسیر 6WA روی شیشه بدون فایل تنظیمات، اندازهٔ نوار فاصله و جای تابلوی سرعت در 6WA-full، نام‌گذاری و عکس مدل‌ها. بازگشت به منوی اصلی پس از خاموشی در CarPlay، انتظار برای سوئیچ، پورت سفارشی SSH، راهنمای بی‌سیم و دو تنظیم 6WB تعویض‌شده. [#304](https://github.com/valinet/nbt-aacp/pull/304) [#337](https://github.com/valinet/nbt-aacp/pull/337) [#113](https://github.com/valinet/nbt-aacp/pull/113)

🪪 هر صفحه اول خودش را معرفی کند! پورت ۲۲ جواب نداد، رفت سراغ ۳۱. تابلو را از مسیر فلش کنار زد و روز کریسمس ۱۱ کامیت ثبت کرد.

</details>

<details>
<summary><b>🛠️ متخصصانی که کدشان در افزونه است</b></summary>

| همکار | کار انجام‌شده | مدال افتخاری |
| --- | --- | --- |
| <img src="https://avatars.githubusercontent.com/u/67861967?v=4&amp;s=128" width="32" alt="BainHAMMER"> [BainHAMMER](https://github.com/BainHAMMER)<br>کابل‌بُر | اتصال خودکار Android Auto بی‌سیم با بررسی نرم‌افزار بلوتوث خودرو و باز شدن شماره‌گیر با TEL. [#181](https://github.com/valinet/nbt-aacp/pull/181) [#254](https://github.com/valinet/nbt-aacp/pull/254) | 🙌 دست‌ها آزاد، گوشی در جیب! |
| <img src="https://avatars.githubusercontent.com/u/147664190?v=4&amp;s=128" width="32" alt="SFGtoha"> [SFGtoha](https://github.com/SFGtoha)<br>همه‌فن‌حریف | نام خیابان و خروجی میدان در Yandex، چیدمان HUD در F15، دانگل T3U Nano و حفظ اتصال گوشی به وای‌فای. [#10](https://github.com/valinet/nbt-aacp/pull/10) [#133](https://github.com/valinet/nbt-aacp/pull/133) [#198](https://github.com/valinet/nbt-aacp/pull/198) [#199](https://github.com/valinet/nbt-aacp/pull/199) | 🗺️ برای HUD آمد و هر چهار کار را انجام داد. |
| <img src="https://avatars.githubusercontent.com/u/5994160?v=4&amp;s=128" width="32" alt="simex31"> [simex31](https://github.com/simex31)<br>استاد کابل | شروع مطمئن CarPlay کابلی، تلاش مجدد هنگام خطا و پیشنهاد محدود کردن حجم گزارش‌ها. [#144](https://github.com/valinet/nbt-aacp/pull/144) [#205](https://github.com/valinet/nbt-aacp/pull/205) | 🔗 یک بار خاموش و روشنش کردی؟ |
| <img src="https://avatars.githubusercontent.com/u/32248768?v=4&amp;s=128" width="32" alt="EdoKrajcir"> [EdoKrajcir](https://github.com/EdoKrajcir)<br>دربان | حفظ صفحهٔ Android Auto هنگام تماس ورودی. [#257](https://github.com/valinet/nbt-aacp/pull/257) | 🚪 صفحهٔ تماس iDrive باید بیرون منتظر بماند. |
| <img src="https://avatars.githubusercontent.com/u/245091967?v=4&amp;s=128" width="32" alt="fskop123-lab"> [fskop123-lab](https://github.com/fskop123-lab)<br>مسیریاب | نمایش فاصله و خیابان کنار فلش HUD در 6WA. [#53](https://github.com/valinet/nbt-aacp/pull/53) | 📏 رسیدیم؟ ۳۰۰ متر دیگر، لطفاً نپرس! |
| <img src="https://avatars.githubusercontent.com/u/356539296?v=4&amp;s=128" width="32" alt="superfun2k26"> [superfun2k26](https://github.com/superfun2k26)<br>آپاراتچی | نمایش مسیر گوشی روی HUD مدل 6WB.  | 🎬 اکران روی نزدیک‌ترین شیشهٔ جلو! |
| <img src="https://avatars.githubusercontent.com/u/1353354?v=4&amp;s=128" width="32" alt="Snaggly"> [Snaggly](https://github.com/Snaggly)<br>مهندس صدا | روش دوم پخش برای خودروهایی که با روش اول صدا ندارند. [#14](https://github.com/valinet/nbt-aacp/discussions/14) | 🔊 نقشهٔ دوم، سکوت گزینه نبود. |
| <img src="https://avatars.githubusercontent.com/u/4619096?v=4&amp;s=128" width="32" alt="zikson"> [zikson](https://github.com/zikson)<br>نوازندهٔ درام | رفع قطع موسیقی هنگام اوج ناگهانی صدا. [#152](https://github.com/valinet/nbt-aacp/pull/152) | 🥁 دیگر خودرو هم ضرب را گم نمی‌کند. |
| <img src="https://avatars.githubusercontent.com/u/181408043?v=4&amp;s=128" width="32" alt="RobertStaceyCodes"> [RobertStaceyCodes](https://github.com/RobertStaceyCodes)<br>مینیمالیست | نوار کوچک حجم صدا در بالای تصویر. [#148](https://github.com/valinet/nbt-aacp/pull/148) | 🤏 پلک بزنی از دستش می‌دهی. |
</details>

<details>
<summary><b>🔬 پژوهشگرانی که رفتار خودرو را کشف کردند و مبنای کد را ساختند</b></summary>

| همکار | کار انجام‌شده | مدال افتخاری |
| --- | --- | --- |
| <img src="https://avatars.githubusercontent.com/u/102053416?v=4&amp;s=128" width="32" alt="Nunovaz9117"> [Nunovaz9117](https://github.com/Nunovaz9117)<br>کلیدساز | راه‌اندازی و اندازه‌گیری نقطهٔ دسترسی وای‌فای داخلی NBT و ثبت دستورهایی که افزونه به کار می‌برد. [#72](https://github.com/valinet/nbt-aacp/pull/72) | 🗝️ از اول همین‌جا بود، یک درگاه USB آزاد شد. |
| <img src="https://avatars.githubusercontent.com/u/8038551?v=4&amp;s=128" width="32" alt="OrpheeGT"> [OrpheeGT](https://github.com/OrpheeGT)<br>کارآگاه | کشف روش پخش منبع موسیقی خود خودرو و بهبود پایداری CarPlay در فورکی که بسیاری از اصلاحاتش منتقل شد.  | 🔍 با همهٔ ورودی‌های صدا خصوصی صحبت کرد. |
| <img src="https://avatars.githubusercontent.com/u/34313125?v=4&amp;s=128" width="32" alt="PCichowczyc"> [PCichowczyc](https://github.com/PCichowczyc)<br>شکارچی ارواح | بررسی HUD مدل 6WB، رفع تأخیر، نام‌های طولانی‌تر خیابان و حذف فلش باقی‌مانده. [#47](https://github.com/valinet/nbt-aacp/discussions/47) | 👻 از روح هیچ فلشی نمی‌ترسد. |
| <img src="https://avatars.githubusercontent.com/u/259571001?v=4&amp;s=128" width="32" alt="Tobias-vdp-mlm"> [Tobias-vdp-mlm](https://github.com/Tobias-vdp-mlm)<br>نقشه‌بردار | بررسی ساختار HUD مدل 6WA و فراهم کردن نمایش فلش پیچ‌ها. [#38](https://github.com/valinet/nbt-aacp/discussions/38) | 🪟 فلش روی شیشه، سرها بالا! |
| <img src="https://avatars.githubusercontent.com/u/264590229?v=4&amp;s=128" width="32" alt="aurimelisltu"> [aurimelisltu](https://github.com/aurimelisltu)<br>اولین لمس | روش ارتباط پد iDrive Touch و نوشتن برنامه برای استفاده از آن. [#16](https://github.com/valinet/nbt-aacp/discussions/16) | 👆 اولین لمس جواب داد. |
| <img src="https://avatars.githubusercontent.com/u/191627648?v=4&amp;s=128" width="32" alt="mmsa-tech"> [mmsa-tech](https://github.com/mmsa-tech)<br>خبرنگار | تحقیق تکمیلی پد و گزارش X3 برای گزینهٔ Restore audio source. [#207](https://github.com/valinet/nbt-aacp/discussions/207) [#64](https://github.com/valinet/nbt-aacp/discussions/64) | 📮 گزارش زنده از X3، ادامه در اخبار ساعت یازده. |
| <img src="https://avatars.githubusercontent.com/u/260231536?v=4&amp;s=128" width="32" alt="bralex3399"> [bralex3399](https://github.com/bralex3399)<br>دوربین آهسته | کشف علت از دست رفتن ضربهٔ دوم، چون پد گاهی برداشتن انگشت را تازه در لمس بعدی اعلام می‌کند. [#207](https://github.com/valinet/nbt-aacp/discussions/207) | 🐌 ضربه، کمی صبر، ضربه! |
| <img src="https://avatars.githubusercontent.com/u/12221410?v=4&amp;s=128" width="32" alt="BugTan"> [BugTan](https://github.com/BugTan)<br>شکارچی باگ | توقف فلش‌ها بعد از ۶۴ پیچ، باقی ماندن فلش مسیر قبلی و نمایش نادرست نام چینی گوشی.  | 🐛 در پیچ ۶۵ از کد جلو زد. |
| <img src="https://avatars.githubusercontent.com/u/364906233?v=4&amp;s=128" width="32" alt="Shadow-Ulli"> [Shadow-Ulli](https://github.com/Shadow-Ulli)<br>ناخدا | گزارش‌های لازم برای راه‌اندازی دکمه‌های تغییر آهنگ روی رادیو. [#48](https://github.com/valinet/nbt-aacp/discussions/48) | ⏭️ بعدی! قبلی هم همین‌طور. |
| <img src="https://avatars.githubusercontent.com/u/108192843?v=4&amp;s=128" width="32" alt="alexwafer"> [alexwafer](https://github.com/alexwafer)<br>مسافر زمان | پیدا کردن پیام بلوتوث ناسازگار با نرم‌افزار قدیمی برای CarPlay بی‌سیم روی NBT سال ۲۰۱۲. [#238](https://github.com/valinet/nbt-aacp/discussions/238) | 🕰️ خودرو از قابلیت قدیمی‌تر است، ولی کار می‌کند. |
| <img src="https://avatars.githubusercontent.com/u/364149976?v=4&amp;s=128" width="32" alt="bartekbilin"> [bartekbilin](https://github.com/bartekbilin)<br>ضبط‌کنندهٔ میدانی | ضبط پیام‌های اصلی HUD خودرو به عنوان الگوی چیدمان 6WA-full. [#40](https://github.com/valinet/nbt-aacp/discussions/40) | 🎙️ صدای خود BMW روی نوار. |
</details>

<details>
<summary><b>🎯 آزمایش‌ها، گزارش‌ها و کارهای تکمیلی</b></summary>

| همکار | کار انجام‌شده | مدال افتخاری |
| --- | --- | --- |
| <img src="https://avatars.githubusercontent.com/u/32198710?v=4&amp;s=64" width="32" alt="peppearci"> [peppearci](https://github.com/peppearci)<br>رانندهٔ MINI | تطبیق تصویر با صفحهٔ گرد MINI. [#149](https://github.com/JayJay3071/nbt-android-auto/pull/149) | ⭕ بالاخره مربع را در دایره جا داد. |
| <img src="https://avatars.githubusercontent.com/u/9249530?v=4&amp;s=64" width="32" alt="lasttry"> [lasttry](https://github.com/lasttry)<br>پنگوئن | ساخت پروژه در لینوکس. [#171](https://github.com/valinet/nbt-aacp/pull/171) | 🐧 روی سیستم من کار می‌کند، حالا روی مال شما هم همین‌طور. |
| <img src="https://avatars.githubusercontent.com/u/38551649?v=4&amp;s=64" width="32" alt="lastcodeb"> [lastcodeb](https://github.com/lastcodeb)<br>ممتحن | اصلاح آزمون CarPlay بی‌سیم. [#119](https://github.com/JayJay3071/nbt-android-auto/pull/119) | ✅ چه کسی آزمون‌ها را می‌آزماید؟ ایشان! |
| <img src="https://avatars.githubusercontent.com/u/369020619?v=4&amp;s=64" width="32" alt="pawel20let-jpg"> [pawel20let-jpg](https://github.com/pawel20let-jpg)<br>پارکبان | بازگرداندن تصویر پس از پارک در F06. [#151](https://github.com/valinet/nbt-aacp/discussions/151) | 🅿️ درست همان‌جا که گذاشته بودید تحویل می‌دهد. |
| <img src="https://avatars.githubusercontent.com/u/368126288?v=4&amp;s=64" width="32" alt="lukkrudog"> [lukkrudog](https://github.com/lukkrudog)<br>شنوندهٔ خوب | گزارش‌هایی که علت شنیده نشدن صدای طرف مقابل در CarPlay را روشن کرد. [#45](https://github.com/valinet/nbt-aacp/discussions/45) | 👂 الو؟ تا درست شدنش پشت خط ماند. |
| <img src="https://avatars.githubusercontent.com/u/5487950?v=4&amp;s=64" width="32" alt="kaiserdj"> [kaiserdj](https://github.com/kaiserdj)<br>کرنومتر | گزارش MINI که ظاهر شدن لحظه‌ای صفحهٔ تماس iDrive را نشان داد. [#257](https://github.com/valinet/nbt-aacp/pull/257) | ⚡ به اندازهٔ یک پلک زدن بود، باز هم دید. |
| <img src="https://avatars.githubusercontent.com/u/13656586?v=4&amp;s=64" width="32" alt="harryberlin"> [harryberlin](https://github.com/harryberlin)<br>نگهبان شب | برنگشتن تصویر پس از دید در شب و دوربین جانبی و اختلاف نام خیابان بین HUD و کیلومتر. [#230](https://github.com/valinet/nbt-aacp/discussions/230) [#221](https://github.com/valinet/nbt-aacp/discussions/221) | 🌃 تفاوت را در حرکت پیدا کرد. |
| <img src="https://avatars.githubusercontent.com/u/362464969?v=4&amp;s=64" width="32" alt="K2xan"> [K2xan](https://github.com/K2xan)<br>عینک‌ساز | گزارش ریز بودن فلش‌ها که باعث استفاده از ردیف خطوط اصلی BMW شد. [#75](https://github.com/valinet/nbt-aacp/discussions/75) | 👓 این‌طوری بهتر است یا آن‌طوری؟ همین‌طوری! |
| <img src="https://avatars.githubusercontent.com/u/37696573?v=4&amp;s=64" width="32" alt="jacksonattwood"> [jacksonattwood](https://github.com/jacksonattwood)<br>صبور | ناپدید شدن فلش‌ها هنگام سکوت گوشی. [#38](https://github.com/valinet/nbt-aacp/discussions/38) | 🧘 ۵۶ ثانیه سکوت را تحمل کرد. |
| <img src="https://avatars.githubusercontent.com/u/268567181?v=4&amp;s=64" width="32" alt="tofandao-stack"> [tofandao-stack](https://github.com/tofandao-stack)<br>نقشه‌بردار | حذف رقم اول فاصله در Waze و نمایش ۷۰ متر به‌جای ۴۹۰ متر.  | 🔢 حواستان به فاصلهٔ ۴۲۰ متری باشد! |
| <img src="https://avatars.githubusercontent.com/u/280288009?v=4&amp;s=64" width="32" alt="dontpannic88"> [dontpannic88](https://github.com/dontpannic88)<br>متر نواری | اندازه‌های نمایشگر رنگی F11 برای تشخیص خودکار.  | 📐 دو بار اندازه بگیر، یک بار رسم کن. |
| <img src="https://avatars.githubusercontent.com/u/354201305?v=4&amp;s=64" width="32" alt="vldbg"> [vldbg](https://github.com/vldbg)<br>دوست مکاتبه‌ای | ثبت پاسخ‌های صفحهٔ 6WA و HUD آن از روی NBT Evo. [#30](https://github.com/valinet/nbt-aacp/discussions/30) | ✉️ صفحهٔ کیلومتر همیشه جواب نامه را می‌دهد. |
| <img src="https://avatars.githubusercontent.com/u/82784605?v=4&amp;s=64" width="32" alt="bola980"> [bola980](https://github.com/bola980)<br>بدلکار | شبیه‌ساز اجرای کد صفحهٔ کیلومتر روی رایانه. [#98](https://github.com/valinet/nbt-aacp/discussions/98) | 🕹️ برای ساخت این فلش به هیچ خودرویی آسیب نرسید. |
| <img src="https://avatars.githubusercontent.com/u/45104771?v=4&amp;s=64" width="32" alt="cFyt"> [cFyt](https://github.com/cFyt)<br>صرفه‌جو | نشان داد آیفونی که مدام قطع می‌شود با جریان ۵۰۰ میلی‌آمپر متصل می‌ماند. [#35](https://github.com/JayJay3071/nbt-android-auto/issues/35) | 🔋 نصف توان، تمام امکانات کارپلی. |
| <img src="https://avatars.githubusercontent.com/u/84930387?v=4&amp;s=64" width="32" alt="wesleyredhat"> [wesleyredhat](https://github.com/wesleyredhat)<br>تکنسین آزمایشگاه | گزارش آزمایشگاهی از آیفون‌هایی که پی‌درپی وصل می‌شدند. [#5](https://github.com/valinet/nbt-aacp/pull/5) | 🔬 این یکی را روی میز آزمایش کنید. |
| <img src="https://avatars.githubusercontent.com/u/7304296?v=4&amp;s=64" width="32" alt="Madq92"> [Madq92](https://github.com/Madq92)<br>دکمه‌زن | پیشنهاد دکمهٔ Reboot در نصاب. [#7](https://github.com/valinet/nbt-aacp/pull/7) | 🔘 این دکمه چه می‌کند؟ همان که رویش نوشته. |
| <img src="https://avatars.githubusercontent.com/u/60840908?v=4&amp;s=64" width="32" alt="shilapi"> [shilapi](https://github.com/shilapi)<br>راه‌یاب | مسیر اجرای CarPlay از طریق USB در xcertplay.  | 🥾 رد پاها را دنبال کردیم. |

</details>

**مترجمان رابط وب** — [botho](https://github.com/botho) فرانسوی، [Metsavend](https://github.com/Metsavend) استونیایی، [lasttry](https://github.com/lasttry) پرتغالی و [Madq92](https://github.com/Madq92) چینی. این ترجمه‌ها در زمان نگارش متن اصلی هنوز منتشر نشده بودند.

از همهٔ رانندگانی که نسخه‌های آزمایشی را امتحان کردند و عکس، گزارش یا فایل ثبت رویداد فرستادند، ممنونیم. نامشان در [فهرست سازگاری](docs/COMPATIBILITY.md) آمده است. برای همکاری، رفع ایراد یا اصلاح نام و شرح مشارکت‌ها به [گفت‌وگوهای پروژه](https://github.com/valinet/nbt-aacp/discussions) سر بزنید.

<a name="credits-and-license"></a>

## <img src="docs/images/icons/credits.svg" width="26" alt=""> سازندگان و مجوزها

این فورک راهنمای فارسی [پروژهٔ اصلی](https://github.com/valinet/nbt-aacp) را ارائه می‌کند. زبان برنامه و منوهای خودرو تغییری نکرده است. پروژه بر پایهٔ [NBT-AAD از nanaisu](https://github.com/Sq00ky/Supra-iDrive6-Android-Auto) برای هستهٔ پروتکل Android Auto و بخش‌هایی از کد کنترلر و همچنین [nbt-android-auto از JayJay3071](https://github.com/JayJay3071/nbt-android-auto) ساخته شده است. پیاده‌سازی CarPlay با کابل از [xcertplay](https://github.com/shilapi/xcertplay) پیروی می‌کند.

[PolyForm Noncommercial 1.0.0](LICENSE) استفادهٔ شخصی و سایر کاربردهای غیرتجاری را رایگان مجاز می‌داند و استفادهٔ تجاری از بخش‌های مشمول آن مجاز نیست. کارپلی (`nbt_carplay`)، رمزگشای تصویر (`nbt_decoder`) و [دیگر اجزای فهرست‌شده](NOTICE.md#gplv3-parts) تحت [GNU GPL نسخهٔ ۳](LICENSE-GPL-3.0.txt) هستند. [اعلان‌های حقوقی وابستگی‌ها](NOTICE.md) شامل Mbed TLS، FFmpeg، lwIP، Monocypher، Dropbear و OpenSSH است.

<div dir="ltr">

Required Notice: Copyright (c) 2026 nanaisu - NBT-AAD (https://github.com/Sq00ky/Supra-iDrive6-Android-Auto)

</div>

<a name="disclaimer-and-limitation-of-liability"></a>

## <img src="docs/images/icons/legal.svg" width="26" alt=""> هشدارها و محدودیت مسئولیت

نصب و استفاده با مسئولیت شماست. خرابی دائمی دستگاه، هزینهٔ تعمیر و اختلال در دوربین و هشدارهای پارک ممکن است. هنگام رانندگی گوشی یا تنظیمات را دستکاری نکنید. هنگام مانور محیط اطراف را مستقیم بررسی کنید.

<details>
<summary><b>متن کامل فارسی شرایط استفاده و محدودیت مسئولیت</b></summary>

**پروژهٔ مستقل و آزمایشی** — این پروژهٔ تفریحی و غیرتجاری هیچ وابستگی، مجوز، حمایت مالی یا تأییدی از BMW AG، Harman، Apple Inc. یا Google LLC ندارد. نام‌های BMW، iDrive، CarPlay و Android Auto علائم تجاری صاحبانشان هستند. این نام‌ها فقط برای شناسایی سامانه‌های موردنظر به کار می‌روند و دلالت بر تأیید رسمی ندارند.

در این متن، نرم‌افزار شامل کد منبع، فایل‌های اجرایی، نصاب‌ها، اسکریپت‌ها، فایل‌های پیکربندی و مستندات همراه است.

**بدون تضمین** — تا حد مجاز قانون، نرم‌افزار به شکل موجود و در حد دسترسی فعلی عرضه می‌شود. هیچ ضمانت یا شرط صریح، ضمنی یا قانونی از جمله قابلیت عرضهٔ تجاری، تناسب برای هدف خاص یا عدم نقض حقوق دیگران ارائه نمی‌شود. بی‌خطا بودن، امنیت، پایداری، سازگاری با خودرو، یونیت، میان‌افزار، گوشی یا تجهیزات خاص و تداوم سازگاری بعد از به‌روزرسانی تضمین نمی‌شود.

**خطرهای نصب و استفاده** — دریافت دسترسی مدیریتی، نصب، به‌روزرسانی، تنظیم یا حذف نرم‌افزار ممکن است پیکربندی اصلی دستگاه را تغییر دهد. پیامدها می‌تواند شامل ناپایداری، توقف ناگهانی، از دست رفتن عملکرد یا اطلاعات، آسیب‌پذیری امنیتی، آسیب دائمی یا از کار افتادن کامل دستگاه باشد. دوربین عقب، حسگر فاصلهٔ پارک، نمایشگرها و هشدارهای صوتی هم ممکن است دچار اختلال شوند.

عیب‌یابی، بازیابی، برنامه‌ریزی مجدد، تعمیر یا تعویض ممکن است به متخصص و هزینهٔ قابل‌توجه نیاز داشته باشد. بسته به قانون و شرایط ضمانت، این تغییرات می‌تواند بر پوشش ضمانت سازنده یا دریافت خدمات مورد حمایت او اثر بگذارد.

تصمیم به نصب و استفاده و رعایت احتیاط‌های متناسب با تجهیزاتتان، از جمله تهیهٔ نسخهٔ پشتیبان در صورت امکان، بر عهدهٔ شماست. تا جایی که قانون اجازه می‌دهد، خطرهای نصب و استفاده را خودتان می‌پذیرید.

**حدود مسئولیت** — با رعایت حمایت‌های الزامی قانون که در ادامه آمده، تا حد مجاز قانون نویسندگان، نگهدارندگان، مشارکت‌کنندگان و دارندگان حق نشر پروژه و اجزای بالادستی مسئول ادعا، خسارت، زیان یا هزینهٔ مرتبط با نرم‌افزار، نصب، به‌روزرسانی، پیکربندی، حذف، استفاده، ناتوانی در استفاده یا اتکا به مستندات آن نیستند.

این محدودیت زیان‌های مستقیم، غیرمستقیم، اتفاقی، خاص و تبعی، آسیب به خودرو، یونیت، گوشی یا دیگر اموال، هزینهٔ عیب‌یابی، بازیابی، تعمیر، تعویض، برنامه‌ریزی مجدد و یدک‌کشی، محرومیت از استفاده و از دست رفتن یا خرابی داده‌ها را در بر می‌گیرد. مبنای ادعا، از جمله قرارداد یا مسئولیت مدنی مانند سهل‌انگاری، تغییری در آن ایجاد نمی‌کند، حتی اگر احتمال خسارت از پیش اعلام شده باشد.

**ایمنی** — نصب، به‌روزرسانی، تنظیم و آزمایش اولیه را فقط در حالت پارک ایمن انجام دهید. تصویر دوربین، نمایشگرها و هشدارهای پارک ممکن است قطع، با تأخیر یا اشتباه باشند. فقط به آن‌ها تکیه نکنید. هنگام مانور، اطراف را مستقیم بررسی و احتیاط کنید. هنگام رانندگی با گوشی یا تنظیمات نرم‌افزار کار نکنید. هر اختلالی در عملکرد ایمن خودرو را پیش از رانندگی برطرف کنید.

**رعایت قانون و شرایط اشخاص ثالث** — انطباق نصب و استفاده با قوانین و شرایط اشخاص ثالث بر عهدهٔ شماست. این اطلاعیه حق تازه‌ای برای استفاده از نرم‌افزارهای اختصاصی، خدمات یا علائم تجاری دیگران اعطا نمی‌کند.

**پشتیبانی** — جز در موارد الزام قانونی یا توافق صریح کتبی، نویسندگان، نگهدارندگان و مشارکت‌کنندگان تعهدی به پشتیبانی، نگهداری، اصلاحات امنیتی، رفع ایراد، به‌روزرسانی یا حفظ سازگاری ندارند.

**حمایت‌های الزامی قانون** — این متن مسئولیت ناشی از تقلب، سوءرفتار عمدی یا هر مسئولیتی را که قانوناً قابل حذف یا محدود کردن نیست، منتفی یا محدود نمی‌کند. اگر قانون منع کند، این قاعده شامل سهل‌انگاری فاحش، مرگ و صدمهٔ بدنی نیز می‌شود. هیچ حق قانونی غیرقابل اسقاطی با این متن از بین نمی‌رود.

**مجوزهای حاکم** — نرم‌افزار و اجزایش تابع مجوزهای مربوط و اعلان‌های اشخاص ثالث هستند. این متن مکمل مجوزهاست، جای آن‌ها را نمی‌گیرد و حقوق اعطاشده را بیشتر محدود نمی‌کند. در صورت تعارض، مجوز مربوط به هر جزء ملاک است.

[متن اصلی انگلیسی](README.en.md#disclaimer-and-limitation-of-liability)

</details>

</div>
