[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB — Browser Loudness Blaster

Isang purong static, browser-only na generator ng malakas na musika. I-drop ang isang track, pumili ng antas ng intensity, at ang buong rendering at export ay ginagawa nang lokal gamit ang JavaScript DSP. Walang backend, walang upload, walang login — buksan lamang ang index.html.

## Mga Pangunahing Tampok

- Apat na tumataas na antas: Normal / Super / Pro Max / Paputok na Pagsabog, target -8,0 hanggang -3,5 LUFS
- Purong sample-level JavaScript DSP: EQ, drive, hard clip, tanh saturation, bit-crush, compression/limiter, BS.1770-4 loudness at true-peak normalization
- Input: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max 300 MB / 10 min)
- 7 format ng export (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), plus 4-level ZIP bundle at 1600×1200 comparison PNG
- Dalawang built-in synthesized demo track, A/B comparison at automated DSP/export tests

## Mabilis na Pagsisimula

Buksan ang `index.html` sa Chrome / Edge 120+ o bisitahin ang [live demo](https://ztolh.github.io/zaomai-studio/).
I-drop ang track o pumili ng demo, pumili ng antas, i-click ang Start, ikumpara ang A/B at i-export sa napiling format.
Mga automated test (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Mga Kinakailangan sa System

Modern na browser (inirerekomenda ang Chrome / Edge 120+); ang OGG Opus export ay nangangailangan ng Chromium na may WebCodecs AudioEncoder.

## Mga Tala

- Ang output ay mastered nang napakalakas (-8 hanggang humigit-kumulang -4 LUFS), mas malakas kaysa karaniwang streaming music: simulan sa pinakamababang volume ng system at iwasan ang matagal na paggamit ng headphones.
- Ang audio ay dine-decode lamang sa memorya ng kasalukuyang tab at hindi kailanman ina-upload.

## Lisensya at Kredito

Ang code ng proyekto ay walang tahasang open-source license; ang kasamang lamejs / LAME ay LGPL-3.0 — tingnan ang THIRD_PARTY_NOTICES.md.

---

Para sa buong detalye, screenshot at teknikal na tala, tingnan ang [Buong dokumentasyong Tsino](../../../README.md)

