[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# N: ZAOMAI LAB — Browser Loudness Blaster

N: Famaranana mampiditra sy fahalalam-baovina amin'ny browser. Tsy dia mampiditra ny fahalalam-baovina, ny fahalalam-baovina, ny fahalalam-baovina, ny fahalalam-baovina — dia nandritra ny fahalalam-baovina amin'ny JavaScript DSP. Tsy dia mampiditra ny fahalalam-baovina, ny fahalalam-baovina, ny fahalalam-baovina — dia nandritra ny index.html.

## Endri-javatra

- N: Ny fahalalam-baovina dia mampiditra ny fahalalam-baovina: Normal / Super / Pro Max / Firecracker Blast, dia nandritra ny -8.0 ary -3.5 LUFS
- N: Famaranana mampiditra ny fahalalam-baovina amin'ny fahalalam-baovina: EQ, drive, hard clip, tanh saturation, bit-crush, compression/limiting, BS.1770-4 loudness sy true-peak normalization
- N: Famaranana: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max 300 MB / 10 min)
- N: 7 fahalalam-baovina (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), ny 4-level ZIP bundle ary ny comparison PNG 1600×1200
- N: Ny fahalalam-baovina dia mampiditra ny fahalalam-baovina sy ny fahalalam-baovina, A/B comparison ary ny fahalalam-baovina amin'ny fahalalam-baovina sy ny fahalalam-baovina.

## Manomboka haingana

Famaranana `index.html` anaty Chrome / Edge 120+ ao amin’ny [demo fahatongavana](https://ztolh.github.io/zaomai-studio/).
Famaranana ny fahalalam-baovana sy mampiasa ny demo, mampiditra ny fahalalam, dia tsy nandritra ny fahalalam, ary mampiavaka ny fahalalam A/B ary mampiavaka anaty format.
Famaranana ny tontolo (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Fepetra takiana

Browser maraina (Chrome / Edge 120+ dia nandritra); OGG Opus dia tsy mampiditra ny Chromium sy WebCodecs AudioEncoder.

## Fanamarihana

- Ny fahalalam dia nandritra ny fahalalam (−8 ka −4 LUFS), dia nandritra ny fahalalam fahatongavana: nandritra ny fahalalam anaty fahalalam sy nandritra ny fahalalam fahatongavana.
- Ny fahalalam dia nandritra anaty fahalalam ny fahalalam sy tsy nandritra ny fahalalam.

## Fahazoan-dàlana sy trosa

Ny kodin’ny fahalalam dia tsy mampiditra ny lisana open-source; ny lamejs / LAME dia LGPL-3.0 — vitsy THIRD_PARTY_NOTICES.md.

---

Raha mila tsipiriany bebe kokoa, sary sy antontan-taratasy feno dia jereo ny [Famakiana feno amin'ny teny sinoa tsotra](../../../README.md)

