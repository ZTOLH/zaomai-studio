[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB — Browser Loudness Blaster

E purer statisch, browser-geféierter Läschmusikgenerator. Stëmmen e Spëtz, wëlle e Intensität, an renderen/ëmportéieren all d'Wëssenschaft lokal mat JavaScript DSP. Kei Backend, kei Uploads, kei Login — einfach index.html ouffënnen.

## Features

- Vier stäerker werdende Stufe: Normal / Super / Pro Max / Firecracker Blast, fir -8.0 bis -3.5 LUFS
- Purer Sample-Ebene JavaScript DSP: EQ, Drive, hard clip, tanh Sättigung, Bit-Crush, Kompression/Limitierung, BS.1770-4 Läschmässigkeit an echte-Peak-Normalisierung
- Eingabes: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max 300 MB / 10 min)
- 7 Exportformat (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), plus e 4-Stufe ZIP-Paket an e 1600×1200 Vergleichs-PNG
- Zwei internen synthetisierten Demo-Spëtz, A/B-Vergleich an automatiséiert DSP/Export-Test

## Schnell Start

Oppen `index.html` an Chrome / Edge 120+ oder besichtigen d' [live demo](https://ztolh.github.io/zaomai-studio/).
D'Wäschte e Track of wäi d' Demo, wähle e Niveau, klick "Start", vergleiche A/B an exportéier iwwer d'gewëllt Format.
Automatiséiert Test (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## D'Erfuerderunge

Modern browser (Chrome / Edge 120+ empfohlen); OGG Opus Export braucht Chromium mat WebCodecs AudioEncoder.

## Notzen

- D'Output sinn kuerz (–8 bis ca. –4 LUFS), weit höfere als normaale Streammusik: beginn mit d'Systemlautstärke an der Minimale an vermeide lang an Héiflëtze.
- D'Audio gëtt nur déi aktuell Tab-Memory dekodéiert an wëssert nie hochgeladen.

## Lizenz & Kreditt

D'Projektcode huet kee explizit open-source Lizenz; d'bundle lamejs / LAME ass LGPL-3.0 — siehe THIRD_PARTY_NOTICES.md.

---

Fir méi Detailer, Screenshots an komplett Dokumentatioun kuckt [FULL Vereinfacht chinesesch README](../../../README.md)

