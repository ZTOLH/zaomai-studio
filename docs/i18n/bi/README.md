[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB — Browser Loudness Blaster

Wan statically, browser-only loud music generator. Drop in a track, choose an intensity level, and render/export everything locally with JavaScript DSP. No backend, no upload, no login — just open index.html.

## Feature

- 4 escalating levels: Normal / Super / Pro Max / Firecracker Blast, targeting -8.0 to -3.5 LUFS
- Pure sample-level JavaScript DSP: EQ, drive, hard clip, tanh saturation, bit-crush, compression/limiting, BS.1770-4 loudness and true-peak normalization
- Inputs: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max 300 MB / 10 min)
- 7 format blong eksport (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), mo wan bundle ZIP we i gat 4-levels and a 1.600×1.200 comparison PNG
- 2 built-in synthesized demo tracks, A/B comparison and automated DSP/export tests

## Start

Open `index.html` in Chrome / Edge 120+ or visit the [live demo](https://ztolh.github.io/zaomai-studio/).
Drop in a track or choose a demo, pick a level, click Start, compare A/B and export in your chosen format.
Automated tests (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Requirements

Modern browser (Chrome / Edge 120+ recommended); OGG Opus export i mekem se i no save go long Chrome with WebCodecs AudioEncoder.

## Not blong

- Output i mastered strong (-8 to -4 LUFS), long ol normal streaming music: start with system volume at minimum and avoid long headphone sessions.
- Audio i dekod blong save long memri blong tab ya mo no stap.

## Lisensi mo Credits

Project code no i gat eksplisit open-source license; bundled lamejs / LAME is LGPL-3.0 — see THIRD_PARTY_NOTIFICATIONS.md.

---

For more details, screenshots and full documentation, see the [Full Simplified Chinese README](../../../README.md)

