[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB — Zoror Shabd Studio

Browser-ot 100% static 「zaomai」 music generator. Gaan tane, level bachho, local DSP diya process kori export koro; backend na, upload na, login na, index.html dui bar click korlei hoy.

## Khas-khas

- Char level: Normal / Super / Pro Max / Firecracker, loudness -8.0 theke -3.5 LUFS
- Pure JavaScript sample-level DSP: EQ, drive, hard clip, tanh saturation, bit crush, compressor/limiter, BS.1770-4 measurement aru true peak normalization
- MP3/WAV/FLAC/OGG/M4A/AAC/Opus/AIFF/WebM, 300 MB aru 10 minute porjonto
- 7 export format (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), char level ZIP aru 1600×1200 PNG
- Real-time synthesized channel dui, A/B comparison aru 7 format automatic test

## Honta Shuru

`index.html` khulun (Chrome / Edge 120+) ba [online demo](https://ztolh.github.io/zaomai-studio/).
Gaan tane ba example bachho, level chapun, 「开始炸麦」 chapun, A/B dekhi export korun.
Automatic test (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Chai-ba

Modern browser (Chrome / Edge 120+); OGG Opus faala Chromium + WebCodecs AudioEncoder chai.

## Khet-khet

- Output shomoy zoror: -8 theke -4 LUFS, shunar age system volume komai diyun, beshi shomoy headphone na lagan.
- Audio shudhu tab memory-ot decode hoy, kono server-ot upload hoy na.

## Laisens aru Dhonnobad

Code-ot license likha nai; lamejs / LAME LGPL-3.0, THIRD_PARTY_NOTICES.md dekhaun.

---

Beshi bisari, chobi aru pura likhia faala, dekha: [Pura Sohoj Chinia README](../../../README.md)

