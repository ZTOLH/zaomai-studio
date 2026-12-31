[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Browser Loudness Blaster

O se mama static, browser-na leotele musika afi. Faapau i totonu o se ala, filifili se tulaga malosi, ma tuuina / auina atu i fafo mea uma i le lotoifale ma DSP JavaScript. E leai se backend, e leai uploads, e leai se login ⁇ na tatala index.html.

## Vaega

- Fa tulaga faateleina: masani / maoae / Max Faa / Firecracker pa, e faasino -8.0 i -3.5 LUFS
- Pure faataitaiga-tulaga DSP JavaScript: EQ, taavale, faigata kilipa, tanh saturation, bit-lolomiina, compression / faatapulaaina, BS.1770-4 loudness ma normalization tumutumu moni
- Faʻamatalaga: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (maualuga 300 MB / 10 min)
- 7 faʻatau atu i fafo (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), faʻatasi ai ma le 4-level ZIP bundle ma le 1600 × 1200 faʻatusatusaga PNG
- Lua fausia-i synthesized demo ala, A / B faatusatusaga ma otometi DSP / auina atu i fafo tofotofoga

## Amata vave

Tatala le `index.html` i le Chrome / Edge 120+ pe asiasi i le [live demo] ((https://ztolh.github.io/zaomai-studio/).
Fa'aulu mai se pese po'o se fa'ata'ita'iga, filifili se tulaga, kiliki Start, fa'atusatusa le A/B ma auina atu i fafo i lau faatulagaga filifilia.
Suʻega otometi (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Manaoga

Faʻamatalaga faʻaonaponei (Chrome / Edge 120+ fautuaina); OGG Opus auina atu i fafo manaʻomia Chromium ma WebCodecs AudioEncoder.

## Faʻamatalaga

- O le galuega faatino o loo pulea leotele (-8 e uiga i -4 LUFS), mamao i luga o musika tafe masani: amata i le faiga leotele i maualalo ma aloese mai sauniga headphone umi.
- E na o le manatuaina o le faila o loo iai nei e faaliliu ai leo, ae lē toe lafoina mai.

## Laisene & Faaunetupe

O le poloketi code e leai se faʻamaoniga manino o laisene tatala; lamejs / LAME ua tuʻufaʻatasia LGPL-3.0 ⁇ vaʻai THIRD_PARTY_NOTICES.md.

---

Mo nisi faamatalaga, screenshots ma pepa aloaia atoa, vaai i le [Faitau atoa o le gagana Saina ua faafaigofieina](../../../README.md)

