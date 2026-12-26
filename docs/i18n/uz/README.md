[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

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

Batafsil maʼlumot, ekran tasvirlari va texnik izohlar uchun qarang [Toʻliq Xitoy hujjatlari](../../../README.md)

