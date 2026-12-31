[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB — Browser Loudness Blaster

E pèrse stætich, browser-geleide lawe muziek generator. Drii in ‘n spoor, kies ‘n intensiteit, en render/eksport alles lokal mei JavaScript DSP. Gein backend, gein uploads, gein login — net open index.html.

## Funksjes

- Gie vier oplopende niveaus: Normal / Super / Pro Max / Firecracker Blast, gegeven -8.0 te -3.5 LUFS
- Pèrse sample-niveau JavaScript DSP: EQ, drive, hard clip, tanh saturatie, bit-crush, kompresie/limiting, BS.1770-4 lawe en true-peak normalisatie
- Inpunte: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max 300 MB / 10 min)
- 7 eksportformate (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), pluus ‘n 4-niveau ZIP bundel en ‘n 1600×1200 vergelijk PNG
- Twaòe inbouwde gesimuleerde demo sporen, A/B vergelijk en automaats DSP/eksport testen

## Snelstart

Oer `index.html` in Chrome / Edge 120+ of besjier de [live demo](https://ztolh.github.io/zaomai-studio/).
Drii in ‘n track of kies ‘n demo, kies ‘n level, klik Start, vergelijk A/B en export in jouw gekoarte formaat.
Automateerde test (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Fersiken

Moderne browser (Chrome / Edge 120+ raadpleeg); OGG Opus export oonderljeit Chromium mei WebCodecs AudioEncoder.

## Notysje

- Output is geëmporteerd hard (-8 oant oonder -4 LUFS), veur bove de normale streaming muziek: begin met systeemvolume op minimum en vermy lang headphone sessies.
- Audio is decodeerd sjeer in de hiel memory vaan de hiel tab en nooit geupload.

## Lisinsje en tankbewiis

Projectkode heet geen eksplisit open-source licentie; bundelde lamejs / LAME is LGPL-3.0 — zie THIRD_PARTY_NOTICES.md.

---

Foar mear details, skermfoljekopyen en folsleine dokumintaasje sjoch de [Folslein ienfâldich Sjineesk READMEName](../../../README.md)

