[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB Browser Loudness Blaster

Static, browser-only loud music generator. Fa track bi to hɔ, fa intensity level, na yɛ/ export biribiara wɔ baabi a wowɔ no ne JavaScript DSP.

## Nneɛma a ɛwɔ hɔ

- Nnan a ɛretrɛw: Normal / Super / Pro Max / Firecracker Blast, a wɔhwɛ -8.0 kɔsi -3.5 LUFS
- Pure sample-level JavaScript DSP: EQ, drive, hard clip, tanh saturation, bit-crush, compression/limiting, BS.1770-4 loudness and true-peak normalization
- Inputs: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max 300 MB / 10 min)
- 7 export formats (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), plus a 4-level ZIP bundle and a 1600×1200 comparison PNG
- Abɔdeɛ a wɔde yɛ nhwehwɛmu no mu mmienu, A/B ntotoho ne DSP/export nsɔhwɛ a wɔabɔ no so

## Ahyɛase a Ɛtwa Ntɛm

Bue `index.html` wɔ Chrome / Edge 120+ anaa kɔ [live demo](https://ztolh.github.io/zaomai-studio/).
Fa wo nnwom no bi to hɔ anaa fa demo, na yi level no, na mia Start, fa A/B toto ho na fa di dwuma wɔ ɔkwan a woayi so.
Automated tests (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Nsεm a wɔde di dwuma

Modern browser (Chrome / Edge 120+ recommended); OGG Opus export hia Chromium ne WebCodecs AudioEncoder.

## Nkrataa ahodoɔ a etwa sɛ yɛhyehyɛ

- Nsuo a wͻde bεto gua no yε den (-8 εbεyε -4 LUFS), aboro nea wͻtaa de to nnwom so: fi ase bere a w'ayi system volume ano kakra na yi wͻn ano firi earphone ho nna tenten.
- Wɔkyerɛ nsɛm a ɛwɔ so no ase wɔ tab a ɛwɔ hɔ seesei no nkae mu na wɔnfa ntoo so da.

## Adwumayɛ ho agyinatuo ne nkontaabu

Project code nni open-source tumi krataa a ɛda adi pefee; bundled lamejs / LAME yɛ LGPL-3.0 — hwɛ THIRD_PARTY_NOTICES.md.

---

Sɛ wopɛ nsɛm pii a ɛfa screenshots ne documentation nyinaa ho a, hwɛ [Chinafo Akenkan a Wɔahyɛ no Fɛ](../../../README.md)

