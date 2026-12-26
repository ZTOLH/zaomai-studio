[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · **Dansk** · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# ZAOMAI LAB — Browserens lydstyrkegenerator

En helt statisk generator til høj lydstyrke, der kun kører i browseren. Slip et spor ind, vælg intensitetsniveau, og al gengivelse og eksport foregår lokalt med JavaScript DSP. Ingen backend, ingen upload, ingen login — åbn blot index.html.

## Hovedfunktioner

- Fire stigende niveauer: Normal / Super / Pro Max / Fyrværkerisalve, mål -8,0 til -3,5 LUFS
- Ren DSP på sample-niveau i JavaScript: EQ, drive, hard clip, tanh-mætning, bit-crush, kompression/limiter, BS.1770-4-lydstyrke og true-peak-normalisering
- Input: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (maks. 300 MB / 10 min)
- 7 eksportformater (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), plus ZIP-pakke med 4 niveauer og sammenlignings-PNG 1600×1200
- To indbyggede syntetiserede demospor, A/B-sammenligning og automatiske DSP-/eksporttest

## Hurtig start

Åbn `index.html` i Chrome / Edge 120+ eller besøg [live-demoen](https://ztolh.github.io/zaomai-studio/).
Slip et spor ind eller vælg en demo, vælg niveau, klik Start, sammenlign A/B og eksportér i det ønskede format.
Automatiske test (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Systemkrav

Moderne browser (Chrome / Edge 120+ anbefales); OGG Opus-eksport kræver Chromium med WebCodecs AudioEncoder.

## Noter

- Outputtet er kraftigt masteret (-8 til ca. -4 LUFS), langt højere end almindelig streamingmusik: start med systemlydstyrken på minimum og undgå langvarig hovedtelefonbrug.
- Lyd afkodes kun i den aktuelle fanes hukommelse og uploades aldrig.

## Licens og kreditering

Projektkoden har ingen eksplicit open-source-licens; medfølgende lamejs / LAME er LGPL-3.0 — se THIRD_PARTY_NOTICES.md.

---

Alle detaljer, skærmbilleder og tekniske noter finder du i [Fuld kinesisk dokumentation](README.md)

