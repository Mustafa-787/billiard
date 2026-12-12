<div align="center">

<img src="icons/icon-192.png" width="110" alt="Billiard logo">

# بیلیارد | Billiard

**بازی بیلیارد ۱۰ توپ، تک‌نفره و دو نفره — بدون هیچ وابستگی**
**A 10-ball pool game, single and two-player — zero dependencies**

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
![Version](https://img.shields.io/badge/version-1.2.2-blue)
![HTML5 Canvas](https://img.shields.io/badge/HTML5-Canvas-orange)
![No dependencies](https://img.shields.io/badge/dependencies-none-blue)

Created by **MOSTAFA AZIZI**

</div>

---

## فارسی

### ویژگی‌ها
- **حالت دو نفره** روی یک دستگاه با قوانین بیلیارد ده‌توپ (نوبت، خطا، توپ در دست)
- فیزیک واقعی: برخورد توپ‌ها، بازتاب از کوشن، اصطکاک و چرخش توپ
- راهنمای هدف‌گیری: مسیر توپ سفید، نقطه‌ی برخورد، مسیر توپ هدف و انحراف توپ سفید
- جیبی که توپ هدف به آن می‌رود سبز می‌شود
- امتیازدهی و **کمبو** (چند توپ در یک ضربه)
- دکمه‌ی برگشت ضربه، ثبت رکورد و سیستم ستاره‌دادن
- جلوه‌های صوتی (با Web Audio، بدون فایل صوتی)
- رابط فارسی راست‌به‌چپ، سازگار با موبایل و لمسی
- رندر روان: اسپرایت‌های کش‌شده، درون‌یابی حرکت، نرم‌سازی نشانگر
- **PWA**: قابل نصب روی گوشی و کامپیوتر، کارکرد آفلاین، آیکون اختصاصی برای همه‌ی دستگاه‌ها
- **نمایش خودکار**: روی موبایل عمودی میز تمام‌صفحه می‌شود؛ افقی و دسکتاپ هم خودکار تنظیم می‌شود

### اجرا
فایل `index.html` را در مرورگر باز کنید. نیازی به نصب یا سرور نیست.

### حالت دو نفره
با دکمه‌ی **🎮 حالت** (یا کلید `T`) «دو نفره» را انتخاب کن و نام بازیکن‌ها را بنویس. قوانین (ده‌توپ):
1. هر ضربه باید اول به **کم‌شماره‌ترین توپ** روی میز بخورد.
2. توپ را قانونی جیب کنی، **دوباره می‌زنی**؛ وگرنه نوبت حریف است.
3. بعد از برخورد، یا باید توپی جیب شود یا یک توپ به دیواره بخورد.
4. **خطا** (جیب‌شدن توپ سفید، برخورد اول اشتباه، نخوردن به توپ یا دیواره): حریف توپ سفید را هرجای میز می‌گذارد.
5. جیب‌کردن **توپ ۱۰** در ضربه‌ی قانونی = برد. در ضربه‌ی خطا، توپ ۱۰ سر جایش برمی‌گردد.
6. برنده، دست بعد را شروع می‌کند.

### نحوه‌ی بازی (تک‌نفره)
1. روی توپ سفید بزنید و **به سمت عقب** بکشید (مثل کشیدن چوب).
2. هرچه بیشتر بکشید، ضربه قوی‌تر است.
3. رها کنید تا ضربه زده شود.
4. همه‌ی ۱۰ توپ را با کمترین ضربه جیب کنید.

اگر توپ سفید جیب شود ۵ امتیاز کم می‌شود و باید دوباره آن را روی میز بگذارید.

### کلیدها
| کلید | عملکرد |
|------|--------|
| `R` | شروع دوباره |
| `T` | انتخاب حالت (تک‌نفره / دو نفره) |
| `U` | برگشت ضربه |
| `G` | تغییر حالت راهنما (خاموش / کوتاه / کامل) |
| `M` | قطع و وصل صدا |

کلیدها روی کیبورد فارسی هم کار می‌کنند.

### نصب به‌عنوان اپ (PWA)
بازی را از آدرس GitHub Pages باز کنید؛ در اندروید/کروم «Install app» یا «Add to Home screen» و در آیفون (Safari) Share ← «Add to Home Screen».

### انتشار روی GitHub Pages
1. مخزن را روی GitHub بسازید و فایل‌ها را روی شاخه‌ی `main` push کنید.
2. در **Settings → Pages** گزینه‌ی **Source** را روی **GitHub Actions** بگذارید.
3. بعد از هر push، بازی خودکار منتشر می‌شود.

---

## English

### Features
- **Two-player mode** on one device with 10-ball rules (turns, fouls, ball-in-hand)
- Realistic physics: ball collisions, cushion bounces, friction and ball spin
- Aiming guide: cue path, contact point, object-ball path and cue-ball deflection
- The pocket the target ball is heading to glows green
- Scoring with **combos** (multiple balls in one shot)
- Undo, best-score tracking and a 3-star rating
- Procedural sound effects (Web Audio — no audio files)
- RTL Persian UI, mobile and touch friendly
- Smooth rendering: cached ball sprites, motion interpolation, aim smoothing
- **PWA**: installable on phone and desktop, works offline, dedicated icons for every device
- **Auto layout**: portrait phones get a full-screen vertical table; landscape and desktop adapt automatically

### Run
Just open `index.html` in a browser. No build step, no server.

### Two-player mode
Tap **🎮 Mode** (or press `T`), choose "Two players" and enter the names. Rules (10-ball):
1. Every shot must first hit the **lowest-numbered ball** on the table.
2. Legally pocket a ball and you **shoot again**; otherwise it's your opponent's turn.
3. After contact, a ball must be pocketed or any ball must hit a cushion.
4. **Foul** (scratch, wrong first contact, no contact, no cushion): the opponent places the cue ball anywhere.
5. Legally pocketing the **10-ball** wins. If it drops on a foul, it is re-spotted.
6. The winner breaks the next rack.

### How to play (single player)
1. Press on the table and drag **backwards** from the cue ball, like pulling a cue.
2. The farther you drag, the stronger the shot.
3. Release to shoot.
4. Pocket all 10 balls using as few shots as possible.

Pocketing the cue ball costs 5 points and you place it again.

### Controls
| Key | Action |
|-----|--------|
| `R` | Restart |
| `T` | Choose mode (single / two players) |
| `U` | Undo shot |
| `G` | Cycle guide mode (off / short / full) |
| `M` | Toggle sound |

### Install as an app (PWA)
Open the GitHub Pages URL; on Android/Chrome use "Install app", on iPhone (Safari) use Share → "Add to Home Screen".

### Deploy to GitHub Pages
1. Create a repository and push these files to the `main` branch.
2. Go to **Settings → Pages** and set **Source** to **GitHub Actions**.
3. Every push to `main` deploys the game automatically.

---

## Project structure

```
.
├── index.html                  # the whole game (HTML + CSS + JS)
├── manifest.json               # PWA manifest
├── sw.js                       # service worker (offline)
├── favicon.ico
├── icons/                      # logo + PWA icons (any / maskable / monochrome / apple)
├── screenshots/                # install-dialog screenshots
├── README.md
├── CHANGELOG.md                # version history (SemVer)
├── LICENSE                     # MIT — © MOSTAFA AZIZI
├── .gitignore
├── .gitattributes
└── .github/workflows/pages.yml # GitHub Pages deployment
```

## License

[MIT](LICENSE) © 2026 **MOSTAFA AZIZI**

## Versioning

Semantic Versioning — see [CHANGELOG.md](CHANGELOG.md). Current version: **1.2.2**.
