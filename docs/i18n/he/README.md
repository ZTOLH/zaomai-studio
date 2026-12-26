[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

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

לכל הפרטים, צילומי מסך והערות טכניות ראו ב [תיעוד מלא בסינית](../../../README.md)

