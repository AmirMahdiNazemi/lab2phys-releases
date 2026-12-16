<p align="center"><img src="assets/header.svg" alt="LAB2PHYS" width="100%"></p>

<p align="right"><span dir="rtl"><a href="README.fa.md"><strong>فارسی</strong></a> | <a href="README.md">English</a></span></p>

<p align="center"><img src="assets/chip-status.svg" alt="STATUS ACTIVE" height="30"> <img src="assets/chip-platform.svg" alt="PLATFORM ANDROID + WINDOWS" height="30"> <img src="assets/chip-release.svg" alt="RELEASE v1.1.1" height="30"></p>

<div dir="rtl">

<img src="assets/sec-01-manifest.svg" alt="01 MANIFEST" width="100%">

```text
NAME     ::  LAB2PHYS
MAKER    ::  Aion Technologies
PACKAGE  ::  Android: ir.lab2phys.webpoc · Desktop: ir.lab2phys.desktop
PLATFORM ::  Android 8.0+ (arm64-v8a) · Windows 10/11 x64 (desktop)
RELEASE  ::  Android v1.1.0 · Desktop v1.1.1 (production-signed)
CHANNEL  ::  Signed releases via the in-app updater
```

LAB2PHYS یک **آزمایشگاه فیزیک آفلاین** برای اندروید و دسکتاپ ویندوز است: آزمایش‌های مدار با محاسبات واقعی، تبدیل کد به PDF، سازنده مدار و کامپایل واقعی LaTeX — همه روی گوشی یا کامپیوتر شما، بدون سرور.

این ریپو **فقط نسخه‌های منتشرشده** را نگه می‌دارد: APK اندروید به‌همراه `update-manifest.json` امضاشده با Ed25519 (و فایل `.sig`) برای آپدیتر داخل برنامه، ماژول اختیاری Tectonic، و نسخه دسکتاپ ویندوز (`LAB2PHYS-Setup-x64.exe`) به‌همراه `latest.json` امضاشده روی شاخه `desktop-updates`. سورس برنامه اینجا نیست و در یک ریپوی خصوصی جداگانه نگه‌داری می‌شود. یک mirror از این ریپو در [AmirMahdiNazemi/lab2phys-releases](https://github.com/AmirMahdiNazemi/lab2phys-releases) هست و برنامه به‌صورت خودکار به آن fallback می‌کند.

**کانال پایدار.** نسخه‌های منتشرشده اینجا بیلدهای پایدار و امضاشده برای استفاده روزمره‌اند؛ آپدیتر داخل برنامه فقط پس از بررسی امضا، حجم و SHA-256 دانلود نصب می‌کند. نصب‌های قدیمی که با گواهی تست debug امضا شده بودند نمی‌توانند درجا آپدیت شوند — یک بار حذف و نصب تازه کنید؛ PDFهای شما در Download حفظ می‌شوند.

<img src="assets/sec-02-arsenal.svg" alt="02 ARSENAL" width="100%">

- **آزمایش‌های مدار.** مقاومت معادل بین هر دو گره، حلقه‌های KVL/KCL، خازن‌ها و بیشتر — محاسبه واقعی روی دستگاه، با مقایسه با مقادیر اندازه‌گیری‌شده آزمایشگاه.
- **ابزارهای آفلاین.** تبدیل کد به PDF با هایلایت سینتکس و سازنده مدار که سورسش را داخل برنامه ویرایش می‌کنید؛ ویرایش‌ها بعد از راه‌اندازی مجدد باقی می‌مانند.
- **TeX واقعی.** ماژول دانلودی **Tectonic** (‏۲۶MB) در اندروید، و Tectonic داخلی در نسخه دسکتاپ، LaTeX واقعی را کاملاً آفلاین به PDF تبدیل می‌کنند — انگلیسی و فارسی (xepersian با Vazirmatn) شامل است. بدون ماژول، ابزار TeX صادقانه غیرفعال می‌ماند؛ چیزی جعل نمی‌شود. گزارش‌های PDF دسکتاپ با فونت وزیرمتن ساخته می‌شوند و بخش کد ندارند.
- **آپدیت صادقانه.** آپدیتر داخل برنامه اول manifest امضاشده Ed25519، بعد حجم دقیق و SHA-256 دانلود را بررسی می‌کند و تازه بعدش نصب می‌کند. نصب‌کننده سیستم همیشه اول می‌پرسد — چیزی پشت سر شما آپدیت نمی‌شود.
- **اول آفلاین.** یک APK / یک اینستالر، پایتون روی دستگاه، بدون حساب، بدون سرور، بدون آپلود.

<table>
<tr>
<td width="33%" valign="top"><img src="assets/card-01.svg" alt="آزمایش‌های مدار" width="100%"></td>
<td width="33%" valign="top"><img src="assets/card-02.svg" alt="ابزارهای آفلاین" width="100%"></td>
<td width="33%" valign="top"><img src="assets/card-03.svg" alt="ماژول واقعی Tectonic" width="100%"></td>
</tr>
</table>

<table>
<tr>
<td width="33%" valign="top"><img src="assets/shot-01-home.svg" alt="صفحه خانه LAB2PHYS در اندروید" width="100%"></td>
<td width="33%" valign="top"><img src="assets/shot-02-code.svg" alt="صفحه کد آزمایش در اندروید" width="100%"></td>
<td width="33%" valign="top"><img src="assets/shot-03-tools.svg" alt="صفحه ابزارها در اندروید" width="100%"></td>
</tr>
</table>

<p align="center"><strong>دسکتاپ ویندوز</strong></p>

<table>
<tr>
<td width="33%" valign="top"><img src="assets/desktop-01-home.svg" alt="صفحه خانه LAB2PHYS در دسکتاپ ویندوز" width="100%"></td>
<td width="33%" valign="top"><img src="assets/desktop-02-board.svg" alt="بردبرد LAB2PHYS در دسکتاپ ویندوز" width="100%"></td>
<td width="33%" valign="top"><img src="assets/desktop-03-compiler.svg" alt="کامپایلر LAB2PHYS در دسکتاپ ویندوز" width="100%"></td>
</tr>
</table>

<img src="assets/stack.svg" alt="Stack" width="100%">

<img src="assets/sec-03-get-it.svg" alt="03 GET IT" width="100%">

**Android 8.0+**

1. APK را از [آخرین release](releases/latest) دانلود کنید (یا [v1.1.0](releases/tag/v1.1.0)). دو asset دیگر (`update-manifest.json` و `.sig`) برای آپدیتر داخل برنامه‌اند — نصب عادی فقط به APK نیاز دارد.
2. روی اندروید 8.0 یا جدیدتر بازش کنید و نصب‌کننده استاندارد را دنبال کنید. اگر اندروید پرسید، اول از مرورگرتان اجازه «نصب برنامه‌های ناشناس» را بدهید.
3. اختیاری: دانلود را با `apk_sha256` ثبت‌شده در `update-manifest.json` بررسی کنید.

**Windows 10/11 (دسکتاپ، ۶۴ بیتی)**

1. فایل `LAB2PHYS-Setup-x64.exe` را از [release دسکتاپ v1.1.1](releases/tag/desktop-v1.1.1) دانلود کنید (در حال حاضر در mirror شخصی منتشر شده و کانال اصلی سازمان به‌زودی دنبال می‌شود). SHA-256: ‏`101DDE6478E902C8AAB7A84AD22121470C92E2B866B8E7C5DEA3E34D93DEC9DB`
2. نصب‌کننده را اجرا کنید — کاربرمحور است، به دسترسی مدیریت نیاز ندارد و می‌توانید پوشه نصب را خودتان انتخاب کنید. داده‌های شما همیشه در `%LOCALAPPDATA%\LAB2PHYS\data` می‌مانند، حتی اگر جای دیگری نصب کنید.
3. نسخه دسکتاپ **بدون امضای دیجیتال** است: ممکن است SmartScreen ویندوز هشدار بدهد («Windows protected your PC») — بعد از بررسی SHA-256 بالا، **More info → Run anyway** را بزنید.
4. آپدیت دسکتاپ با شاخه `desktop-updates` همین ریپو بررسی می‌شود (manifest امضاشده Ed25519؛ برنامه قبل از نصب امضا را بررسی می‌کند). Tectonic داخل خود اپ دسکتاپ bundle شده و کامپایل TeX کاملاً آفلاین کار می‌کند.

قبلاً نصب کرده‌اید؟ LAB2PHYS این Releases را برای بیلدهای جدیدتر امضاشده بررسی می‌کند — از تب خانه، کارت **Update** ← **Check for updates**. دانلودها قبل از نصب روی دستگاه با حجم و SHA-256 بررسی می‌شوند.

**ماژول Tectonic (اختیاری، ۲۶MB — اندروید)**

1. در برنامه: تب خانه ← کارت ماژول **Tectonic** ← **دانلود و نصب**. این تنها مرحله‌ای است که به شبکه نیاز دارد.
2. ماژول، prerelease ‏`module-tectonic-v1.0.0` همین‌جاست به‌همراه `module-catalog.json` امضاشده روی شاخه `main` این ریپو. امضا، هش، ABI و نسخه قبل از استخراج بررسی می‌شوند؛ حذف ماژول هرگز PDFهای شما را پاک نمی‌کند.
3. بعد از نصب، کامپایل TeX کاملاً آفلاین کار می‌کند (ابزارها ← **کامپایل TeX (تکتونیک)**).

**اعتماد آپدیتر چطور کار می‌کند**

- `update-manifest.json` (و `module-catalog.json` برای ماژول، و `latest.json` دسکتاپ) با **Ed25519** امضا شده‌اند. برنامه فقط کلید عمومی را دارد و امضا روی بایت‌های دقیق فایل را قبل از هر اقدامی بررسی می‌کند. کلید خصوصی هرگز منتشر نمی‌شود.
- هر URL دارایی **HTTPS** است و `size` و `sha256` دقیق دارد؛ برنامه هر دو را بعد از دانلود دوباره چک می‌کند و در صورت عدم تطابق رد می‌کند.
- اندروید می‌خواهد آپدیت، **همان گواهی امضای** نسخه نصب‌شده را داشته باشد تا release دیگری با کلید متفاوت نتواند جای نصب شما را بگیرد.

<img src="assets/sec-04-signal.svg" alt="04 SIGNAL" width="100%">

سوال، باگ یا ایده درباره برنامه: از کانال پشتیبانی برنامه استفاده کنید. برای بقیه چیزهایی که Aion Technologies می‌سازد، به [صفحه سازمان](https://github.com/AION-Industries) سر بزنید.


**مجوزهای شخص ثالث**

LAB2PHYS برخی اجزای متن‌باز را تحت مجوزهای خودشان همراه دارد (متن کامل در فایل `THIRD-PARTY-LICENSES.txt` همین ریپو): ‏Tectonic با مجوز MIT، فونت وزیرمتن با SIL OFL 1.1 و DejaVu Sans Mono با مجوز آزاد. این به‌معنای تأیید یا وابستگی از طرف سازندگان آن‌ها نیست.

<p align="center"><img src="assets/footer.svg" alt="End of transmission" width="100%"></p>

</div>
