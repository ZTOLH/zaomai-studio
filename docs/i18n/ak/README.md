[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Browser Loudness Blaster

Static, browser-only loud music generator. Drop in a track, pick an intensity level, and render/export everything locally with JavaScript DSP. No backend, no uploads, no login ⁇ just open index.html.

## Nneɛma a ɛwɔ hɔ

- Nnan a ɛretrɛw: Normal / Super / Pro Max / Firecracker Blast, a wɔhwɛ -8.0 kɔsi -3.5 LUFS
- Pure sample-level JavaScript DSP: EQ, drive, hard clip, tanh saturation, bit-crush, compression/limiting, BS.1770-4 loudness and true-peak normalization
- Inputs: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max 300 MB / 10 min)
- 7 export formats (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), plus a 4-level ZIP bundle and a 1600×1200 comparison PNG
- Nkyerεkyerεmu nnwom a wͻde wͻn ho mu, A/B ntotoho ne DSP/export nsɔhwɛ

## Ahyɛase a Ɛtwa Ntɛm

Bue `index.html` wɔ Chrome / Edge 120+ mu anaa kɔ [live demo] no so.
To dwom bi anaa paw demo, paw level, na mia Start, fa toto A/B ho na yi wɔ wo mpuntuo a wopɛ mu.
Automated tests (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Nsεm a wɔde di dwuma

Modern browser (Chrome / Edge 120+ recommended); OGG Opus export hia Chromium ne WebCodecs AudioEncoder.

## Nkrataa ahodoɔ a etwa sɛ yɛhyehyɛ

- Nsuo a w'ayi no yɛ den (-8 to about -4 LUFS), nea ɛboro nnwom a w'ate no so koraa: hyɛ ase wɔ system volume a ɛnnyɛ den na kwati earphone sessions tenten.
- Audio no yɛ dekode wɔ mprenpren tab no nkae mu na ɛnto da.

## Adwumayɛ ho agyinatuo ne nkontaabu

Nhyehyɛe no nkyerɛwee nni tumi krataa a emu da hɔ; lamejs / LAME no yɛ LGPL-3.0 ⁇ hwɛ THIRD_PARTY_NOTICES.md.

---

Sɛ wopɛ nsɛm pii a ɛfa screenshots ne documentation nyinaa ho a, hwɛ [Chinafo Akenkan a Wɔahyɛ no Fɛ](../../../README.md)

