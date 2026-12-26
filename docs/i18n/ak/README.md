[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Browser Loudness Blaster

Ɔnwomenyinu generator a ɛwɔ hɔ ankasa, na ɛsen browser nko. Fa trace bi to mu, paw tumi krataa, na twe biribiara kɔ baabiara wɔ JavaScript DSP.

## Nneɛma a ɛwɔ hɔ

- Nnan a ɛrebɔ mu: Normal / Super / Pro Max / Firecracker Blast, a wɔaka no -8.0 kɔsi -3.5 LUFS
- JavaScript DSP a ɛwɔ nhwɛsodeɛ mu: EQ, drive, hard clip, tanh saturation, bit-crush, compression/limiting, BS.1770-4 loudness ne true-peak normalization
- Input: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (a ɛboro 300 MB / 10 min)
- 7 kɔtɔn no mpokyerɛ (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), ne 4 level ZIP bundle ne 1600×1200 comparison PNG
- Nkyerεkyerεmu nnwinnadeε mmienu a wɔayɛ ho sintese, A/B nsεm ne DSP/ntwam no nsɔhwɛ a εnyεn atom

## Ahyɛase a Ɛtwa Ntɛm

Bue `index.html` wɔ Chrome / Edge 120+ anaa kɔ [live demo](https://ztolh.github.io/zaomai-studio/).
Fa trace bi to hɔ anaa paw demo, paw level, ka Start, fa toto A/B na yi kɔ wo mpontuo no mu.
Nnansa a wɔhwɛ kwan sɛ ɛbɛkɔ so no
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Nsεm a wɔde di dwuma

Nhwehwɛmufo a wɔwɔ hɔ nnɛ (Chrome / Edge 120+ na wɔhyɛ ho nkuran); OGG Opus de kɔyɛ adwuma no hwehwɛ Chromium a ɛwɔ WebCodecs AudioEncoder.

## Nkrataa ahodoɔ a etwa sɛ yɛhyehyɛ

- Wɔhyɛ tumi a ɛrebɔ no so ma (-8 kosi -4 LUFS), a ɛboro nnwom a wɔtaa di dwuma no koraa: fi ase wɔ nhyehyɛe no volume mu a ɛnka hwee na twe wo ho fi headphone dwumadi tenten ho.
- Wɔtwetwe audio no wɔ ɛnnɛ tab no nkaebea mu nko na wontumi mfa so da.

## Adwumayɛ ho agyinatuo ne nkontaabu

Nhyehyɛe no din nni nhinasoɔ biara; lamejs / LAME a wɔakyekyere no yɛ LGPL-3.0 ⁇ hwɛ THIRD_PARTY_NOTICES.md.

---

Sɛ wopɛ nsɛm pii a ɛfa screenshots ne documentation nyinaa ho a, hwɛ [Chinafo Akenkan a Wɔahyɛ no Fɛ](../../../README.md)

