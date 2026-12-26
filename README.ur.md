[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · **اردو** · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# ZAOMAI LAB — براؤزر لاؤڈنس بلاسٹر

مکمل طور پر اسٹیٹک، صرف براؤزر میں چلنے والا بلند موسیقی جنریٹر۔ ٹریک ڈالے، شدت کا درجہ منتخب کریں اور JavaScript DSP سے سب کچھ مقامی طور پر رینڈر/ایکسپورٹ کریں۔ نہ بیک اینڈ، نہ اپ لوڈ، نہ لاگ اِن — بس index.html کھولیں۔

## اہم خصوصیات

- چار بڑھتے درجے: Normal / Super / Pro Max / Firecracker Blast، ہدف -8.0 سے -3.5 LUFS
- خالص سیمپل لیول JavaScript DSP: EQ، ڈرائیو، ہارڈ کلیپ، tanh سیچوریشن، بٹ کرش، کمپریشن/لمٹنگ، BS.1770-4 لاؤڈنس اور ٹرو پیک نارملائزیشن
- ان پٹ: MP3، WAV، FLAC، OGG/OGA، M4A، AAC، Opus، AIFF/AIF، WebM (زیادہ سے زیادہ 300 MB / 10 منٹ)
- 7 ایکسپورٹ فار میٹ (WAV 16/24/32f، MP3، FLAC، OGG Opus، AIFF)، 4 درجے کا ZIP بنڈل اور 1600×1200 تقابلی PNG
- دو اندرونی مصنوعی ڈیمو ٹریکس، A/B موازنہ اور خودکار DSP/ایکسپورٹ ٹیسٹ

## فوری آغاز

Chrome / Edge 120+ میں `index.html` کھولیں یا [لائیو ڈیمو](https://ztolh.github.io/zaomai-studio/) دیکھیں۔
ٹریک ڈالیں یا ڈیمو منتخب کریں، درجہ چنیں، Start دبائیں، A/B موازنہ کریں اور اپنے پسندیدہ فار میٹ میں ایکسپورٹ کریں۔
خودکار ٹیسٹ (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## سسٹم کی ضروریات

جدید براؤزر (Chrome / Edge 120+ تجویز)؛ OGG Opus ایکسپورٹ کے لیے WebCodecs AudioEncoder والا Chromium درکار۔

## نوٹس

- آؤٹ پٹ بہت بلند ماسٹر کیا گیا ہے (-8 سے تقریباً -4 LUFS)، عام اسٹریمنگ موسیقی سے کہیں زیادہ: سسٹم والیوم کم ترین رکھ کر شروع کریں اور طویل ہیڈ فون استعمال سے بچیں۔
- آڈیو صرف موجودہ ٹیب کی میموری میں ڈی کوڈ ہوتی ہے اور کبھی اپ لوڈ نہیں ہوتی۔

## لائسنس اور سہرا

پروجیکٹ کوڈ کے لیے کوئی واضح اوپن سورس لائسنس نہیں؛ شامل lamejs / LAME LGPL-3.0 ہے — دیکھیں THIRD_PARTY_NOTICES.md۔

---

مکمل تفصیلات، اسکرین شاٹس اور تکنیکی معلومات کے لیے دیکھیں [مکمل چینی دستاویزات](README.md)

