[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB — Browser Loudness Blaster

Estatiko hutsa, arakatzailean soilik dagoen musika ozen-sorgailu bat. Jarri pista bat, aukeratu intentsitate-maila eta errendatu/esportatu dena lokalean JavaScript DSP-rekin. Ez atzetik, ez kargatu, ez saio-hasierarik — ireki index.html.

## Berezitasunak

- Lau maila igotzen dira: Normala / Super / Pro Max / Petardo Blast, -8.0 eta -3.5 LUFS helburu
- Lagin-mailako JavaScript DSP hutsa: EQ, diskoa, klip gogorra, tanh saturazioa, bit-birrintzea, konpresioa/mugatzea, BS.1770-4 ozentasuna eta benetako gailurraren normalizazioa
- Sarrerak: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (gehienez 300 MB / 10 min)
- 7 esportazio formatu (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), gehi 4 mailatako ZIP sorta eta 1600 × 1200 PNG konparazioa
- Sintetizatutako bi demo pista, A/B konparaketa eta DSP/esportazio proba automatizatuak

## Azkar hasi

Ireki `index.html` Chrome / Edge 120+-n edo bisitatu [zuzeneko demoa] (https://ztolh.github.io/zaomai-studio/).
Jarri pista bat edo aukeratu demo bat, aukeratu maila bat, sakatu Hasi, alderatu A/B eta esportatu aukeratutako formatuan.
Proba automatizatuak (nodoa 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Beharrezkoak

Arakatzaile modernoa (Chrome / Edge 120+ gomendatua); OGG Opus esportazioak Chromium behar du WebCodecs AudioEncoder-ekin.

## Oharrak

- Irteera ozen menperatzen da (-8 eta -4 LUFS inguru), erreprodukzio musika arruntaren gainetik: hasi sistemaren bolumenarekin gutxienez eta saihestu aurikularretarako saio luzeak.
- Audioa uneko fitxaren memorian soilik deskodetzen da eta ez da inoiz kargatzen.

## Lizentzia eta kredituak

Proiektuaren kodeak ez du kode irekiko lizentzia espliziturik; bildutako lamejs / LAME LGPL-3.0 da — ikusi THIRD_PARTY_NOTICES.md.

---

Informazio gehiago, pantaila-irudiak eta dokumentazio osoa [Txinatar Hizkuntza Sinplifikatuaren Irakurketa](../../../README.md)

