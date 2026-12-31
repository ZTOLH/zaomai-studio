[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Browser Loudness Blaster

Një gjenerator muzikë i pastër statik, vetëm në shfletues. Lërini një këngë, zgjidhni një nivel intensiteti dhe renderojeni / eksportohuni gjithçka lokalisht me JavaScript DSP. Jo mbrapa, jo ngarkim, asnjë hyrje ⁇ thjesht hapni index.html.

## Karakteristikat

- Katër nivele në rritje: Normal / Super / Pro Max / Firecracker Blast, duke synuar -8.0 deri në -3.5 LUFS
- DSP JavaScript i pastër në nivelin e mostrës: EQ, disk, klip i vështirë, saturim i tanh, bit-crush, kompressione/limitim, BS.1770-4 lartësi dhe normalizimi i pikit të vërtetë
- Input: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (maksimal 300 MB / 10 min)
- 7 format eksport (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), plus një paketë 4 nivele ZIP dhe një paragjykim 1600×1200 PNG
- Dy pista demo të sintetizuar të integruar, krahasim A/B dhe teste automatike DSP/eksport

## Filloni shpejt

Hapni `index.html` në Chrome / Edge 120+ ose vizitoni [demo live](https://ztolh.github.io/zaomai-studio/).
Lëroni një këngë ose zgjidhni një demo, zgjidhni një nivel, klikoni Start, krahasoni A / B dhe eksportohuni në formatin e zgjedhur.
Testet e automatizuara (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Kërkesat

Shfletuesi modern (Chrome / Edge 120+ rekomandohet); OGG Opus eksport kërkon Chromium me WebCodecs AudioEncoder.

## Notat

- Prodhimi është i dominuar me zë të lartë (-8 deri në rreth -4 LUFS), shumë më lart se muzika normale e transmetimit: filloni me vëllim minimal të sistemit dhe shmangni seancat e gjata të dëgjuesve.
- Audio është dekoduar vetëm në kujtesën e tabës aktuale dhe kurrë nuk u ngarkua.

## Licenca & Kredite

Kodi i projektit nuk ka licencë të hapur të qarta; lamejs / LAME është LGPL-3.0 ⁇ shiko THIRD_PARTY_NOTICES.md

---

Për më shumë detaje, fotografi të ekranit dhe dokumentim të plotë, shihni [README e plotë i Shqipërisë së Shqipshme](../../../README.md)

