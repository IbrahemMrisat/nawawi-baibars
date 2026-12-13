# Nawawi–Baybars Correspondence: A Source-Verified Archive

*English summary first; Arabic details below. · الملخص بالإنجليزية أولاً، والتفاصيل بالعربية في الأسفل.*

A small Arabic web archive of the letters between Imam Muhyi al-Din al-Nawawi and Sultan al-Zahir Baybars. Every quote links to its original source, and original text is always visually separated from analysis.

**Live demo:** [nawawi-baibars.listenonroads.com](https://nawawi-baibars.listenonroads.com/)

**Status:** complete as a first version (4 letters, 12+ quotes, 3 sources).

---

## Screenshots

### Overview
<div align="center">
  <img src="docs/screenshots/overview.png" alt="Overview tab" width="800">
</div>

The landing tab: a short introduction to the project, key figures (4 letters, 3 verified sources, 12+ original texts), an academic note that every quote comes from a verified source, and the historical context of the period.

### Sources
<div align="center">
  <img src="docs/screenshots/sources.png" alt="Sources tab" width="800">
</div>

The three references used in the archive, each with its author, a short description, and buttons to open the source page or preview it, so readers can check every quote themselves.

### Letter 1: Advice on justice among the subjects (658 AH)
<div align="center">
  <img src="docs/screenshots/letter-1.png" alt="Letter 1" width="800">
</div>

Written when al-Nawawi learned that the people of the Levant were suffering from drought and high prices. The card shows the occasion, the full letter text (expandable), the key quote with its source, and the lessons drawn from it.

### Letter 2: Against seizing the subjects' property (659 AH)
<div align="center">
  <img src="docs/screenshots/letter-2.png" alt="Letter 2" width="800">
</div>

After the war with the Tatars, the Sultan ordered privately held lands to be taken as state property. Al-Nawawi's firm reply is shown with two quotes: his main position and the legal rule he relied on.

### Letter 3: Defending the rights of jurists and scholars (659–660 AH)
<div align="center">
  <img src="docs/screenshots/letter-3.png" alt="Letter 3" width="800">
</div>

A response to a decree that restricted jurists from moving between schools and cut into their livelihoods. The quotes highlight al-Nawawi's case for honoring scholars and the hadith he cited from Sahih al-Bukhari.

### Letter 4: Reply to Ibn al-Najjar (660 AH)
<div align="center">
  <img src="docs/screenshots/letter-4.png" alt="Letter 4" width="800">
</div>

Addressed to a man who tried to introduce practices against the consensus of Muslims, such as seizing orchards. The quotes show the sharpness of al-Nawawi's defense of the truth and his appeal to scholarly consensus.

---

## The problem

Quotes from this famous exchange circulate widely, often without a source and sometimes altered. Readers have no easy way to tell the original words from later commentary.

## How I approached it

1. **One rule:** no quote without a source. Each quote records exactly where it comes from.
2. **Separate fact from interpretation:** the original text and the analysis are shown differently, so readers always know which is which.
3. **Structured data:** quotes, letters, sources and topics live in one JSON file (`quotes-database.json`), not scattered through the page.
4. **Easy to maintain:** a non-technical researcher can add a source from the page itself, without editing code.
5. **Respect copyright:** sources are linked, not re-published.

## What's inside

- **Overview:** the historical context
- **Letters:** the 4 documented letters, with direct quotes and analysis
- **Sources:** the references, with links
- **Add a source:** a simple form for maintainers

## Tech

Plain HTML, CSS and JavaScript · data in `quotes-database.json` · saves additions in the browser (no server)

```
index.html             The archive (open in any browser)
quotes-database.json   Letters, quotes, sources, topics
docs/screenshots/      Screenshots used in this README
archive/               Earlier version (v1)
```

---

## بالعربية

### نظرة عامة
أرشيف رقمي لتوثيق مراسلات الإمام محيي الدين النووي مع الملك الظاهر بيبرس، مع التركيز على **النصوص الأصلية المباشرة** بدلاً من الاقتباسات غير المنسوبة.

### المميزات
- كل اقتباس له مصدر محدد بدقة، مع إمكانية التحقق منه
- تمييز واضح بين النص الأصلي والتحليل
- قاعدة بيانات منظمة للاقتباسات (`quotes-database.json`)
- واجهة بسيطة لإضافة مصادر جديدة دون برمجة
- تصميم متجاوب يعمل على جميع الأجهزة

### الاستخدام
1. افتح `index.html` بأي متصفح.
2. تنقّل بين التبويبات: **نظرة عامة**، **المراسلات**، **المصادر**، **إضافة مصدر**.
3. لإضافة مصدر: افتح تبويب «إضافة مصدر»، واملأ الاسم والمؤلف والوصف ورابط المصدر، ثم اضغط «إضافة المصدر».

### المصادر والمراجع

1. [شرح صحيح مسلم – أبو الأشبال حسن الزهيري آل مندوه المنصوري المصري](https://turath.io/book/37026).
2. [طبقات الشافعية الكبرى – تاج الدين عبد الوهاب بن علي السبكي الشافعي](https://arabic-books.amuslim.org/التاريخ/Web/6739/001.htm) – ترجمة الإمام النووي.
3. [الكُنَّاشَة البَيْبَرْسِيَّة: فوائد من مراسلات الحافظ النووي مع السلطان الظاهر بيبرس – الباحث المهندس منتصر بن عبد الفتاح بن ظاهر بيبرس](https://www.islamancient.com/فوائد-من-مراسلات-الحافظ-النووي-مع-السل/).

## License

All rights reserved. Contact the author before reuse.
