[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Browser Loudness Blaster

O se mama static, browser-na leotele musika afi. Faapau i totonu o se ala, filifili se tulaga malosi, ma tuuina / auina atu i fafo mea uma i le lotoifale ma DSP JavaScript. E leai se backend, e leai uploads, e leai se login ⁇ na tatala index.html.

## Vaega

- E fa tulaga faateleina: Masani / maoae / Faa Max / Firecracker Faapapa, sini -8.0 e -3.5 LUFS
- Pure faataitaiga-tulaga JavaScript DSP: EQ, taavale, faigata kilipa, tanh faatumuina, bit-lolomiina, compression / faatapulaaina, BS.1770-4 loudness ma normalization tumutumu moni
- Faʻamatalaga: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (maualuga 300 MB / 10 min)
- 7 auina atu i fafo faatulagaga (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), faaopoopo a 4-tulaga fusi ZIP ma se 1600 × 1200 faatusatusaga PNG
- Lua fausia-i synthesized demo ala, A / B faatusatusaga ma otometi DSP / auina atu i fafo tofotofoga

## Amata vave

Tatala le `index.html` i le Chrome / Edge 120+ pe asiasi i le [live demo] ((https://ztolh.github.io/zaomai-studio/).
Faʻapipiʻi se ala poʻo le filifilia o se faʻataʻitaʻiga, filifili se tulaga, kiliki Amata, faʻatusatusa A / B ma auina atu i fafo i lau filifiliga filifilia.
Suʻega otometi (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Manaoga

Faʻafouga faʻaonaponei (Chrome / Edge 120+ fautuaina); OGG Opus auina atu i fafo manaʻomia Chromium ma WebCodecs AudioEncoder.

## Faʻamatalaga

- O le galuega faatino o loo pulea leotele (-8 e uiga i -4 LUFS), e sili atu nai lo musika tafe masani: amata ma faiga voluma i maualalo ma aloese mai sauniga headphone umi.
- O le leo e na o le manatuaina i le tab o loo iai nei ma e lē toe lafoina mai.

## Laisene & Faaunetupe

O le poloketi code e leai se faʻamatalaga manino o laisene tatala; lamejs / LAME ua tuʻufaʻatasia LGPL-3.0 ⁇ vaʻai THIRD_PARTY_NOTICES.md.

---

Mo nisi faamatalaga, screenshots ma pepa aloaia atoa, vaai i le [Faitau atoa o le gagana Saina ua faafaigofieina](../../../README.md)

