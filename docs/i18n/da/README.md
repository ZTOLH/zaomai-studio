[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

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

Alle detaljer, skærmbilleder og tekniske noter finder du i [Fuld kinesisk dokumentation](../../../README.md)

