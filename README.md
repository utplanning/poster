# Event Poster Generator | سازنده پوستر رویدادها

A static, bilingual (Persian / English) poster maker for academic events — thesis defenses, proposal defenses, seminars — designed for the School of Urban Planning &amp; Architecture.
یک ابزار استاتیک و دوزبانه برای ساخت پوستر رویدادهای علمی (دفاع رساله، دفاع پروپوزال، سمینار) مناسب دانشکده‌های معماری و شهرسازی.

No build step, no server required — just open it in a browser.
بدون نیاز به بیلد یا سرور — کافی است فایل را در مرورگر باز کنید.

---

## ✨ Features | امکانات

- **Live form → live preview** — fill the form, see both poster layouts update instantly
  (فرم → پیش‌نمایش زنده برای هر دو قالب عمودی و افقی)
- **Two poster formats** — portrait 1080×1350 (LinkedIn/web) and landscape 1200×630 (feed banner)
  (دو قالب عمودی و افقی استاندارد لینکدین)
- **Dark / light themes** — original navy-gold design and a white-cyan-navy light theme, switchable with one button and remembered across sessions
  (دو تم تیره و روشن با یک دکمه، ذخیره در مرورگر)
- **Two-level headings** — title + optional subtitle, in Persian and English
  (سرعنوان و زیرعنوان اختیاری به فارسی و انگلیسی)
- **Event-type switcher** — Proposal / MSc Thesis / PhD Thesis / Final Defense / Seminar badges
  (تغییر خودکار نشان رویداد)
- **Optional blocks** — advisor(s), internal/external examiners, keywords, QR code, contact info
  (بخش‌های اختیاری: مشاوران، داوران، کلمات کلیدی، QR، تماس)
- **Save / load events** — browser storage + JSON export/import
  (ذخیره و بازیابی رویدادها + خروجی/ورودی JSON)
- **PNG export** — full-resolution 2× downloads for both formats
  (خروجی PNG با کیفیت بالا)
- **Correct Persian typography in exports** — handles RTL letter-joining and parenthesis mirroring in PNG output
  (رفع مشکلات چسبیدن حروف فارسی و پرانتزها در خروجی تصویر)

---

## 🚀 Quick Start | شروع سریع

### Option A — GitHub Pages (recommended)
Open the live page and start filling the form.
(صفحه زنده را باز کنید و فرم را پر کنید.)

### Option B — Run locally
```
git clone https://github.com/<username>/<repo>.git
cd <repo>
python -m http.server 8000
```
Then open `http://localhost:8000/poster-generator.html`.
سپس آدرس بالا را در مرورگر باز کنید.

> **Note | توجه:** PNG export needs the page to be served over `http(s)` (GitHub Pages or a local server). Opening the file directly with `file://` blocks the logo from being drawn to the canvas (browser security).
> خروجی PNG نیازمند اجرا روی http است؛ باز کردن مستقیم فایل (file://) به دلیل محدودیت امنیتی مرورگر لوگو را در تصویر خروجی قرار نمی‌دهد.

---

## 📁 Files | فایل‌ها

| File | Description |
|---|---|
| `poster-generator.html` | The generator app — form, live preview, themes, PNG export |
| `poster-template.html` | Portrait template (1080×1350) — click-to-edit, print to PDF |
| `poster-landscape-template.html` | Landscape template (1200×630) — click-to-edit, print to PDF |
| `ut-logo.png` | Logo shown in the poster header — replace with your own |

---

## 🎨 Customization | سفارشی‌سازی

**Colors / themes** — both palettes live at the top of each file's `<style>` block:
`[data-theme="light"]` currently uses a white + cyan + navy palette; edit the CSS variables to brand it to your institution.
(رنگ‌ها در بخش `[data-theme="light"]` قابل تغییرند.)

**Logo** — replace `ut-logo.png` with your institution's logo (square PNG works best).
(لوگوی `ut-logo.png` را با لوگوی خود جایگزین کنید.)

**Templates** — every text is click-to-edit; the ⚙️ panel switches event type and optional blocks; 🖨️ prints exact-size PDF.
(در قالب‌ها روی هر متن کلیک کنید؛ پنل ⚙️ بخش‌های اختیاری را مدیریت می‌کند.)

---

## 🌐 Deploying on GitHub Pages | انتشار روی GitHub Pages

1. Create a new repository on GitHub and push this project
2. Go to **Settings → Pages**
3. Under *Build and deployment*, choose **Deploy from a branch**, branch `main`, folder `/ (root)`
4. Your generator will be live at `https://<username>.github.io/<repo>/poster-generator.html`

---

## 📄 License | مجوز

Released under the [MIT License](LICENSE).
