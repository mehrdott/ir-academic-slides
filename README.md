<div align="center">

# ir-academic-slides

**Standardized AI Skill for Iranian University Presentations (PPTX & PDF)**

[![Language: English](https://img.shields.io/badge/Language-English-000000?style=flat-square&logo=github)](#english)
[![زبان: فارسی](https://img.shields.io/badge/زبان-فارسی-1f6feb?style=flat-square)](#فارسی)
[![Format](https://img.shields.io/badge/Output-.pptx%20%7C%20.pdf-444444?style=flat-square)](#)
[![Style](https://img.shields.io/badge/Style-Academic%20Minimal-lightgrey?style=flat-square)](#)

</div>

---

## <a id="english"></a>🇬🇧 English

**`ir-academic-slides`** is a strict AI agent skill that converts scientific papers, theses, and seminar notes into clean, defense-ready **PowerPoint (`.pptx`)** and **landscape PDF (`.pdf`)** decks following **Iranian university standards**.

### Quick Overview

| Feature | Standard |
| :--- | :--- |
| **Theme** | Pure white background (`#FFFFFF`) & pure black text (`#000000`) |
| **Direction** | `RTL` for Persian (with BiDi & `-2 pt` English balance) · `LTR` for English-only |
| **Fonts** | `B Titr` (titles), `B Nazanin` (body), `Times New Roman` (English / formulas) |
| **Structure** | Cover → ToC → Intro → Background → Problem → Method → Results → Conclusion → References |
| **Visuals** | Original PDF figures or transparent PNGs (Python) · Inline SVG/HTML diagrams (Web) |
| **Export Safety** | No raw `<` / `>` in table cells to prevent empty tables on PPTX/PDF export |

### Usage

1. Add the skill file (`ir-academic-slides` / `SKILL.md`) to your AI assistant (Claude Code, Cursor, Gemini, etc.).
2. Upload your paper (PDF or text) and prompt:
   > *"Create a presentation from this paper using `ir-academic-slides`."*
3. Specify language (`Persian RTL` or `English LTR`) and format (`.pptx` or `.pdf`) if needed.

---

<div dir="rtl" align="right">

## <a id="فارسی"></a>🇮🇷 فارسی

<details open>
<summary><strong>برای جمع‌کردن یا بازکردن توضیحات فارسی کلیک کنید</strong></summary>

<br>

**`ir-academic-slides`** یک اسکیل (Skill) دقیق و استاندارد برای ابزارهای هوش مصنوعی است که مقالات، پایان‌نامه‌ها و سمینارها را به اسلایدهای **پاورپوینت (`.pptx`)** و **PDF افقی** منطبق بر **استانداردهای دانشگاه‌های ایران** تبدیل می‌کند.

### ویژگی‌های اصلی در یک نگاه

| بخش | استاندارد |
| :--- | :--- |
| **ظاهر** | پس‌زمینه کاملاً سفید (`#FFFFFF`) و متن مشکی (`#000000`) بدون رنگ‌های تزئینی |
| **جهت متن** | `RTL` برای ارائه‌های فارسی (با رعایت BiDi و کوچک‌تر کردن `2 pt` انگلیسی) · `LTR` برای ارائه‌های تمام‌انگلیسی |
| **فونت‌ها** | `B Titr` (تیترها)، `B Nazanin` (بدنه)، `Times New Roman` (انگلیسی و فرمول‌ها) |
| **ساختار** | کاور ← فهرست ← مقدمه ← پیشینه ← مسئله ← پیاده‌سازی ← آزمایشات ← نتیجه‌گیری ← منابع |
| **تصاویر** | استخراج تصاویر اصلی مقاله یا نمودار شفاف (در پایتون) · رسم دیاگرام برداری HTML/SVG (در وب) |
| **امنیت اکسپورت** | عدم استفاده از `<` و `>` خام در جدول‌ها تا در خروجی PPTX/PDF خالی نشوند |

### نحوه استفاده

1. فایل اسکیل را به ابزار هوش مصنوعی خود (مثل Claude Code، Cursor یا Gemini) اضافه کنید.
2. فایل مقاله یا متن خود را بدهید و بنویسید:
   > *«این مقاله را با توجه به اسکیل `ir-academic-slides` به اسلاید تبدیل کن.»*
3. در صورت نیاز می‌توانید زبان (`فارسی RTL` یا `انگلیسی LTR`) و فرمت خروجی (`.pptx` یا `.pdf`) را مشخص کنید.

</details>

</div>

---

<p align="center">
  Built for Iranian university students &amp; researchers 🎓
</p>