[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB — Nettleserens lydstyrkegenerator

En helt statisk lydstyrkegenerator som kun kjøres i nettleseren. Slipp inn et spor, velg intensitetsnivå, og all rendering og eksport skjer lokalt med JavaScript DSP. Ingen server, ingen opplasting, ingen innlogging — åpne bare index.html.

## Hovedfunksjoner

- Fire økende nivåer: Normal / Super / Pro Max / Fyrverkerisalve, mål -8,0 til -3,5 LUFS
- Ren DSP på samplenivå i JavaScript: EQ, drive, hard clip, tanh-metning, bit-crush, kompresjon/limiter, BS.1770-4-loudness og true-peak-normalisering
- Inndata: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (maks. 300 MB / 10 min)
- 7 eksportformat (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), pluss ZIP-pakke med 4 nivåer og sammenlignings-PNG 1600×1200
- To innebygde syntetiserte demospor, A/B-sammenligning og automatiske DSP-/eksporttester

## Hurtigstart

Åpne `index.html` i Chrome / Edge 120+ eller besøk [live-demoen](https://ztolh.github.io/zaomai-studio/).
Slipp inn et spor eller velg en demo, velg nivå, klikk Start, sammenlign A/B og eksporter i ønsket format.
Automatiske tester (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Systemkrav

Moderne nettleser (Chrome / Edge 120+ anbefales); OGG Opus-eksport krever Chromium med WebCodecs AudioEncoder.

## Merknader

- Utdata er kraftig mastret (-8 til ca. -4 LUFS), langt høyere enn vanlig strømmemusikk: start med systemvolumet på minimum og unngå langvarig bruk av hodetelefoner.
- Lyd dekodes kun i den aktuelle fanens minne og lastes aldri opp.

## Lisens og kredittering

Prosjektkoden har ingen eksplisitt åpen kildekode-lisens; medfølgende lamejs / LAME er LGPL-3.0 — se THIRD_PARTY_NOTICES.md.

---

Alle detaljer, skjermbilder og tekniske notater finner du i [Fullstendig kinesisk dokumentasjon](../../../README.md)

