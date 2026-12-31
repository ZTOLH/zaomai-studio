[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Browser Loudness Blaster

Generator ciùil àrd gu tur stàiteach, a-mhàin airson brabhsair. Cuir a-steach slighe, tagh ìre dian, agus dèan / às-mhalairt a h-uile dad gu h-ionadail le DSP JavaScript. Chan eil cùl-taic, gun luchdachadh suas, gun logadh a-steach ⁇ dìreach fosgail index.html.

## Feartan

- Ceithir ìrean àrdachaidh: Normal / Super / Pro Max / Firecracker Blast, ag amas air -8.0 gu -3.5 LUFS
- DSP JavaScript ìre-sampaill fìor: EQ, draibhear, clip cruaidh, sàsachd tanh, briseadh beag, brùthadh / cuingealachadh, BS.1770-4 loudness agus àbhachdas fìor-àrd
- Inntrigeadh: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max 300 MB / 10 mionaidean)
- 7 cruthan às-mhalairt (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), a bharrachd air bundle ZIP 4-ìre agus coimeas 1600 × 1200 PNG
- Dà shlighean demo synthesized a chaidh a thogail ann, coimeas A / B agus deuchainnean DSP / às-mhalairt fèin-ghluasadach

## Tòisich luath

Fosgail `index.html` ann an Chrome / Edge 120+ no tadhal air [demo beò] (https://ztolh.github.io/zaomai-studio/).
Cuir a-steach trac no tagh demo, tagh ìre, cliog air Tòisich, coimeas A / B agus às-mhalairt anns an cruth a thaghas tu.
Deuchainnean fèin-ghluasadach (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Riatanasan

Brabhsair ùr-nodha (Chrome / Edge 120+ air a mholadh); tha feum aig às-mhalairt OGG Opus Chromium le WebCodecs AudioEncoder.

## Notaichean

- Tha toradh air a mhaighstireachd gu àrd (-8 gu mu -4 LUFS), fada nas àirde na ceòl sruthadh àbhaisteach: tòisich le tomhas siostam aig a 'char as lugha agus seiseanan fada fònaichean-cluaise a sheachnadh.
- Chan eil fuaim air a dheasbad ach ann am cuimhne an clàr-taice làithreach agus cha deach a luchdachadh suas.

## Cead & Crìdean

Chan eil cead stòr fosgailte soilleir aig còd a 'phròiseict; tha lamejs / LAME air a chuir còmhla LGPL-3.0 ⁇ faic THIRD_PARTY_NOTICES.md.

---

Airson tuilleadh mionaideach, dealbh-sgrìn agus sgrìobhainn iomlan, faic an [Còmhlan le bhith a 'leughadh Sìneach sìmplidh](../../../README.md)

