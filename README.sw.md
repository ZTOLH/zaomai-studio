[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · **Kiswahili** · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# ZAOMAI LAB — Kipuliza Sauti Kuu kwenye Kivinjari

Jenareta ya muziki wenye sauti kubwa kabisa, tuli, inayofanya kazi kwenye kivinjari pekee. Weka wimbo, chagua kiwango cha nguvu, kisha toa na hamisha kila kitu kwenye kifaa chako kwa kutumia DSP ya JavaScript. Hakuna seva, hakuna kupakia, hakuna kuingia — fungua tu index.html.

## Vipengele Vikuu

- Viwango vinne vinavyoongezeka: Normal / Super / Pro Max / Firecracker Blast, lengo -8.0 hadi -3.5 LUFS
- DSP safi ya JavaScript ngazi ya sampuli: EQ, drive, kukata kwa nguvu, tanh saturation, bit-crush, compression/limiting, usawazishaji wa BS.1770-4 na true-peak
- Ingizo: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (kiwango cha juu 300 MB / dakika 10)
- Miundo 7 ya kuhamisha (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), kifurushi cha ZIP cha viwango 4 na picha ya kulinganisha ya 1600×1200
- Nyimbo mbili za majaribio zilizotengenezwa ndani, kulinganisha A/B na majaribio ya kiotomatiki ya DSP/uhamishaji

## Kuanza Haraka

Fungua `index.html` kwenye Chrome / Edge 120+ au tembelea [onyesho la moja kwa moja](https://ztolh.github.io/zaomai-studio/).
Weka wimbo au chagua majaribio, chagua kiwango, bofya Start, linganisha A/B na hamisha kwa muundo unaotaka.
Majaribio ya kiotomatiki (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Mahitaji ya Mfumo

Kivinjari cha kisasa (Chrome / Edge 120+ inapendekezwa); kuhamisha OGG Opus kunahitaji Chromium yenye WebCodecs AudioEncoder.

## Maelezo

- Matokeo yameimarishwa kwa sauti kubwa sana (-8 hadi takriban -4 LUFS), mbali zaidi ya muziki wa kawaida wa mtandaoni: anza kwa sauti ya chini kabisa ya kifaa na uepuke kutumia vipokea sauti kwa muda mrefu.
- Sauti hutambuliwa kwenye kumbukumbu ya kichupo cha sasa pekee na kamwe haipakii.

## Leseni na Shukrani

Msimbo wa mradi huna leseni wazi ya chanzo wazi; lamejs / LAME iliyojumuishwa ni LGPL-3.0 — angalia THIRD_PARTY_NOTICES.md.

---

Kwa maelezo yote, picha za skrini na maelezo ya kiufundi, angalia [Nyaraka kamili kwa Kichina](README.md)

