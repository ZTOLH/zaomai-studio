[简体中文](../../../README.md) · **English** · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB — Browser Loudness Blaster

A purely static, browser-only loud music generator. Drop in a track, pick an intensity level, and render/export everything locally with JavaScript DSP. No backend, no uploads, no login — just open index.html.

## Key Features

- Four escalating levels: Normal / Super / Pro Max / Firecracker Blast, targeting -8.0 to -3.5 LUFS
- Pure sample-level JavaScript DSP: EQ, drive, hard clip, tanh saturation, bit-crush, compression/limiting, BS.1770-4 loudness and true-peak normalization
- Inputs: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max 300 MB / 10 min)
- 7 export formats (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), plus a 4-level ZIP bundle and a 1600×1200 comparison PNG
- Two built-in synthesized demo tracks, A/B comparison and automated DSP/export tests

## Quick Start

Open `index.html` in Chrome / Edge 120+ or visit the [live demo](https://ztolh.github.io/zaomai-studio/).
Drop in a track or choose a demo, pick a level, click Start, compare A/B and export in your chosen format.
Automated tests (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Requirements

Modern browser (Chrome / Edge 120+ recommended); OGG Opus export requires Chromium with WebCodecs AudioEncoder.

## Notes

- Output is mastered loud (-8 to about -4 LUFS), far above normal streaming music: start with system volume at minimum and avoid long headphone sessions.
- Audio is decoded only in the current tab's memory and never uploaded.

## License & Credits

Project code has no explicit open-source license; bundled lamejs / LAME is LGPL-3.0 — see THIRD_PARTY_NOTICES.md.

---

For full details, screenshots and technical notes, see [Full Chinese documentation](../../../README.md)
