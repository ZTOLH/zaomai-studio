[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · **لہندا پنجابی** · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# ZAOMAI LAB — براؤزر لاؤڈنس بلاسٹر

پوری طرح ساکن، صرف براؤزر وچ چلن والا بلند موسیقی بݨاؤن والا اوزار۔ ٹریک پاؤ، شدت دا درجہ چُنو تے JavaScript DSP نال سارا کجھ مقامی طور اُتے رینڈر/ایکسپورٹ کرو۔ نہ بیک اینڈ، نہ اپ لوڈ، نہ لاگ اِن — بس index.html کھولو۔

## اہم خصوصیتاں

- چار ودھدے درجے: Normal / Super / Pro Max / Firecracker Blast، نشانہ -8.0 توں -3.5 LUFS
- خالص سیمپل لیول JavaScript DSP: EQ، ڈرائیو، ہارڈ کلیپ، tanh سیچوریشن، بٹ کرش، کمپریشن/لمٹنگ، BS.1770-4 لاؤڈنس تے ٹرو پیک نارملائزیشن
- ان پٹ: MP3، WAV، FLAC، OGG/OGA، M4A، AAC، Opus، AIFF/AIF، WebM (ودھ توں ودھ 300 MB / 10 منٹ)
- 7 ایکسپورٹ فارمیٹ (WAV 16/24/32f، MP3، FLAC، OGG Opus، AIFF)، 4 درجے دا ZIP بنڈل تے 1600×1200 موازنہ PNG
- دو اندرونی مصنوعی ڈیمو ٹریک، A/B موازنہ تے آپے چلن والے DSP/ایکسپورٹ ٹیسٹ

## جلدی شروعات

Chrome / Edge 120+ وچ `index.html` کھولو یا [لائیو ڈیمو](https://ztolh.github.io/zaomai-studio/) ویکھو۔
ٹریک پاؤ یا ڈیمو چُنو، درجہ چُنو، Start دباؤ، A/B موازنہ کرو تے اپنی پسند دے فارمیٹ وچ ایکسپورٹ کرو۔
آپے چلن والے ٹیسٹ (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## سسٹم دیاں لوڑاں

جدید براؤزر (Chrome / Edge 120+ تجویز)؛ OGG Opus ایکسپورٹ واسطے WebCodecs AudioEncoder والا Chromium ضروری۔

## نوٹس

- آؤٹ پٹ بہت بلند ماسٹر کیتا گیا اے (-8 توں تقریباً -4 LUFS)، عام اسٹریمنگ موسیقی توں کافی ودھ: سسٹم آواز سبتوں گھٹ رکھ کے شروع کرو تے دیر تک ہیڈ فون نہ پاؤ۔
- آڈیو صرف موجودہ ٹیب دی یادداشت وچ ڈی کوڈ ہُندی اے تے کدے اپ لوڈ نئیں ہُندی۔

## لائسنس تے شکریہ

پراجیکٹ کوڈ واسطے کوئی واضح کھلا لائسنس نئیں؛ نال دیاں lamejs / LAME LGPL-3.0 نيں — ویکھو THIRD_PARTY_NOTICES.md۔

---

مکمل تفصیل، سکرین شاٹ تے تکنیکی نوٹس واسطے ویکھو [مکمل چینی دستاویزات](README.md)

