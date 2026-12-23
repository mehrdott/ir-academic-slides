ir-academic-slides
​<p align="center">
<a href="#-english">🇬🇧 English</a>  |  <a href="#-فارسی">🇮🇷 فارسی</a>
</p>
​🇬🇧 English
​ir-academic-slides is a strict AI agent skill for generating presentation-ready academic PowerPoint (.pptx) and landscape slide PDF (.pdf) decks tailored to Iranian university standards.
​It enforces formal typography, minimal black-on-white aesthetics, mandatory visuals, and proper structure so you can turn papers, articles, theses, or seminar notes into defense-ready slides without messy formatting.
​✨ Key Features
​Strict Minimal Design: Pure white background (#FFFFFF) and pure black text (#000000) with zero decorative clutter or gradients.
​Smart Direction (RTL / LTR):
​Persian decks: Strict Right-to-Left (RTL) with proper BiDi ordering and -2 pt size compensation for inline English terms.
​English-only decks: Clean Left-to-Right (LTR) alignment.
​Authentic Typography:
​Persian Titles: B Titr (or bold B Nazanin fallback)
​Persian Body: B Nazanin
​English / Formulas / Citations: Times New Roman
​Mandatory Academic Structure:
​1. Cover Slide (invocation line, university header, title, presenter, supervisor)
​2. Table of Contents
​3. Introduction → Background → Problem → Implementation → Experiments → Conclusion
​4. References (dedicated slide)
​5. Optional Q&A + Formal Closing Slide
​Single-Topic Pacing: One focused idea per slide, top-aligned content, numbered continuation titles (e.g., مقدمه (۱), مقدمه (۲)), and no split tables or figures.
​Environment-Aware Visuals:
​Local Python / .pptx: Extracts original figures from source PDFs (e.g., PyMuPDF) or generates transparent PNG diagrams/charts.
​Web / HTML: Builds crisp inline HTML/CSS or SVG vector diagrams and bar charts (no broken placeholder URLs).
​Export-Safe Formatting: Avoids raw < / > characters inside table cells to prevent empty tables when exporting to .pptx or .pdf.
​🚀 How to Use
​1. Add the ir-academic-slides skill file (SKILL.md) to your AI tool (Claude Code, Cursor, Gemini, etc.).
​2. Provide your paper (PDF/text) and ask the model to generate your presentation using ir-academic-slides.
​3. Optionally specify if you want the deck in English (LTR) or Persian (RTL), and whether you need .pptx or .pdf.
​🇮🇷 فارسی
​<div dir="rtl" align="right">
​ir-academic-slides یک اسکیل (Skill) دقیق و استاندارد برای ساخت اسلایدهای دانشگاهی پاورپوینت (.pptx) و PDF افقی منطبق بر استانداردهای دانشگاه‌های ایران است.
​با استفاده از این اسکیل می‌توانید مقالات، پایان‌نامه‌ها، سمینارها و جزوات علمی را به اسلایدهای تمیز، رسمی و آماده ارائه (دفاع/کلاس) تبدیل کنید؛ بدون اینکه درگیر بهم‌ریختگی فونت، راست‌به‌چپ یا کمبود تصویر شوید.
​✨ ویژگی‌های کلیدی
​طراحی مینیمال و رسمی: پس‌زمینه کاملاً سفید (#FFFFFF) و متن کاملاً مشکی (#000000) بدون رنگ‌های تزئینی یا گرادیان.
​جهت‌دهی هوشمند (RTL / LTR):
​ارائه‌های فارسی: کاملاً راست‌به‌چپ (RTL) با رعایت چینش درست عبارات دوزبانه (BiDi) و کوچک‌تر کردن 2 pt برای کلمات انگلیسی در متن فارسی.
​ارائه‌های تمام‌انگلیسی: چپ‌به‌چپ (LTR) و چپ‌چین بدون نیاز به RTL.
​فونت‌های استاندارد دانشگاهی:
​تیترهای فارسی: B Titr (یا B Nazanin بولد به عنوان جایگزین)
​متن بدنه فارسی: B Nazanin
​کلمات انگلیسی، فرمول‌ها و منابع: Times New Roman
​ساختار الزامی و منظم:
​1. اسلاید عنوان (به نام خدا، مشخصات دانشگاه/درس، عنوان مقاله، ارائه‌دهنده و استاد)
​2. فهرست مطالب
​3. مقدمه ← پیشینه تحقیق ← مسئله پژوهش ← پیاده‌سازی ← آزمایشات ← نتیجه‌گیری
​4. اسلاید اختصاصی منابع
​5. اسلاید اختیاری پرسش و پاسخ + اسلاید تشکر
​صفحه‌بندی اصولی: یک موضوع در هر اسلاید، شروع محتوا و منابع از بالای اسلاید، شماره‌گذاری ادامه‌ی بخش‌ها (مثل مقدمه (۱)، مقدمه (۲)) و عدم شکستن جدول یا تصویر بین دو اسلاید.
​مدیریت هوشمند تصاویر:
​محیط لوکال / پایتون (.pptx): استخراج مستقیم تصاویر اصلی مقاله از PDF یا ساخت نمودارهای شفاف (PNG با پس‌زمینه transparent).
​محیط وب / HTML: رسم دیاگرام‌ها و نمودارهای برداری تمیز با HTML/CSS یا SVG (بدون استفاده از لینک‌های جایگزین یا جای عکس خالی).
​ایمن در زمان خروجی گرفتن (Export): عدم استفاده از علامت‌های خام < و > در سلول‌های جدول برای جلوگیری از خالی شدن جدول‌ها هنگام تبدیل به PPTX یا PDF.
​🚀 نحوه استفاده
​1. فایل اسکیل (SKILL.md یا فایل مارک‌داون) را به ابزار هوش مصنوعی خود (مثل Claude Code، Gemini و ...) اضافه کنید.
​2. فایل مقاله یا متن خود را بدهید و بخواهید با استفاده از اسکیل ir-academic-slides اسلایدها را بسازد.
​3. در صورت نیاز می‌توانید مشخص کنید که خروجی انگلیسی (LTR) باشد یا فارسی (RTL) و فرمت مورد نظرتان .pptx باشد یا .pdf.
​</div>
​<p align="center">
Made for Iranian university students & researchers 🎓
</p>