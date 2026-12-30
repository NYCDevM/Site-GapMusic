<div align="center" dir="rtl">

# 🎵 گپ‌موزیک (GapMusic)

### ربات موزیک تلگرام + پلیر مینی‌اپ با آرشیوی رو‌به‌رشد از بیش از ۱۴٬۰۰۰ آهنگ

جستجو کن، آنلاین گوش بده، علاقه‌مندی بساز و دانلود کن — مستقیم داخل تلگرام یا از پلیر وب.

[![دموی زنده](https://img.shields.io/badge/🌐_پلیر_زنده-gapmusic.mohammadcore.ir-7c3aed?style=for-the-badge)](https://gapmusic.mohammadcore.ir)
[![ربات تلگرام](https://img.shields.io/badge/🤖_ربات_تلگرام-@spotigap__bot-229ED9?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/spotigap_bot)
[![اپ اندروید](https://img.shields.io/badge/📱_اپ_اندروید-NYC_Player-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://github.com/NYCDevM/NYC-Player)

**[English](README.md)** · [پلیر زنده](https://gapmusic.mohammadcore.ir) · [ربات تلگرام](https://t.me/spotigap_bot) · [NYC Player اندروید](https://github.com/NYCDevM/NYC-Player)

</div>

<div dir="rtl">

## ✨ گپ‌موزیک چیه؟

گپ‌موزیک یه پلتفرم کامل موزیکه که دور تلگرام ساخته شده:

- 🤖 **ربات تلگرام** — جستجو در آرشیو، جدیدترین و پربازدیدترین آهنگ‌ها، آهنگ شانسی، علاقه‌مندی‌ها و درخواست آهنگ، همه از داخل چت.
- 📱 **مینی‌اپ تلگرام / پلیر وب** — پلیری شیشه‌ای و موبایل‌محور با جستجو، علاقه‌مندی، کاور آهنگ و پخش آنلاین داخل مرورگر.
- 🗄️ **آرشیو اختصاصی** — بیش از ۱۴٬۰۰۰ آهنگ روی سرور شخصی که هر روز با ریلیزهای جدید بزرگ‌تر می‌شه.
- 🎧 **اپ اندروید همراه** — [NYC Player](https://github.com/NYCDevM/NYC-Player)، پلیر نیتیو با همون آرشیو.

## 🚀 امکانات

### ربات
- 🔎 جستجوی فوری در کل آرشیو (عنوان انگلیسی و فارسی)
- 🆕 لیست جدیدترین‌ها و 🏆 پربازدیدترین‌ها با صفحه‌بندی
- 🎲 آهنگ شانسی
- ❤️ علاقه‌مندی‌های شخصی
- 📩 درخواست آهنگی که هنوز تو آرشیو نیست
- ⬇️ دانلود هر آهنگ با یک کلیک
- 🛠️ پنل ادمین: آمار، خروجی دیتابیس و مدیریت آهنگ‌ها

### مینی‌اپ / پلیر وب
- 🎨 رابط شیشه‌ای مدرن، طراحی‌شده برای موبایل
- 🔍 جستجوی زنده با نتیجهٔ فوری
- ▶️ پخش آنلاین با پشتیبانی از جابه‌جایی در آهنگ (Range Request)
- ❤️ علاقه‌مندی همگام با حساب تلگرام
- 🖼️ کاور برای همهٔ آهنگ‌ها
- 🔐 ورود اختیاری با گوگل در نسخهٔ وب

### بک‌اند
- ⚡ یک سرویس Node.js واحد: API اکسپرس + ربات Telegraf در یک پروسه
- 🗄️ دیتابیس SQLite با نسخهٔ آینه‌ای JSON
- 🔁 پروکسی استریم با پشتیبانی HTTP Range
- 🐳 آمادهٔ داکر؛ روی هر هاستی که Node 18+ داشته باشه اجرا می‌شه

## 🛠️ تکنولوژی‌ها

| بخش | تکنولوژی |
|---|---|
| ران‌تایم | Node.js 18+ |
| سرور | Express 4 |
| فریم‌ورک ربات | Telegraf 4 |
| دیتابیس | SQLite + آینهٔ JSON |
| فرانت‌اند | HTML/CSS/JS خالص، بدون بیلد |
| دیپلوی | Docker / هر هاست Node |

## ⚙️ اجرا روی سیستم خودت

</div>

```bash
git clone https://github.com/NYCDevM/Site-GapMusic.git
cd Site-GapMusic
npm install
```

<div dir="rtl">

یک فایل `.env` بساز:

</div>

```env
BOT_TOKEN=your_telegram_bot_token
MINI_APP_URL=https://your-domain.example
PORT=8080
```

<div dir="rtl">

بعد اجرا کن:

</div>

```bash
npm start
# یا با داکر:
docker build -t gapmusic .
docker run -p 8080:8080 --env-file .env gapmusic
```

<div dir="rtl">

> ⚠️ **نکتهٔ امنیتی:** هیچ‌وقت توکن یا رمز واقعی رو کامیت نکن؛ توی `.env` یا مدیریت رمز هاست نگهش دار و هر توکنی که یه بار لو رفته رو عوض کن.

## 👤 سازنده

ساختهٔ **[محمد](https://github.com/NYCDevM)** — دانشجوی مهندسی کامپیوتر و توسعه‌دهندهٔ ربات‌های تلگرام.

- 🌐 پلیر زنده: [gapmusic.mohammadcore.ir](https://gapmusic.mohammadcore.ir)
- 🤖 ربات: [@spotigap_bot](https://t.me/spotigap_bot)
- 📱 اپ اندروید: [NYC Player](https://github.com/NYCDevM/NYC-Player)

---

<div align="center">

**GapMusic** — آرشیو موزیکت، داخل تلگرام 🎧

</div>

</div>
