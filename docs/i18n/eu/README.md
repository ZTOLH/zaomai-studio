[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Browser-eko ahots-blasterra

Musika-generadore bat, estatikoki eta nabigatzailean bakarrik. Utzi pista bat, hautatu intentsitate maila bat, eta dena tokikoz egin/exportatu JavaScript DSPrekin.

## Berezitasunak

- Lau maila igo daitezke: Normala / Super / Pro Max / Petardo- leherketa, LUFS 8,0tik 3,5ra bideratuta
- Probako mailan JavaScript DSP garbia: EQ, diskoa, clip gogorra, tanh saturazioa, bit-crush, konpresioa/mugaketa, BS.1770-4 altuera eta egiazko gailurra normalizazioa
- Sarrerak: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max 300 MB / 10 min)
- 7 esportazio formatu (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), gehi 4 mailako ZIP paketea eta 1600×1200 PNG konparaketa
- Bi demo pista sintetizatuak, A/B konparaketa eta DSP/export proba automatikoak

## Azkar hasi

Ireki `index.html` Chrome / Edge 120+-n edo bisitatu [bizitako demo](https://ztolh.github.io/zaomai-studio/).
Utzi pista bat edo aukeratu demo bat, hautatu maila bat, sakatu Hasi, A/B konparatu eta exportatu zure aukeratutako formatuan.
Probak automatikoki (18+ zenbakia):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Beharrezkoak

WebCodecs AudioEncoderrarekin Chromium behar da.

## Oharrak

- Etenaldia ahots handiz (-8 -4 LUFS inguru) menderatzen da, musika streaming normalaren gainetik: hasi sistema bolumena gutxienez eta saihestu entzungailu luzeak.
- Audioak soilik deskodatzen dira oraingo fitxategiaren memorian eta ez dira inoiz igo.

## Lizentzia eta kredituak

Proiektuaren kodea ez du iturri irekiaren lizentziarik; lamejs / LAME multzoa LGPL-3.0 da.

---

Informazio gehiago, pantaila-irudiak eta dokumentazio osoa [Txinatar Hizkuntza Sinplifikatuaren Irakurketa](../../../README.md)

