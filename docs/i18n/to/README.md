[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB — Browser Loudness Blaster - Ko e ngaahi fakangatangata 'o e browser

Ko ha faka'ata 'o e mo'ui, browser-only loud music generator. Drop ki he ngaahi takitaha, pick a intensity level, pea fai/export kotoa pe ko ia mei JavaScript DSP. No backend, no uploading, no login — ke tau index.html.

## Faka'aonga'i

- E fā ngaahi tu'unga faka'aonga'i: 'Oku ma'u / Super / Pro Max / Firecracker Blast, kuo fokotu'utu'u -8.0 ki he -3.5 LUFS
- Pure sample-level JavaScript DSP: EQ, drive, clip toʻomataʻu, tanh saturation, bit-crush, compressing / limiting, BS.1770-4 loudness mo e lelei taha pea mo e tuí
- Ko e ngaahi me'angaue 'oku faka'aonga'i ke fai ha audios, pea mo e ngaahi founga hange ko e MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (makehe 300 MB / 10 min)
- 7 ngaahi foomu 'o e hokohoko (WAV 16/24 / 32f, MP3, FLAC, OGG Opus, AIFF), pea mo ha 4-level ZIP bundle mo ha fakangatangata PNG 1.600 × 1200
- ʻE fā ngaahi fakangatangata demo synthesized, A / B sipinga mo e DSP automated/export tests

## Fakahingoa ʻo e Faʻahinga

Fakafuofua `index.html` ki he Chrome / Edge 120+ pe vakai ki he [live demo] (https://ztolh.github.io/zaomai-studio/).
Fakatupu 'i ha ngaahi mo'ui pe ke filifili ai ha demonstration, kikite ha tuonga, te u kaunga Start, fakangatangata A/B pea hoko atu ki he founga kuo ke fili.
Te u lava ke faka'aonga'i e ngaahi founga 'oku kau ai:
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Requirements

Browser Modern (Chrome / Edge 120+ fakangatangata); OGG Opus ko e hokohoko 'o e ngaahi me'a kuo pau ke Chromium mo WebCodecs AudioEncoder.

## Fakahinohino

- Ko e 'ofefine 'o Tupou (-8 ki he -4 LUFS), lahi ange mei he'ene ongo moʻui: fakahangatonu me he tuʻunga sipinga kuo pau ke maʻu pea tukuange ha ngaahi tataki headphones.
- Ko e audio kuo faka'aonga'i ia ki he me'angaue 'o e tapeta ko eni pe'ahi pea ʻikai te ne tukuange.

## Laiseni mo e ngaahi totongi

Ko e ngaahi me'angaue 'o e polokalama ko ha fakangatangata-fakatautolu; lamejs / LAME kuo tuku mai mo LGPL-3.0 — vakai THIRD_PARTY_NOTICES.md.

---

ʻI he ngaahi fakamatala lahi ange, screenshots mo e ngaahi tohi ngāue kotoa pē, vakai ki [Full Simplified Chinese README](../../../README.md)

