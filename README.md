# Arabic Learning Tools · أدوات تعلّم عربية

Two single-file, Arabic (RTL) interactive web tools. No build step, no server, no dependencies: open `index.html` in any modern browser.

أداتان تفاعليتان بالعربي، كل أداة ملف HTML واحد. بدون تثبيت ولا سيرفر: افتح `index.html` في أي متصفح.

---

## 1. الفيلا من الصفر · Villa From Scratch — [`villa/`](villa/index.html)

**عربي:** لعبة تدريبية للمهندس المدني حديث الخبرة، تمشي معك في تنفيذ فيلا سكنية مرحلة مرحلة، من التجهيز قبل الحفر إلى الاختبارات والتسليم. في كل مرحلة قرارات موقع تختار فيها الصح، وحسابات كميات (حصر) تتحقق منها، وجدول كميات يتجمّع مع تقدمك.

**English:** A training game for junior civil engineers that walks through building a residential villa stage by stage, from site preparation to testing and handover. Each stage has site-decision questions, quantity take-off calculations to check, and a bill of quantities that builds up as you progress.

## 2. مرجع الصيام المتقطع · Intermittent Fasting Reference — [`fasting/`](fasting/index.html)

**عربي:** مرجع تفاعلي مبني على كتاب «الصيام المتقطع» لـ د. رضا بخش: مؤقت صيام بمراحله، ماذا يحدث في كل ساعة، سجل لذروة الجوع، حاسبات لمعادلات الكتاب والعجز الحراري، وتقدير المدة للوصول للوزن المستهدف. النصوص صياغة مختصرة وليست نقلًا حرفيًا من الكتاب.

**English:** An interactive companion to the Arabic book *Intermittent Fasting* by Dr. Reda Bakhsh: a fasting timer with phases, an hour-by-hour guide, a hunger-peak log, calculators for the book's formulas and a calorie-deficit estimate, and a goal-weight timeline. Text is paraphrased, not quoted from the book.

> ⚠️ للمعلومة فقط وليس نصيحة طبية. راجع طبيبك قبل أي صيام طويل، خصوصًا مع الأدوية المزمنة أو الحمل.
> For information only, not medical advice. Talk to a doctor before any extended fast.

---

## Saving and AI features · الحفظ وميزات الذكاء الاصطناعي

Both tools were first built as Claude artifacts on claude.ai. Outside claude.ai they save your progress in the browser's `localStorage` (this device only). Syncing progress to an account, the AI helpers and the built-in download button only work when the page runs inside claude.ai; elsewhere they are hidden or turned off and the rest of the tool still works.

الأداتان بُنيتا أولًا كصفحات Claude على claude.ai. خارج claude.ai يُحفظ تقدمك في المتصفح على نفس الجهاز فقط. مزامنة الحفظ مع الحساب ومساعد الذكاء الاصطناعي وزر التنزيل تشتغل داخل claude.ai فقط، وفي غيره تختفي وباقي الأداة يشتغل عادي.

## Run locally · التشغيل

```bash
git clone <this repo>
open villa/index.html      # or fasting/index.html
```

Fonts load from Google Fonts; without internet the pages fall back to system fonts.

## License

[MIT](LICENSE) © 2026 Abdulelah
