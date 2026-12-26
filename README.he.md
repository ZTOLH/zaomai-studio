[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · **עברית** · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# ZAOMAI LAB — מחולל עוצמת שמע בדפדפן

מחולל מוזיקה רועשת סטטי לחלוטין הפועל בדפדפן בלבד. גררו רצועה פנימה, בחרו רמת עוצמה וכל העיבוד והייצוא מתבצעים מקומית באמצעות JavaScript DSP. ללא שרת, ללא העלאות, ללא התחברות — פשוט פתחו את index.html.

## תכונות עיקריות

- ארבע רמות הולכות וגוברות: Normal / Super / Pro Max / פיצוץ זיקוקים, יעד -8,0 עד -3,5 LUFS
- DSP טהור ברמת דגימה ב־JavaScript: EQ, drive, חיתוך קשה, רוויית tanh, bit-crush, דחיסה/מגביל, עוצמת BS.1770-4 ונורמליזציית true-peak
- קלט: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (עד 300 MB / 10 דק׳)
- 7 פורמטי ייצוא (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), בתוספת חבילת ZIP של 4 רמות ותמונת השוואה PNG בגודל 1600×1200
- שתי רצועות דמו מסונתזות מובנות, השוואה A/B ובדיקות DSP/ייצוא אוטומטיות

## התחלה מהירה

פתחו את `index.html` ב־Chrome / Edge 120+ או בקרו ב־[הדגמה החיה](https://ztolh.github.io/zaomai-studio/).
גררו רצועה או בחרו דמו, בחרו רמה, לחצו Start, השוו A/B וייצאו בפורמט הרצוי.
בדיקות אוטומטיות (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## דרישות מערכת

דפדפן מודרני (מומלץ Chrome / Edge 120+); ייצוא OGG Opus דורש Chromium עם WebCodecs AudioEncoder.

## הערות

- הפלט מאסטר בעוצמה גבוהה (-8 עד כ־-4 LUFS), הרבה מעל למוזיקת סטרימינג רגילה: התחילו עם עוצמת המערכת במינימום והימנעו מהאזנה ממושכת באוזניות.
- השמע מפוענח רק בזיכרון הכרטיסייה הנוכחית ואינו מועלה לעולם.

## רישיון וקרדיטים

לקוד הפרויקט אין רישיון קוד פתוח מפורש; lamejs / LAME המצורף הוא LGPL-3.0 — ראו THIRD_PARTY_NOTICES.md.

---

לכל הפרטים, צילומי מסך והערות טכניות ראו ב [תיעוד מלא בסינית](README.md)

