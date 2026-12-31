[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Nabigatzailearen bolumena

Musika sortzaile estatikoko bat, nabigatzailea baino ez da.

## Berezitasunak

- Lau maila igoera: Normal / Super / Pro Max / Petardoaren leherketa, -8,0 eta -3,5 LUFS artean
- Lagin mailako JavaScript DSP garbia: EQ, diskoa, clip gogorra, tanh saturazioa, bit-crush, konpresioa / mugatzea, BS.1770-4 altuera eta egiazko gailurra normalizazioa
- Sarrerak: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (gehienez ere 300 MB / 10 minutu)
- 7 esportazio formatuak (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), gehi 4 mailako ZIP paketea eta 1600 × 1200 konparazio PNG
- Bi sintesiazko demo bideoa, A / B konparazioa eta DSP / esportazio proba automatizatuak

## Azkar hasi

Zabaldu `index.html` Chrome / Edge 120+-n edo bisitatu [zuzeneko demo] ((https://ztolh.github.io/zaomai-studio/).
Sartu kantu bat edo demo bat, aukeratu maila bat, klikatu Hasi, konparatu A/B eta esportatu zure gogokoaren arabera.
Proba automatikoak (18+ nodua):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Beharrezkoak

Nabigatzaile modernoa (Chrome / Edge 120+ gomendatzen da); OGG Opus esportatzeak Chromium behar du WebCodecs AudioEncoder-ekin.

## Oharrak

- Irteera ozen masterizatzen da (-8 eta -4 LUFS inguru), musika streaming normala baino askoz altuago: sistema bolumena gutxienekoarekin hasi eta entzungailu saio luzeak saihestu.
- Audioa soilik egungo fitxategiaren memorian deskodetua dago, eta ez da inoiz igotzen.

## Lizentzia eta kredituak

Proiektuaren kodeak ez du iturri irekiko lizentzia espliziturik; lamejs / LAME LGPL-3.0 da.

---

Informazio gehiago, pantaila-irudiak eta dokumentazio osoa [Txinatar Hizkuntza Sinplifikatuaren Irakurketa](../../../README.md)

