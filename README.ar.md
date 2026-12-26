[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · **مصرى** · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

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

للتفاصيل الكاملة واللقطات والملاحظات التقنية، راجع [التوثيق الصيني الكامل](README.md)

