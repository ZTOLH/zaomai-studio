[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Browser Loudness Blaster

Ke sethala sa mmino se se nang le modumo o montsi, se se dirang gore go nne thata go bala mo browser. Tsaya pina, tlhopha maemo a maatla, mme o dirise/rekisetsa sengwe le sengwe kwa lefelong la gago ka JavaScript DSP. Ga go na bogodimo jwa morago, ga go na ditsenngwateng, ga go tsenelelo ⁇ bula index.html fela.

## Dikarolo

- Dipalo tse nnè tsa go tlhatloga: Normal / Super / Pro Max / Firecracker Blast, e lebile -8.0 go ya go -3.5 LUFS
- DSP ya JavaScript e e phepa ya maemo a sampole: EQ, drive, hard clip, tanh saturation, bit-crush, compression/limiting, BS.1770-4 loudness le true peak normalization
- Ditsenngwateng: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max 300 MB / 10 min)
- Mekgwa e le supa ya go romela kwa ntle (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), go tlaleletsa mo sephuthelwaneng sa maemo a le manè sa ZIP le PNG ya tshwantshanyo ya 1600×1200
- Ditsela tse pedi tsa go bontsha tse di dirilweng ka thulaganyo, papiso ya A/B le diteko tsa DSP/kgwebo e e itiretsweng

## Simolola ka Bonako

Bula `index.html` mo Chrome / Edge 120+ kgotsa etela [demo e e tshelang](https://ztolh.github.io/zaomai-studio/).
Tsenya pina kgotsa tlhopha demo, tlhopha maemo, tobetsa Start, bapisa A/B le go romela kwa ntle ka mokgwa o o o tlhophileng.
Diteko tse di itirisang (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Ditlhokego

Sebatli sa segompieno (Chrome / Edge 120+ se a buelelwa); OGG Opus e romela kwa ntle go tlhoka Chromium le WebCodecs AudioEncoder.

## Dintlha

- Go ntsha ga yone go dirwa ka modumo o mogolo (-8 go ya go -4 LUFS), o o kwa godimo thata ga mmino wa go gasa o o tlwaelegileng: simolola ka modumo wa thulaganyo o o kwa tlase mme o tile ditsebe tse di telele.
- Audio e kwalololwa fela mo mogopolong wa tab ya gone jaanong mme ga e ise e tsenngwe.

## Laesense & Dikadimo

Khoutu ya porojeke ga e na laesense ya motswedi o o bulegileng; lamejs / LAME e e kopaneng ke LGPL-3.0 ⁇ bona THIRD_PARTY_NOTICES.md.

---

Go bona dintlha tse di oketsegileng, ditshwantsho tsa sekirini le ditokomane tsotlhe, bona [KGAOLO YA BOITHUTLHOGANYO YA Se-China e e Tletseng](../../../README.md)

