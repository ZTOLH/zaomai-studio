[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB — Browser Loudness Blaster

Zerbitzua ez da bidezkoa, browser-ko musika sortzeko. Jokatu dagoen helburu bat, intzitzailea aukeratzea eta denbora zehatzeko JavaScript DSPa erabili. Ez dago backend, ez dago erabiltzaileak, ez dago sartzen — bidez index.html ireki.

## Berezitasunak

- Zerrenda bat: Normal / Super / Pro Max / Firecracker Blast, -8.0 edo -3.5 LUFS-ko helburuak.
- Zerbitzua egiaztapenaren bitartez: EQ, drive, hard clip, tanh saturazioa, bit-crush, komprimazio/limitazioa, BS.1770-4 zehaztua eta true-peak normalizazioa.
- Sarrera: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max 300 MB / 10 min)
- 7 formatua (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), gehiago 4 maila ZIP bidez eta 1600×1200 komparazio PNG.
- Zerrendan dagoen bi sintetizatutako demo jokoak, A/B komparazioa eta automatikoa DSP/export testak.

## Azkar hasi

`index.html` ordatzeko Chrome / Edge 120+ edo [zehaztua demoa](https://ztolh.github.io/zaomai-studio/) ikustea.
Batu musika bat edo demo bat aukeratu, maila bat hautatu, Hasierak erabili, A/B komparatu eta zuzeneko formatuan egitea.
Automatikoa (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Beharrezkoak

Moderno browserra (Chrome / Edge 120+ eskerrikatua); OGG Opus egitura behar du Chromiumeko WebCodecs AudioEncodera.

## Oharrak

- Egitura zehaztuta dago (−8, −4 LUFS arte), normala ez den musika stream-ekin: sistema bidezko balioa minimoa izan eta aurkako headphone sesioak ez izan.
- Musikaren deskodifikazioa bakarrik aktibatzen da eskuragarriko fita batean eta ez da bidalitako.

## Lizentzia eta kredituak

Proiektu kodea ez du lizentzia zehaztutako; batu daitekeen lamejs / LAME LGPL-3.0 — ikusi THIRD_PARTY_NOTICES.md.

---

Informazio gehiago, pantaila-irudiak eta dokumentazio osoa [Txinatar Hizkuntza Sinplifikatuaren Irakurketa](../../../README.md)

