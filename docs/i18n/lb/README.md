[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB - Browser Loudness Blaster

Eng reng statesch, Browser-nëmmen haart Musek Generator. Drop an eng Streck, wielt en Intensitéitsniveau, a rendert / exportéiert alles lokal mat JavaScript DSP. Kee Backend, keng Eroplueden, kee Login - einfach op index.html opmaachen.

## Features

- Véier eskaléierend Niveauen: Normal / Super / Pro Max / Firecracker Blast, gezielt -8.0 bis -3.5 LUFS
- Pure Sample-Niveau JavaScript DSP: EQ, Drive, Hard Clip, Tanh Sättigung, Bit-Crush, Kompressioun / Limitatioun, BS.1770-4 Lautheet a richteg Peak Normaliséierung
- Input: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max 300 MB / 10 min)
- 7 Exportformater (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), plus e 4-Niveau ZIP Bündel an e 1600 × 1200 Verglach PNG
- Zwee agebaut synthetiséiert Demo Tracks, A / B Verglach an automatiséiert DSP / Export Tester

## Schnell Start

Öffnen `index.html` am Chrome / Edge 120+ oder besicht de [Live Demo](https://ztolh.github.io/zaomai-studio/).
Drop an eng Streck oder wielt eng Demo, wielt en Niveau, klickt Start, vergläicht A / B an exportéiert an Ärem gewielten Format.
Automatiséiert Tester (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## D'Erfuerderunge

Moderne Browser (Chrome / Edge 120+ recommandéiert); OGG Opus Export erfuerdert Chromium mat WebCodecs AudioEncoder.

## Notzen

- D'Output gëtt haart beherrscht (-8 bis ongeféier -4 LUFS), wäit iwwer normal Streaming Musek: Start mam Systemvolumen op Minimum a vermeit laang Kopfhörer-Sessiounen.
- Audio gëtt nëmmen an der aktueller Tab Erënnerung dekodéiert an ni eropgelueden.

## Lizenz & Kreditt

Projet Code huet keng explizit Open-Source Lizenz; gebündelte lamejs / LAME ass LGPL-3.0 - kuckt THIRD_PARTY_NOTICES.md.

---

Fir méi Detailer, Screenshots an komplett Dokumentatioun kuckt [FULL Vereinfacht chinesesch README](../../../README.md)

