[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Browser Hljós Blaster

Reint stöðugur, aðeins vafra hátt tónlistarframleiðandi. Drop í spor, velja hávegistig og render / útflutningur allt staðbundinn með JavaScript DSP. Engin baksíðun, engin uppfærslur, engin innritun ⁇ bara opna index.html.

## Líkleikar

- Fjórir stigar: Normál / Super / Pro Max / Firecracker Blast, miða á -8,0 til -3,5 LUFS
- Reint JavaScript DSP á sýnishæfni: EQ, stýri, harðklippur, þétting á tanh, bit-crush, þrýstingu/mörkun, BS.1770-4 hávaða og sannar hæðstefnun
- Útgangar: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (stærri 300 MB / 10 min)
- 7 útflutningsgögn (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), auk 4 stigs ZIP-pakka og 1600 × 1200 samanburðar PNG
- Tveir innbyggðar samsettar sýningarspurðir, A/B samanburður og sjálfvirkar DSP/útflutningstætur

## Hraða byrjun

Opna `index.html` í Chrome / Edge 120+ eða heimsækja [live demo](https://ztolh.github.io/zaomai-studio/).
Læt inn spor eða velja sýningarmynd, veldu stig, smelltu á Start, samanburð A / B og útflutningur í valið sniði.
Tæknir (núður 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Þörf

Nútímalegur vafra (Chrome / Edge 120+ mælt með); OGG Opus útflutningur krefst Chromium með WebCodecs AudioEncoder.

## Viðskiptablaði

- Útgangurinn er yfirleitt hátt (-8 til um -4 LUFS), langt ofar en venjuleg straum tónlist: byrja með lágmarks hljóðhæð kerfisins og forðast langa heyrnartíma.
- Hljóð er afkóðað aðeins í minni núverandi greinar og aldrei hlaðið upp.

## Leyfingar og lán

Verkefniskóði hefur engin augljós opinn kjarnorð leyfi; bundlaður lamejs / LAME er LGPL-3.0 ⁇ sjá THIRD_PARTY_NOTICES.md.

---

Til að fá nánari upplýsingar, skjáskot og fullri heimildir sjá [Fullur einfaldur kínverski README](../../../README.md)

