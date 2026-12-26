[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB — Browser Loudness Blaster

A de wan statis, browser-only loud music generator. Drop in a track, choose an intensity level, and render/export everything locally with JavaScript DSP. No backend, no uploading, no login — just open index.html.

## Feiti

- Fu fu tu
- Pure sample-level JavaScript DSP: EQ, drive, hard clip, tanh saturation, bit-crush, compresie/limiting, BS.1770-4 loudness and true-peak normalization
- A e gi yu a reti fu wan mp3, wav, flac, ogg/oga, m4a, aac, ops, aiff/aiif, webm (maksimum 300 MB / 10 min)
- 7 eksport-format (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), plus wan ZIP-bunti nanga 4-nivu en a PNG fu 1.600×1.200
- Tu bun-ati synthesized demo traki, A/B komparatie en automatische DSP/eksport test

## Start

Open `index.html` in Chrome / Edge 120+ or visit the [live demo](https://ztolh.github.io/zaomai-studio/).
A kan meki wan traksi noso teki wan demo, luku a fasi fu go na en, dan knekti Start, konpara A/B èn eksporté den na ini a format di yu wani.
Automatische tests (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Reki

Moderni browser (Chrome / Edge 120+ de wan reti); OGG Opus-eksport e meki taki a abi Chromium nanga WebCodecs AudioEncoder.

## Noti

- A 18-tu yarihondro ben de wan tumusi bun ten gi a musik, fu di den sma ben e teki furu fasi fu kon sabi san na moro bun èn fu kisi moro wini.
- A soni dekode na ini a memre fu a deki-ati tabbiti èn no e kon na doro.

## Lisensi & Credits

A wikitekst fu a artikel na ini Wikipedia, di no de wan kopi-kopi, abi leki lisensi: LGPL-3.0 — see THIRD_PARTY_NOTIFICATIONS.md.

---

Fu moro deki-ati, screenshots nanga furu tra sani, luku a wiki fu [Futu Simplified Chinese README](../../../README.md)

