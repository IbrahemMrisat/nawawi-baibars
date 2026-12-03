# Nawawi–Baybars Correspondence: A Source-Verified Archive

*English summary first; Arabic details below. · الملخص بالإنجليزية أولاً، والتفاصيل بالعربية في الأسفل.*

A small Arabic web archive of the letters between Imam Muhyi al-Din al-Nawawi and Sultan al-Zahir Baybars. Every quote links to its original source, and original text is always visually separated from analysis.

**Status:** complete as a first version (4 letters, 12+ quotes, 3 sources).

<!--## Screenshots

<!-- ![Letters with original text and analysis](docs/screenshots/letters.png) -->
<!-- ![Sources](docs/screenshots/sources.png) -->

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

### المصادر
- [اسم المصدر الأول ورابطه]
- [اسم المصدر الثاني ورابطه]
- [اسم المصدر الثالث ورابطه]

> ملاحظة: لا تُنشر ملفات الكتب نفسها في هذا المستودع احترامًا لحقوق النشر؛ تُذكر المصادر بروابط إلى نسخها المتاحة بشكل مشروع.

## License

All rights reserved. Contact the author before reuse.
