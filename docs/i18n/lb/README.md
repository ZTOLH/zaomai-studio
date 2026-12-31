[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Browser Loudness Blaster

E reng statesche, Browser-only lauter Musek Generator. Drop an engem Track, wielt en Intensitéit Niveau, a render / exportéieren alles lokal mat JavaScript DSP. Keng Backend, keng Uploads, kee Login ⁇ just oppen index.html.

## Features

- Véier Eskalatiounsniveauen: Normal / Super / Pro Max / Firecracker Blast, Zil -8.0 bis -3.5 LUFS
- Pure Sample-Level JavaScript DSP: EQ, Drive, Hard Clip, Tanh Sättigung, Bit-Crush, Kompressioun/Limitéierung, BS.1770-4 Lautstärke an True-Peak Normaliséierung
- Inputs: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max 300 MB / 10 min)
- 7 Exportformate (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), plus e 4-Niveau ZIP Bundle an eng 1600 × 1200 Verglach PNG
- Zwee integréiert synthetiséiert Demo Tracks, A / B Verglach an automatiséiert DSP / Export Tester

## Schnell Start

Open `index.html` an Chrome / Edge 120+ oder besicht d' [live demo] ((https://ztolh.github.io/zaomai-studio/).
Drop an engem Track oder wielt eng Demo, wielt e Niveau, klickt Start, vergläicht A / B an exportéieren an Ärem gewielte Format.
Automatiséiert Tester (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## D'Erfuerderunge

Modern Browser (Chrome / Edge 120+ recommandéiert); OGG Opus Export erfuerdert Chromium mat WebCodecs AudioEncoder.

## Notzen

- D'Ausgabe gëtt haart gemastert (-8 bis ongeféier -4 LUFS), wäit iwwer normal Streaming Musek: ufänken mat Systemvolumen op Minimum a vermeiden laang Kopfhörer Sessiounen.
- Audio gëtt nëmmen am Erënnerung vum aktuellen Tab dekodéiert an ni eropgeluede.

## Lizenz & Kreditt

De Projet Code huet keng explizit Open-Source Lizenz; gebündelt lamejs / LAME ass LGPL-3.0 ⁇ kuckt THIRD_PARTY_NOTICES.md.

---

Fir méi Detailer, Screenshots an komplett Dokumentatioun kuckt [FULL Vereinfacht chinesesch README](../../../README.md)

