[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Blaster Loudness Browser

Generator ciùil dìreach staitigeach, brabhsair-a-mhàin àrd. Cuir a-steach slighe, tagh ìre dian, agus a thoirt seachad / às-mhalairt a h-uile dad gu h-ionadail le JavaScript DSP. Chan eil cùl-taic, gun luchdachadh suas, gun logadh a-steach ⁇ dìreach fosgladh index.html.

## Feartan

- Ceithir ìrean a 'sìoradh: Normal / Super / Pro Max / Firecracker Blast, ag amas air -8.0 gu -3.5 LUFS
- DSP JavaScript ìre sampall fìor: EQ, draibhear, clip cruaidh, teannadh tanh, bit-crush, cumadh/riomantas, BS.1770-4 àrd-ùrlar agus àbhaistadh fìor-chruinn
- Inbhean: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max 300 MB / 10 min)
- 7 cruth às-mhalairt (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), a bharrachd air pacaid ZIP 4 ìre agus PNG coimeas 1600 × 1200
- Dà tràcaid taisbeanaidh sintiseach a-steach, coimeas A / B agus deuchainnean DSP / às-mhalairt fèin-ghluasadach

## Tòisich luath

Fosgail `index.html` ann an Chrome / Edge 120+ no tadhal air [deama beò](https://ztolh.github.io/zaomai-studio/).
Cuir a-steach slighe no tagh demo, tagh ìre, cliog Start, coimeas A / B agus às-mhalairt ann an cruth agad a thaghadh.
Teistean air an toradh a 'cheartachadh
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Riatanasan

Brabhsair ùr-nodha (Chrome / Edge 120 + air a mholadh); OGG Opus às-mhalairt a 'feumail Chromium le WebCodecs AudioEncoder.

## Notaichean

- Tha toradh air a bhith air a mhaighstir gu fòcail (-8 gu timcheall air -4 LUFS), fada nas àirde na ceòl sruthadh àbhaisteach: tòisich le uimhleachd an t-siostam aig a 'chùis agus seachnadh seisean headphone fada.
- Tha claisneachd air a de-chòdadh ach ann an cuimhne an tab gnàthach agus cha tèid a luchdachadh suas.

## Cead & Crìdean

Chan eil cead fosgailte soilleir aig còd pròiseact; tha lamejs / LAME air a lìonadh LGPL-3.0 ⁇ faic THIRD_PARTY_NOTICES.md.

---

Airson tuilleadh mionaideach, dealbh-sgrìn agus sgrìobhainn iomlan, faic an [Còmhlan le bhith a 'leughadh Sìneach sìmplidh](../../../README.md)

