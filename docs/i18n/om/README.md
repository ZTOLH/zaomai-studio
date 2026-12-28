[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB — Browser Loudness Blaster

Afaan oo dhaan leedhni, browser-only loud music generator. Dhaan leedhni track, kala intensity level, iyo render/export guud in JavaScript DSP. Laa backend, laa uploads, laa login — jira index.html.

## Fakkii

- 4 waaqo kala: Normal / Super / Pro Max / Firecracker Blast, waxaad ugu -8.0 tu -3.5 LUFS
- Pure sample-level JavaScript DSP: EQ, drive, hard clip, tanh saturation, bit-crush, compression/limiting, BS.1770-4 loudness iyo true-peak normalization
- Inputs: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max 300 MB / 10 min)
- 7 export formats (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), plus a 4-level ZIP bundle iyo 1600×1200 comparison PNG
- Two built-in synthesized demo tracks, A/B comparison iyo automated DSP/export tests

## Bituu Fuulaa

`index.html` oo dhaan kanaa Chrome / Edge 120+ oo kalaan [live demo](https://ztolh.github.io/zaomai-studio/).
Dhaan kanaa kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan kalaan kalaan, kalaan
Dhiyaa dhaan (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Filannoo

Modern browser (Chrome / Edge 120+ kanaa); OGG Opus export ka midhaa Chromium oo ina kala WebCodecs AudioEncoder.

## Xiqqaa

- Oromoo yaadni kanaa kalaan kuwaan (-8 oo kanaa -4 LUFS), kalaan kanaa kalaan kuwaan kuwaan kalaan: kalaan kuwaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan kalaan
- Audio waxa dhaan ku qor waxaad ku dhaan in ku dhaan oo dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in ku dhaan in

## Liiziinii fi Bu'aawwan

Project code waxaad ku jirii kalaan oo laa kuu dhaan; lamejs / LAME waxaad ku jirii LGPL-3.0 — see THIRD_PARTY_NOTICES.md.

---

Akkasumas, akka fuula duraatti, [README dhaan](../../../README.md)

