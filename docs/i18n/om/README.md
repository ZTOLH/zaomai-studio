[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB — Dabalataan

Jireenya muuzikaa saffisaan, fuula-baraa'aa qofatu. Dabaltee garagalchiiftuu, tarree cimaa fi hamma tokko bakkaatti fayyadamee/bakkatti baasuu kan danda'e JavaScript DSP. Backend hin jiru, akkasii hin jiru - index.html yoo fudhanne.

## Fakkii

- Daandiin 4: Sagantaa/Supper/Pro Max/Firecracker Blast, yoo itti fufe -8.0 fi -3.5 LUFS
- DSP-JavaScript sammuu-leeyilaa: EQ, dirqii, klippi harki, tanh saturation, bit-crush, compressing/limiting, BS.1770-4 loudness fi normalization true-peak
- Ingiiti: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max 300 MB / 10 min)
- 7 furmaata dhoofinna (WAV 16/24 / 32f, MP3, FLAC, OGG Opus, AIFF), plus a 4-leeve ZIP bundle fi 1.600 × 1200 qabqabatee PNG
- Dhiibbaawwan demo synthesized, A/B comparaison fi DSP / eksport automtize

## Bituu Fuulaa

`index.html` keessatti furtuu Chrome / Edge 120+ ykn bobbaa [live demo] (https://ztolh.github.io/zaomai-studio/).
Daangeffachuu fi galchuu fuula ykn xuquu demoo, saffisaa tokko xuqu, daangeeffachuu, A/B walqabatee fi bakkisuu furmaata barbaadde keessatti.
Jijjiiramni awtomatikaa (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Filannoo

Barruuwwan haaraa (Chrome / Edge 120+ itti gaafatama); OGG Opus dhoofinni Chromium waliin WebCodecs AudioEncoder akka qabu gaafata.

## Xiqqaa

- Output kun kan jabaa ta'e (-8 to about -4 LUFS), karoorfame gara fuundurattii: biqiltuu sistiimii fi seansiwwan headphones dheeraaf hin gatiin.
- Oduu kan diikodee'amu tabbaa kunniin qofa yoo ta'e malee hin argee.

## Liiziinii fi Bu'aawwan

Koodii hojiirra oolchuu tokkollee liiziinii-soorii-abbooma hin qabu; lamejs / LAME bundleed waa'ee LGPL-3.0 — eega THIRD_PARTY_NOTICES.md

---

Akkasumas, akka fuula duraatti, [README dhaan](../../../README.md)

