[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · **Oʻzbekcha** · [繁體中文](README.zh-TW.md)

# ZAOMAI LAB — Brauzer Baland Ovoz Generatori

Faqat brauzerda ishlaydigan, butunlay statik yuqori ovozli musiqa generatori. Trek tashlang, intensivlik darajasini tanlang — barcha render va eksport JavaScript DSP bilan mahalliy bajariladi. Server yoʻq, yuklash yoʻq, kirish yoʻq — shunchaki index.html ni oching.

## Asosiy xususiyatlar

- Toʻrt bosqichli daraja: Normal / Super / Pro Max / Feyerverk portlashi, maqsad -8,0 dan -3,5 LUFS gacha
- JavaScript da namuna darajasidagi sof DSP: EQ, drive, hard clip, tanh toʻyinish, bit-crush, siqish/limiter, BS.1770-4 balandlik va true-peak normallashtirish
- Kirish: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (maks. 300 MB / 10 daqiqa)
- 7 eksport formati (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), shuningdek 4 darajali ZIP toʻplami va 1600×1200 taqqoslash PNG
- Ikki oʻrnatilgan sintetik demo trek, A/B taqqoslash va avtomatik DSP/eksport testlari

## Tez boshlash

Chrome / Edge 120+ da `index.html` ni oching yoki [jonli demoga](https://ztolh.github.io/zaomai-studio/) tashrif buyuring.
Trek tashlang yoki demo tanlang, darajani tanlang, Start bosing, A/B solishtiring va kerakli formatda eksport qiling.
Avtomatik testlar (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Tizim talablari

Zamonaviy brauzer (Chrome / Edge 120+ tavsiya); OGG Opus eksporti WebCodecs AudioEncoder li Chromium talab qiladi.

## Izohlar

- Chiqish juda baland masterlangan (-8 dan taxminan -4 LUFS gacha), oddiy striming musiqasidan ancha baland: tizim ovozini minimumdan boshlang va uzoq vaqt quloqchin ishlatishdan saqlaning.
- Ovoz faqat joriy varaq xotirasida dekodlanadi va hech qachon yuklanmaydi.

## Litsenziya va eʼtirof

Loyiha kodida aniq ochiq manba litsenziyasi yoʻq; qoʻshilgan lamejs / LAME LGPL-3.0 — THIRD_PARTY_NOTICES.md ga qarang.

---

Batafsil maʼlumot, ekran tasvirlari va texnik izohlar uchun qarang [Toʻliq Xitoy hujjatlari](README.md)

