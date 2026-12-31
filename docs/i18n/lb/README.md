[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Browser Lautness Blaster

Eng rein statesch, nëmmen Browser-Loud Musek Generator. Drop an eng Track, wielt e Intensitéit Niveau, a render / export alles lokal mat JavaScript DSP. Kee Backend, keng Uploaden, kee Login ⁇ just index.html opmaachen.

## Features

- Véier Eskalatiounsniveauen: Normal / Super / Pro Max / Firecracker Blast, gezielt -8.0 bis -3.5 LUFS
- Pure JavaScript DSP am Probeniveau: EQ, Drive, Hard Clip, Tanh Sättigung, Bit-Crush, Kompressioun/Limitatioun, BS.1770-4 Lautstärke an richteg Spëtztnormaliséierung
- Input: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (maximal 300 MB / 10 min)
- 7 Exportformate (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), plus e 4-Niveau ZIP-Bundel an eng 1600×1200 vergläichende PNG
- Zwee integréiert synthetesch Demo-Tracks, A/B Verglach an automatesch DSP/Export Tester

## Schnell Start

Open `index.html` an Chrome / Edge 120+ oder besicht d' [Live Demo](https://ztolh.github.io/zaomai-studio/).
Gitt e Track oder wielt eng Demo, wielt e Niveau, klickt op Start, vergläicht A / B an exportéiert am Format deen Dir gewielt hutt.
Automatesch Tester (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## D'Erfuerderunge

Moderne Browser (Chrome / Edge 120+ recommandéiert); OGG Opus Export erfuerdert Chromium mat WebCodecs AudioEncoder.

## Notzen

- D'Ausgabe ass héicht (-8 bis ongeféier -4 LUFS) beherrscht, wäit iwwer normal Streaming Musek: Start mat engem Systemvolumen op d'mannst a vermeit laang Kopfhörer Sessiounen.
- Audio gëtt nëmmen am aktuellen Tabs Gedächtnis dekodéiert an ni eropgeladen.

## Lizenz & Kreditt

De Projetcode huet keng explizit Open-Source Lizenz; gebündelt lamejs / LAME ass LGPL-3.0 ⁇ kuckt THIRD_PARTY_NOTICES.md.

---

Fir méi Detailer, Screenshots an komplett Dokumentatioun kuckt [FULL Vereinfacht chinesesch README](../../../README.md)

