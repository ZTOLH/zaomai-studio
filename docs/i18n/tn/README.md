[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Browser Loudness Blaster

Motlhagisi wa mmino o o kwa godimo o o sa fetogeng, wa sebadi fela. Tsenya pina, tlhopha seelo sa maatla, mme o dire/tlosa sengwe le sengwe mo gae ka JavaScript DSP. Ga go na backend, ga go na uploads, ga go ikwadise ⁇ bula fela index.html.

## Dikarolo

- Maemo a mane a a tlhatlogang: Normal / Super / Pro Max / Firecracker Blast, e lebile -8.0 go ya go -3.5 LUFS
- Pure sample-level JavaScript DSP: EQ, drive, hard clip, tanh saturation, bit-crush, compression/limiting, BS.1770-4 loudness and true-peak normalization
- Ditsenngwateng: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max 300 MB / 10 min)
- Diforomo tsa thomelontle di le 7 (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), mmogo le sephuthelwana sa ZIP sa maemo a le 4 le papiso ya 1600×1200 PNG
- Dikarolo di le pedi tse di ageletsweng mo ditseleng tsa pontsho, tshwantshanyo ya A/B le diteko tse di itiretsweng tsa DSP/tlhagiso

## Simolola ka Bonako

Bula `index.html` mo Chrome/Edge 120+ kgotsa etela [live demo]{https://ztolh.github.io/zaomai-studio/}.
Tsenya pina kgotsa tlhopha pontsho, tlhopha seemo, tobetsa Start, bapisa A/B mme o romele ka tsela e o e tlhophileng.
Diteko tse di itirisang (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Ditlhokego

Sebatli sa segompieno (Chrome / Edge 120+ e a buelelwa); OGG Opus go romela ntle go tlhoka Chromium le WebCodecs AudioEncoder.

## Dintlha

- Modumo o kwa godimo (-8 go ya go -4 LUFS), go feta modumo wa mmino o o tlwaelegileng: simolola ka modumo o monnye mme o tile ditsebe tse di telele.
- Modumo o kwalwa fela mo mogopolong wa tab ya jaanong mme ga o ke o tsenngwa.

## Laesense & Dikadimo

Khoutu ya porojeke ga e na laesense ya motswedi o o bulegileng; lamejs / LAME ke LGPL-3.0 ⁇ bona THIRD_PARTY_NOTICES.md.

---

Go bona dintlha tse di oketsegileng, ditshwantsho tsa sekirini le ditokomane tsotlhe, bona [KGAOLO YA BOITHUTLHOGANYO YA Se-China e e Tletseng](../../../README.md)

