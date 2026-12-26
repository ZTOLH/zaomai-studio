[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB — Browser Loudness Blaster

A puramente statico, browser-only loud music generator. Drop in a track, pick an intensity level, and render/export everything locally with JavaScript DSP. No backend, no uploads, no login — just open index.html.

## Функции

- 4 eskalating levels: Normal / Super / Pro Max / Firecracker Blast, targeting -8.0 to -3.5 LUFS
- Pure sample-level JavaScript DSP: EQ, drive, hard clip, tanh saturation, bit-crush, compression/limiting, BS.1770-4 loudness and true-peak normalization
- 1080p, 720p (30fps), 4K UHD, HDR, Dolby Vision, DTS-HD Master Audio, AAC, WAV, WMA, M4A, OGG, FLAC, APE
- 7 export formats (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), plus a 4-level ZIP bundle and an 1920×1080 comparison PNG
- Dva built-in synthesized demo tracks, A/B comparison and automated DSP/export tests

## Quick Start

Aorez `index.html` in Chrome / Edge 120+ or visit the [live demo](https://ztolh.github.io/zaomai-studio/).
Drop in a track or choose a demo, pick a level, click Start, compare A/B and export in your chosen format.
Автоматизированные тесты (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Рекомендации

Modern browser (Chrome / Edge 120+ recommended); OGG Opus export requires Chromium with WebCodecs AudioEncoder.

## Ноты

- Output is mastered loud (-8 to about -4 LUFS), far above normal streaming music: start with system volume at minimum and avoid long headphone sessions.
- Аудио декодируется только в памяти текущей карты и никогда не загружается.

## Licence & Credits

Проект коде нет ясно выраженной лицензии открытого исходного кода; сгруппированный ламейс / LAME является LGPL-3.0 — см. THIRD_PARTY_NOTICES.md.

---

For more details, screenshots and full documentation, see the Detailed description of this page. [Simplified Chinese README](../../../README.md)

