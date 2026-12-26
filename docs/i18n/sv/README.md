[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB — Webbläsarens ljudstyrkegenerator

En helt statisk ljudstyrkegenerator som enbart körs i webbläsaren. Släpp in ett spår, välj intensitetsnivå och rendera/exportera allt lokalt med JavaScript DSP. Ingen server, inga uppladdningar, ingen inloggning — öppna bara index.html.

## Huvudfunktioner

- Fyra stegrande nivåer: Normal / Super / Pro Max / Fyrverkerismäll, mål -8,0 till -3,5 LUFS
- Ren DSP på sample-nivå i JavaScript: EQ, drive, hard clip, tanh-mättnad, bit-crush, komprimering/limiter, BS.1770-4-ljudstyrka och true-peak-normalisering
- Indata: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max 300 MB / 10 min)
- 7 exportformat (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), plus ZIP-paket med 4 nivåer och jämförelse-PNG 1600×1200
- Två inbyggda syntetiserade demospår, A/B-jämförelse och automatiska DSP-/exporttester

## Snabbstart

Öppna `index.html` i Chrome / Edge 120+ eller besök [live-demon](https://ztolh.github.io/zaomai-studio/).
Släpp in ett spår eller välj ett demo, välj nivå, klicka Start, jämför A/B och exportera i önskat format.
Automatiska tester (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Systemkrav

Modern webbläsare (Chrome / Edge 120+ rekommenderas); OGG Opus-export kräver Chromium med WebCodecs AudioEncoder.

## Anteckningar

- Utdata är kraftigt mastrad (-8 till ca -4 LUFS), långt högre än vanlig strömningsmusik: börja med systemvolymen på minimum och undvik långvarigt hörlursbruk.
- Ljud avkodas endast i den aktuella flikens minne och laddas aldrig upp.

## Licens och erkännanden

Projektkoden har ingen uttrycklig öppen källkodslicens; medföljande lamejs / LAME är LGPL-3.0 — se THIRD_PARTY_NOTICES.md.

---

Alla detaljer, skärmbilder och tekniska anteckningar finns i [Fullständig kinesisk dokumentation](../../../README.md)

