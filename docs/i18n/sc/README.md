[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Browser Loudness Blaster (Funtzionadore de sa lestresa de su navigadore)

Unu generadore de mùsica forte, istàticu e solu pro su navigadore. Ingrese una pista, isseberare unu livellu de intensidade, e renderize/esportare totu in manera locale cun JavaScript DSP. No backend, no uploads, no login ⁇ abera a manera lìbera index.html.

## Caraterìsticas

- Bator livellos de creschimentu: Normal / Super / Pro Max / Firecracker Blast, puntamentu dae -8.0 a -3.5 LUFS
- DSP JavaScript a livellu de campione puru: EQ, drive, hard clip, tanh saturation, bit-crush, cumpressione/limitatzione, BS.1770-4 loudness e normalizatzione true-peak
- Input: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (màssimu 300 MB / 10 minutos)
- 7 formatos de esportatzione (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), prus unu bundle ZIP a 4 livellos e una cumparàntzia PNG 1600×1200
- Duas trassas de dimostrazione sintetizadas integradas, cunfrontu A/B e test automatizados DSP/export

## Comintzu de s'isperimentu

Aperta `index.html` in Chrome / Edge 120+ o visita sa dimostrazione [live demo] (https://ztolh.github.io/zaomai-studio/).
Iscadide unu track o iscelte una dimostrazione, iscelte unu livellu, cliccate in Acomintzare, cunfronta A/B e esportade in su formadu de sa scelta.
Isperimentos automatizados (Nodu 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Requisitos

Modernu navigadore (Chrome / Edge 120+ racumandadu); OGG Opus esportatzione rechedet Chromium cun WebCodecs AudioEncoder.

## Notas

- Sa essida est masterizada a sonu mannu (-8 a belle -4 LUFS), meda prus artu de sa mùsica de trasmissione normale: cumintzare cun su volùmene de sistema a su mìnimu e evitare sessiones longas cun sas auriculares.
- S'àudio est decodificadu petzi in sa memòria de s'impostazione currente e mai carrigadu.

## Licèntzia e creditos

Su còdighe de su progetu no tenet peruna lissèntzia lìbera; lamejs / LAME est bundled LGPL-3.0 ⁇ bidet THIRD_PARTY_NOTICES.md.

---

Pro prus detàllios, iscranes e documentatzione cumpleta, agatare su [Completa Lìtera de su chinesu simplificadu](../../../README.md)

