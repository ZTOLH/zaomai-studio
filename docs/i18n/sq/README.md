[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB — Browser Loudness Blaster

Generator i përgjithshëm i zës së shkëlqyeshme, i përfshirë në browser. Shto një trakt, zgjidh nivelin e intensitetit dhe rendero/eksporo gjithë çështjen lokalisht me JavaScript DSP. Nuk ka backend, nuk ka ngarkime, nuk ka login — vetëm hap index.html.

## Karakteristikat

- Katër nivela të rritura: Normal / Super / Pro Max / Firecracker Blast, që kërkojnë -8.0 deri tek -3.5 LUFS
- DSP i përgjithshëm në nivelin e shkëndruesit: EQ, drive, hard clip, tanh saturation, bit-crush, kompresion/limitim, BS.1770-4 normalizimi i zës dhe normalizimi i vërtetë të përfundimit
- Inputet: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (maksimalisht 300 MB / 10 min)
- 7 format ekspor: WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF, plus një paketë ZIP me 4 nivela dhe një PNG për krahasim 1600×1200
- Dua trakt e përfshira të sintetizuar, krahasimi A/B dhe testet automatike të DSP-s së eksporimit

## Filloni shpejt

Hap `index.html` në Chrome ose Edge 120+ ose shkoni në [demo i theksuar](https://ztolh.github.io/zaomai-studio/).
Thirr një trak ose zgjidh një demo, zgjidh një nivel, kliko Start, shtyp A/B dhe eksporto në formatin e përzgjedhur.
Teste automatike (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Kërkesat

Browser modern (Chrome / Edge 120+ i rekomanduar); eksportimi i OGG Opus nuk e kërkon Chromium me WebCodecs AudioEncoder.

## Notat

- Outputi është i mësuar të shkëlqyer (-8 deri te përsëritje -4 LUFS), shumë më i lart se musika e zakonshme e fluturimit: filloni me nivelin e sistemit në minimum dhe evita sesione të gjatë të headphone-ve.
- Audioja është dekoduar vetëm në memorin e tabullit të shtypur dhe as nuk u ngjall.

## Licenca & Kredite

Kodeja e projektit nuk ka licencë open-source eksplikate; komponenti i mbledhur lamejs / LAME është LGPL-3.0 – shih THIRD_PARTY_NOTICES.md.

---

Për më shumë detaje, fotografi të ekranit dhe dokumentim të plotë, shihni [README e plotë i Shqipërisë së Shqipshme](../../../README.md)

