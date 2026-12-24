<p align="center">
<img src="assets/logo.png" alt="DT Connect" width="120">
</p>

<h1 align="center">DT Connect</h1>

<p align="center">
<a href="https://github.com/DataCraft-Team/DT-Connect/releases/latest"><img src="https://img.shields.io/github/v/release/DataCraft-Team/DT-Connect?label=version&color=14b8a6" alt="version"></a>
<a href="https://github.com/DataCraft-Team/DT-Connect/releases"><img src="https://img.shields.io/github/downloads/DataCraft-Team/DT-Connect/total?color=14b8a6" alt="downloads"></a>
</p>

<div dir="rtl">

<p align="center"><b>اپ رسمی دیتاکرفت</b> برای ویندوز، اندروید، مک، لینوکس و مرورگرها<br>فقط با لینک اشتراک‌تان وارد شوید و با یک لمس به سریع‌ترین سرور وصل شوید.</p>

## ⬇️ دانلود — نسخه‌ی 2.2.0

| سیستم | دانلود | برای چه کسی |
| --- | --- | --- |
| 🪟 **ویندوز ۱۱ و ۱۰** (نسخه‌ی ۱۸۰۹ به بعد، ۶۴ بیتی) | [**DT-Connect-Setup.exe**](https://github.com/DataCraft-Team/DT-Connect/releases/download/v2.2.0/DT-Connect-Setup-2.2.0.exe) | همه‌ی کامپیوترهای ویندوزی |
| 🤖 **اندروید ۵ به بالا** | [**DT-Connect.apk**](https://github.com/DataCraft-Team/DT-Connect/releases/download/v2.2.0/DT-Connect-2.2.0-android-universal.apk) | همه‌ی گوشی‌ها و تبلت‌های اندرویدی (یک فایل برای همه) |
| 🍎 **مک** با تراشه‌ی Apple (M1 و جدیدتر) | [**mac-arm64.pkg**](https://github.com/DataCraft-Team/DT-Connect/releases/download/v2.2.0/DT-Connect-2.2.0-mac-arm64.pkg) | macOS 13 به بالا |
| 🍎 **مک** اینتل | [mac-x64.pkg](https://github.com/DataCraft-Team/DT-Connect/releases/download/v2.2.0/DT-Connect-2.2.0-mac-x64.pkg) | macOS 13 به بالا |
| 🐧 **لینوکس** | [نصب با یک دستور](#install) | توزیع، نسخه و پردازنده را خودش تشخیص می‌دهد |
| 🐧 اوبونتو، دبیان، مینت، Pop!_OS | [amd64.deb](https://github.com/DataCraft-Team/DT-Connect/releases/download/v2.2.0/DT-Connect-2.2.0-linux-amd64.deb) · [arm64.deb](https://github.com/DataCraft-Team/DT-Connect/releases/download/v2.2.0/DT-Connect-2.2.0-linux-arm64.deb) | نصب دستی |
| 🐧 فدورا، RHEL، Rocky، AlmaLinux، openSUSE | [x86_64.rpm](https://github.com/DataCraft-Team/DT-Connect/releases/download/v2.2.0/DT-Connect-2.2.0-linux-x86_64.rpm) · [aarch64.rpm](https://github.com/DataCraft-Team/DT-Connect/releases/download/v2.2.0/DT-Connect-2.2.0-linux-aarch64.rpm) | نصب دستی |
| 🐧 آرچ، مانجارو، EndeavourOS | [x64.pacman](https://github.com/DataCraft-Team/DT-Connect/releases/download/v2.2.0/DT-Connect-2.2.0-linux-x64.pacman) · [aarch64.pacman](https://github.com/DataCraft-Team/DT-Connect/releases/download/v2.2.0/DT-Connect-2.2.0-linux-aarch64.pacman) | نصب دستی |
| 🧩 **افزونه‌ی مرورگر** | [کروم، اج، بریو، اپرا](https://github.com/DataCraft-Team/DT-Connect/releases/download/v2.2.0/DT-Connect-Extension-chromium-2.2.0.zip) · [فایرفاکس](https://github.com/DataCraft-Team/DT-Connect/releases/download/v2.2.0/DT-Connect-Extension-firefox-2.2.0.zip) | [راهنمای نصب](#extension) |
| 📱 **آیفون و آیپد** | — | فعلاً نسخه‌ی iOS نداریم: لینک اشتراک را در **Streisand** یا **Happ** وارد کنید. |

**مک من کدام است؟** در منوی Apple گزینه‌ی **About This Mac** را بزنید: اگر جلوی Chip نوشته Apple M1 (یا M2، M3 و…)، فایل arm64 را بگیرید؛ اگر جلوی Processor نوشته Intel، فایل x64 را.

همه‌ی نسخه‌های قبلی در [صفحه‌ی Releases](https://github.com/DataCraft-Team/DT-Connect/releases) هستند.

<a id="install"></a>
## 🛠 نصب

**لینوکس و مک، با یک دستور:** ترمینال را باز کنید (در مک با Spotlight: کلید Command و Space، بعد بنویسید Terminal)، این دستور را بچسبانید و Enter بزنید:

</div>

```bash
curl -fsSL https://github.com/DataCraft-Team/DT-Connect/releases/latest/download/install.sh | bash
```

<div dir="rtl">

سیستم شما، نسخه‌اش و پردازنده‌اش را تشخیص می‌دهد، فایل درست را دانلود و با نسخه‌ی اصلی مقایسه می‌کند، پیش‌نیازها را نصب می‌کند و آخر کار سرویس برنامه را امتحان می‌کند. رمز سیستم را می‌پرسد (هنگام تایپ چیزی نشان داده نمی‌شود). روی مک هشدار فایل ناشناس هم نمی‌آید. برای به‌روزرسانی همین دستور را دوباره بزنید.

**ویندوز:** فایل را اجرا کنید. اگر ویندوز پیام «Windows protected your PC» داد، روی **More info** و بعد **Run anyway** بزنید (فقط بار اول).

**اندروید:** فایل APK را باز کنید و اجازه‌ی نصب از این منبع را یک بار بدهید. اگر Play Protect هشدار داد، اول **More details** و بعد **Install anyway** را بزنید.

**مک با فایل pkg:** اگر فایل را با مرورگر دانلود کردید و macOS پیام **Apple could not verify** داد، روی **Done** بزنید. بعد **System Settings** و بخش **Privacy & Security** را باز کنید، پایین صفحه دکمه‌ی **Open Anyway** را بزنید و رمز مک را وارد کنید. حالا فایل pkg را دوباره باز کنید.

**گزینه‌های دیگر آن دستور و نصب دستی:**

</div>

```bash
# Only say what was found on this computer and what would be done
curl -fsSL https://github.com/DataCraft-Team/DT-Connect/releases/latest/download/install.sh | bash -s -- --check
# Remove DT Connect
curl -fsSL https://github.com/DataCraft-Team/DT-Connect/releases/latest/download/install.sh | bash -s -- --uninstall

# By hand. Ubuntu / Debian / Mint
sudo apt install ./DT-Connect-2.2.0-linux-amd64.deb
# Fedora   (RHEL, Rocky, AlmaLinux: sudo dnf install epel-release first)
sudo dnf install ./DT-Connect-2.2.0-linux-x86_64.rpm
# openSUSE
sudo zypper install --allow-unsigned-rpm ./DT-Connect-2.2.0-linux-x86_64.rpm
# Arch / Manjaro
sudo pacman -U ./DT-Connect-2.2.0-linux-x64.pacman
# macOS, for the OpenVPN protocol only (the command above does it when Homebrew is there)
brew install openvpn
```

<div dir="rtl">

<a id="protection"></a>
## 🛡 محافظت

- **کیل‌سوییچ:** وقتی یک بار وصل شدید، تا وقتی خودتان قطع نکنید هیچ چیزی بدون VPN از دستگاه بیرون نمی‌رود، مگر آنچه خودتان در تنظیمات مستقیم گذاشته‌اید (سایت‌های ایرانی، برنامه‌های بدون VPN و شبکه‌ی خانگی). اگر اتصال قطع شود اینترنت بسته می‌ماند و برنامه بی‌وقفه تلاش می‌کند دوباره وصل شود. دکمه‌ی توقف، اینترنت معمولی را برمی‌گرداند.
- **جلوگیری از نشت:** آدرس واقعی، نام سایت‌ها و IPv6 از کنار VPN رد نمی‌شوند و تماس‌های تحت وب (WebRTC) در مرورگرها آدرس شما را لو نمی‌دهند. «تست نشت» داخل اپ همین‌ها را روی دستگاه خودتان می‌سنجد.
- **قفل برنامه و سایت:** برنامه‌ها و سایت‌هایی که انتخاب می‌کنید فقط با VPN کار می‌کنند. آدرس‌های وابسته به هر سایت هم با آن قفل می‌شوند.
- **سایت‌های خطرناک:** تا وقتی وصل هستید، سایت‌های شناخته‌شده‌ی بدافزار و فیشینگ در هیچ برنامه‌ای باز نمی‌شوند.

**اینترنت بسته مانده و برنامه باز نیست؟** یعنی کامپیوتر وسط اتصال خاموش شده یا برنامه ناگهان بسته شده است. برنامه را باز کنید، یا کامپیوتر را دوباره راه‌اندازی کنید؛ در ویندوز حتماً با گزینه‌ی **Restart**، چون **Shut down** همیشه کافی نیست.

<a id="extension"></a>
## 🧩 افزونه‌ی مرورگر

افزونه دو جور وصل می‌شود و بالای آن یکی را انتخاب می‌کنید:

- **فقط مرورگر:** بدون نصب اپ. با لینک اشتراک وارد شوید و دکمه‌ی اتصال را بزنید؛ فقط همین مرورگر از VPN رد می‌شود و بقیه‌ی کامپیوتر تغییری نمی‌کند. اگر اتصال قطع شود، مرورگر تا وصل شدن دوباره چیزی را بدون VPN باز نمی‌کند.
- **کل کامپیوتر:** اپ دی‌تی کانکت را که روی همان کامپیوتر نصب است از داخل مرورگر وصل و قطع کنید و لوکیشن عوض کنید.

محافظت‌های خود افزونه همیشه کار می‌کنند: جلوگیری از لو رفتن آدرس با WebRTC، بستن سایت‌های مخرب و ردیاب‌ها، و قفل سایت.

**کروم، اج، بریو، اپرا، ویوالدی:** افزونه هنوز در فروشگاه‌ها نیست و دستی نصب می‌شود:

1. [فایل افزونه](https://github.com/DataCraft-Team/DT-Connect/releases/download/v2.2.0/DT-Connect-Extension-chromium-2.2.0.zip) را دانلود و در پوشه‌ای باز کنید که پاکش نمی‌کنید.
2. در نوار آدرس بنویسید `chrome://extensions` (در اج `edge://extensions`) و **Developer mode** را روشن کنید.
3. دکمه‌ی **Load unpacked** را بزنید و همان پوشه را انتخاب کنید.

**فایرفاکس:** فایرفاکس معمولی فقط افزونه‌ای را برای همیشه نصب می‌کند که موزیلا امضا کرده باشد، و نسخه‌ی امضاشده هنوز آماده نیست. تا آن موقع فقط موقت نصب می‌شود و با بستن فایرفاکس از بین می‌رود: در نوار آدرس بنویسید `about:debugging#/runtime/this-firefox`، دکمه‌ی **Load Temporary Add-on** را بزنید و [فایل فایرفاکس](https://github.com/DataCraft-Team/DT-Connect/releases/download/v2.2.0/DT-Connect-Extension-firefox-2.2.0.zip) را انتخاب کنید.

**برای «کل کامپیوتر»:** اپ را باز نگه دارید و در افزونه دکمه‌ی اتصال به اپ را بزنید. یک عدد شش رقمی در هر دو جا دیده می‌شود؛ اگر یکی بودند در اپ اجازه بدهید.


<p align="center">
<img src="screenshots/extension/01-connect.png" alt="connect" width="400">
<img src="screenshots/extension/02-only-with-vpn.png" alt="only with vpn" width="400">
<img src="screenshots/extension/03-site-lock.png" alt="site lock" width="400">
<img src="screenshots/extension/04-leak-protection.png" alt="leak protection" width="400">
</p>
<p align="center">
<img src="screenshots/extension/05-dangerous-sites.png" alt="dangerous sites" width="400">
</p>

## 🔑 ورود

پیام تحویل سرویس در ربات [@DataCraftBot](https://t.me/DataCraftBot) یک **کد QR ورود** و یک **لینک ورود** دارد.

- **اندروید:** در صفحه‌ی اول «اسکن کد QR ورود» را بزنید. اگر QR روی همین گوشی است، «انتخاب عکس QR» و عکس را از گالری انتخاب کنید. یا روی لینک ورود بزنید.
- **ویندوز، مک، لینوکس:** روی لینک ورود کلیک کنید تا اپ باز شود و وارد شوید، یا فقط لینک اشتراک را در کادر لینک بچسبانید.

هر پلنی که خریده‌اید با همان اکانت در اپ کار می‌کند. هر دستگاه یکی از جاهای «تعداد دستگاه» اشتراک شما را می‌گیرد.


## 📸 تصاویر اندروید

<p align="center">
<img src="screenshots/android/01-welcome.png" alt="welcome" width="190">
<img src="screenshots/android/02-home.png" alt="home" width="190">
<img src="screenshots/android/03-connected.png" alt="connected" width="190">
<img src="screenshots/android/04-live-panel.png" alt="live panel" width="190">
</p>
<p align="center">
<img src="screenshots/android/05-locations.png" alt="locations" width="190">
<img src="screenshots/android/06-protection.png" alt="protection" width="190">
<img src="screenshots/android/07-held.png" alt="held" width="190">
<img src="screenshots/android/08-account.png" alt="account" width="190">
</p>


## 🖥 تصاویر ویندوز، مک و لینوکس

<p align="center">
<img src="screenshots/desktop/01-home.jpg" alt="home" width="400">
<img src="screenshots/desktop/02-live-panel.jpg" alt="live panel" width="400">
<img src="screenshots/desktop/03-english-light.jpg" alt="english light" width="400">
<img src="screenshots/desktop/04-network-check.jpg" alt="network check" width="400">
</p>
<p align="center">
<img src="screenshots/desktop/05-held.jpg" alt="held" width="400">
<img src="screenshots/desktop/06-leak-test.jpg" alt="leak test" width="400">
<img src="screenshots/desktop/07-threat-protection.jpg" alt="threat protection" width="400">
<img src="screenshots/desktop/08-site-lock.jpg" alt="site lock" width="400">
</p>
<p align="center">
<img src="screenshots/desktop/09-browser-extension.jpg" alt="browser extension" width="400">
</p>

## ✅ دانلود امن

- فقط از **همین صفحه** یا لینکی که ربات می‌فرستد دانلود کنید. فایلی که کسی در گروه یا کانال دیگری فرستاده ممکن است دستکاری شده باشد.
- کنار هر نسخه فایل [SHA256SUMS.txt](https://github.com/DataCraft-Team/DT-Connect/releases/download/v2.2.0/SHA256SUMS.txt) هست. عددی که دستور زیر برای فایل شما می‌دهد باید با عدد همان فایل در SHA256SUMS.txt یکی باشد.
- آدرس هیچ سروری داخل خود اپ نیست: سرورها، پروتکل‌ها و اطلاعیه‌ها فقط با لینک اشتراک خودتان می‌آیند.

</div>

```powershell
# Windows (PowerShell)
Get-FileHash .\DT-Connect-Setup-2.2.0.exe -Algorithm SHA256
```

```bash
# Linux
sha256sum DT-Connect-2.2.0-linux-amd64.deb
# macOS
shasum -a 256 DT-Connect-2.2.0-mac-arm64.pkg
```

<div dir="rtl">

## 🔒 حریم خصوصی

اپ برای ورود فقط نام کاربری، شناسه‌ی دستگاه، نام و نسخه‌ی سیستم عامل و نسخه‌ی اپ را می‌فرستد تا سقف دستگاه‌های اشتراک رعایت شود. گزارش خطا (لاگ) فقط وقتی فرستاده می‌شود که خودتان «گزارش مشکل» را بزنید، و رمزها، کلیدها و لینک‌ها پیش از ارسال از آن حذف می‌شوند. نتیجه‌ی اتصال‌ها (پروتکل، لوکیشن، نوع شبکه، زمان و خطا، بدون اکانت و مشخصات دستگاه) فقط وقتی فرستاده می‌شود که سرویس آن را جمع کند و خودتان در اپ موافقت کنید، و هر وقت بخواهید در تنظیمات خاموش می‌شود. اپ برای خبر دادن از نسخه‌ی جدید، همین صفحه‌ی دانلود را در GitHub نگاه می‌کند. تست نشت یک صفحه‌ی عمومی Cloudflare را باز می‌کند تا آدرس شما را ببیند، و افزونه فهرست سایت‌های مخرب را از فهرست‌های عمومی می‌گیرد؛ هیچ‌کدام چیزی درباره‌ی شما به ما نمی‌فرستند.

## 💬 پشتیبانی

از داخل ربات [@DataCraftBot](https://t.me/DataCraftBot) یا از «تماس با پشتیبانی» در خود اپ.

</div>

---

### English

DT Connect is DataCraft's VPN app for Windows, Android, macOS and Linux, with an extension for browsers. Sign in with your subscription link alone, or scan the sign-in QR code from [@DataCraftBot](https://t.me/DataCraftBot).

**Linux and macOS, one command.** It finds out which system and processor this is, downloads the right package, checks it against the release's checksums, installs it with what it needs, and checks that the app's service runs. The same command updates.

```bash
curl -fsSL https://github.com/DataCraft-Team/DT-Connect/releases/latest/download/install.sh | bash
```

After `bash -s --` it also takes `--check` (only say what was found), `--uninstall`, `--version X.Y.Z`, `--yes` and `--lang en`.

| System | Download |
| --- | --- |
| Windows 11, Windows 10 version 1809 or later (64-bit Intel or AMD) | [DT-Connect-Setup-2.2.0.exe](https://github.com/DataCraft-Team/DT-Connect/releases/download/v2.2.0/DT-Connect-Setup-2.2.0.exe) |
| Android 5.0+ | [DT-Connect.apk](https://github.com/DataCraft-Team/DT-Connect/releases/download/v2.2.0/DT-Connect-2.2.0-android-universal.apk) (one file for every phone and tablet) |
| macOS 13+ | the command above, or [Apple silicon](https://github.com/DataCraft-Team/DT-Connect/releases/download/v2.2.0/DT-Connect-2.2.0-mac-arm64.pkg) · [Intel](https://github.com/DataCraft-Team/DT-Connect/releases/download/v2.2.0/DT-Connect-2.2.0-mac-x64.pkg) |
| Debian / Ubuntu | [amd64](https://github.com/DataCraft-Team/DT-Connect/releases/download/v2.2.0/DT-Connect-2.2.0-linux-amd64.deb) · [arm64](https://github.com/DataCraft-Team/DT-Connect/releases/download/v2.2.0/DT-Connect-2.2.0-linux-arm64.deb) |
| Fedora / RHEL / openSUSE | [x86_64](https://github.com/DataCraft-Team/DT-Connect/releases/download/v2.2.0/DT-Connect-2.2.0-linux-x86_64.rpm) · [aarch64](https://github.com/DataCraft-Team/DT-Connect/releases/download/v2.2.0/DT-Connect-2.2.0-linux-aarch64.rpm) |
| Arch / Manjaro | [x64](https://github.com/DataCraft-Team/DT-Connect/releases/download/v2.2.0/DT-Connect-2.2.0-linux-x64.pacman) · [aarch64](https://github.com/DataCraft-Team/DT-Connect/releases/download/v2.2.0/DT-Connect-2.2.0-linux-aarch64.pacman) |
| Browser extension | [Chrome, Edge, Brave, Opera, Vivaldi](https://github.com/DataCraft-Team/DT-Connect/releases/download/v2.2.0/DT-Connect-Extension-chromium-2.2.0.zip) · [Firefox](https://github.com/DataCraft-Team/DT-Connect/releases/download/v2.2.0/DT-Connect-Extension-firefox-2.2.0.zip) |
| iPhone / iPad | Not available: use your subscription link in Streisand or Happ. |

**Protection.** Once you have connected, the kill switch lets nothing leave the device without the VPN until you disconnect, except what you set to go directly yourself (Iranian sites, apps without VPN, the local network): when a connection drops, the internet stays closed while the app keeps trying to connect. Leak protection keeps your address, the names of the sites you open, IPv6 and WebRTC inside the VPN, and a leak test in the app checks it on your own device. Apps and sites you lock work only with the VPN. Known malware and phishing sites do not open while connected.

If the computer was switched off while the internet was held and the app is not open, open DT Connect or restart the computer; in Windows with **Restart**, since **Shut down** is not always enough.

**Browser extension.** It connects in one of two ways. **This browser**: sign in with your subscription link and connect, without the app; only the browser goes through the VPN, and it opens nothing without it when the connection drops. **Whole computer**: it drives the DT Connect app on the same computer. Its own protections work either way: no address given away through WebRTC, malicious sites and trackers blocked, sites that open only with the VPN. It is not in the stores yet:

- *Chrome, Edge, Brave, Opera, Vivaldi*: unzip it into a folder you keep, open `chrome://extensions`, turn on **Developer mode**, press **Load unpacked** and choose the folder.
- *Firefox*: a normal Firefox keeps only extensions signed by Mozilla, and a signed one is not available yet. Until then it can be loaded for one session: `about:debugging#/runtime/this-firefox`, **Load Temporary Add-on**, and the zip file.

For **Whole computer**, with the app open, press connect in the extension, and allow it in the app when both show the same six digits.

Checksums: [SHA256SUMS.txt](https://github.com/DataCraft-Team/DT-Connect/releases/download/v2.2.0/SHA256SUMS.txt) · Older versions: [Releases](https://github.com/DataCraft-Team/DT-Connect/releases) · Open-source components: [THIRD-PARTY.md](THIRD-PARTY.md)

<p align="center"><sub>© DataCraft</sub></p>
