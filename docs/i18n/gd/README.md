[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB - Brabhsair Loudness Blaster

Gineadair ciùil àrd dìreach statach, brabhsair-a-mhàin. Gabh a-steach slighe, tagh ìre dian, agus thoir seachad / às-mhalairt a h-uile càil gu h-ionadail le JavaScript DSP. Gun backend, gun luchdachadh suas, gun logadh a-steach - dìreach fosgail index.html.

## Feartan

- Ceithir ìrean àrdachaidh: Normal / Super / Pro Max / Firecracker Blast, ag amas air -8.0 gu -3.5 LUFS
- Sampall fìor-ghlan JavaScript DSP DSP: EQ, draibheadh, criomag chruaidh, sùghaidh tanh, bit-crush, teannachadh/cuingealachadh, neart BS.1770-4 agus gnàthachadh fìor stùc
- Cuir a-steach: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (300 MB / 10 mion aig a’ char as àirde)
- 7 cruthan às-mhalairt (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), a bharrachd air pasgan ZIP 4-ìre agus coimeas 1600 × 1200 PNG
- Dà shlighe demo synthesized aonaichte, coimeas A/B agus deuchainnean fèin-ghluasadach DSP/às-mhalairt

## Tòisich luath

Fosgail `index.html` ann an Chrome / Edge 120+ no tadhal air an [demo beò] (https://ztolh.github.io/zaomai-studio/).
Thig a-steach slighe no tagh demo, tagh ìre, cliog Tòisich, dèan coimeas eadar A/B agus às-mhalairt anns a’ chruth a thagh thu.
Deuchainnean fèin-ghluasadach (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Riatanasan

Brabhsair ùr-nodha (Chrome / Edge 120+ air a mholadh); Feumaidh às-mhalairt OGG Opus Chromium le WebCodecs AudioEncoder.

## Notaichean

- Tha toradh air a mhaighstireachd àrd (-8 gu timcheall air -4 LUFS), fada os cionn ceòl sruthadh àbhaisteach: tòisich le meud an t-siostaim aig a’ char as lugha agus seachain seiseanan headphone fada.
- Chan eil claisneachd air a chòdachadh ach ann an cuimhne an taba gnàthach agus cha tèid a luchdachadh suas gu bràth.

## Cead & Crìdean

Chan eil cead stòr fosgailte soilleir aig còd pròiseict; Lamejs cuachta / LAME is LGPL-3.0 - faic THIRD_PARTY_NOTICES.md.

---

Airson tuilleadh mionaideach, dealbh-sgrìn agus sgrìobhainn iomlan, faic an [Còmhlan le bhith a 'leughadh Sìneach sìmplidh](../../../README.md)

