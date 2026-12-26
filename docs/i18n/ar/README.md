[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB — مدفع الصخب في المتصفح

مولّد موسيقى عالية الصخب ثابت بالكامل يعمل في المتصفح فقط. أسقط مقطعاً، اختر مستوى الشدة، ثم اعرض وصدّر كل شيء محلياً باستخدام DSP بلغة JavaScript. لا خادم، لا رفع، لا تسجيل دخول — فقط افتح index.html.

## المميزات الرئيسية

- أربعة مستويات متصاعدة: Normal / Super / Pro Max / Firecracker Blast، بهدف -8.0 إلى -3.5 LUFS
- DSP نقي على مستوى العينة بلغة JavaScript: EQ، drive، قصّ صلب، تشبّع tanh، سحق البتات، ضغط/تحديد، معايرة صخب BS.1770-4 والذروة الحقيقية
- المدخلات: MP3، WAV، FLAC، OGG/OGA، M4A، AAC، Opus، AIFF/AIF، WebM (بحد أقصى 300 MB / 10 دقائق)
- 7 صيغ تصدير (WAV 16/24/32f، MP3، FLAC، OGG Opus، AIFF)، وحزمة ZIP بأربعة مستويات وصورة مقارنة 1600×1200
- مقطعان تجريبيان مولّدان داخلياً، مقارنة A/B واختبارات آلية لـ DSP والتصدير

## البدء السريع

افتح `index.html` في Chrome / Edge 120+ أو زر [العرض الحي](https://ztolh.github.io/zaomai-studio/).
أسقط مقطعاً أو اختر عرضاً، اختر المستوى، اضغط Start، قارن A/B وصدّر بالصيغة التي تريدها.
الاختبارات الآلية (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## متطلبات النظام

متصفح حديث (Chrome / Edge 120+ مُنصَح به)؛ تصدير OGG Opus يتطلب Chromium يدعم WebCodecs AudioEncoder.

## ملاحظات

- المخرج مُتقن بصخب عالٍ (-8 إلى نحو -4 LUFS)، أعلى بكثير من موسيقى البث المعتادة: ابدأ بصوت النظام على الأدنى وتجنّب جلسات السماعات الطويلة.
- يُفكَّك الصوت في ذاكرة التبويب الحالية فقط ولا يُرفع أبداً.

## الترخيص والحقوق

لا يحمل كود المشروع ترخيص مفتوح المصدر صريحاً؛ lamejs / LAME المُضمّن خاضع لـ LGPL-3.0 — راجع THIRD_PARTY_NOTICES.md.

---

للتفاصيل الكاملة واللقطات والملاحظات التقنية، راجع [التوثيق الصيني الكامل](../../../README.md)

