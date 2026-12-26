[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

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

مکمل تفصیل، سکرین شاٹ تے تکنیکی نوٹس واسطے ویکھو [مکمل چینی دستاویزات](../../../README.md)

