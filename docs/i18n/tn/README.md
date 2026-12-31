[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB — Sebatli sa Lentswe le le kwa Godimo

A hloekileng static, sebatli-feela mmino o phahameng jenereithara. Latlhela pina, tlhopha selekanyo sa maatla, mme o ranole/romele sengwe le sengwe kwa ntle mo lefelong la gaeno ka JavaScript DSP. Ga go na backend, ga go na go laisa, ga go na go tsena — bula fela index.html.

## Dikarolo

- Dintlha tse nne tse di tlhatlogang: Normal / Super / Pro Max / Firecracker Blast, e lebile -8.0 go ya go -3.5 LUFS
- DSP ya maemo a sampole e e itshekileng ya JavaScript: EQ, drive, hard clip, tanh saturation, bit-crush, compression/limiting, BS.1770-4 loudness le true-peak normalization
- Ditsenngwateng: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (bogolo jwa 300 MB / 10 min)
- Diforomo tsa thomelontle di le 7 (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), mmogo le sephuthelwana sa ZIP sa maemo a le 4 le papiso ya 1600×1200 PNG
- Dikarolo tse pedi tsa go dira dipina, A/B comparison le DSP/export tests

## Simolola ka Bonako

Bula `index.html` mo Chrome / Edge 120+ kgotsa etela [live demo]{\displaystyle \mathbb {https://ztolh.github.io/zaomai-studio/} }).
Tsenya pina kgotsa tlhopha pontsho, tlhopha maemo, tobetsa Start, bapisa A/B mme o romele ka mokgwa o o o tlhophileng.
Diteko tse di itirisang (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Ditlhokego

Sebatli sa segompieno (Chrome / Edge 120+ e a buelelwa); OGG Opus ya go romela ntle e tlhoka Chromium le WebCodecs AudioEncoder.

## Dintlha

- Go gatisiwa go kwa godimo (-8 go ya go -4 LUFS), go feta mmino o o tlwaelegileng: simolola ka modumo wa thulaganyo e le kwa tlase mme o tile dithelefono tse di telele.
- Modumo o kwalwa fela mo mogopolong wa tab ya jaanong mme ga o tsenyelediwe.

## Laesense & Dikadimo

Khoutu ya porojeke ga e na laesense e e tlhamaletseng ya motswedi o o bulegileng; di-lamejs tse di kopantsweng / LAME ke LGPL-3.0 — bona DIKITSISO_TSA_MOTLHOKO_WA_BORARO.md.

---

Go bona dintlha tse di oketsegileng, ditshwantsho tsa sekirini le ditokomane tsotlhe, bona [KGAOLO YA BOITHUTLHOGANYO YA Se-China e e Tletseng](../../../README.md)

