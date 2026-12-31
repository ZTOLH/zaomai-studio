[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB — Browser Loudness Blaster

Genyen pur siyèt, pou yon navigatòr ak mwen mwen genyen. Pase yon kòt, pase nivo intensite, ak genyen/ekspòt tout lokal ak JavaScript DSP. Pase backend, pase upload, pase login — tout ouvri index.html.

## Karakteristik

- Pèmèt kote: Normal / Super / Pro Max / Firecracker Blast, pou -8.0 ak -3.5 LUFS
- DSP pur nivo ekòm: EQ, drive, hard clip, tanh saturation, bit-crush, kompresyon/limitasyon, BS.1770-4 ak normalizasyon lèv lèv
- Input: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max 300 MB / 10 min)
- 7 formate ekspòt (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), plis yon bòt ZIP ak nivo 4 ak yon PNG kote 1600×1200
- De demo kòt genyen, kote A/B, kote test automatik DSP/ekspòt

## Kòmanse rapid

Open `index.html` nan Chrome / Edge 120+ a oswa pase nan [demos akte](https://ztolh.github.io/zaomai-studio/).
Pèmèt yon trak a oswa chwazi yon demo, chwazi yon nivo, klike Start, kompare A/B ak eksport nan format ki te chwazi.
Test otomatis (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Rechèch

Browser modèn (Chrome / Edge 120+ rekomandye); eksport OGG Opus te pèmèt kote Chromium ak WebCodecs AudioEncoder.

## Nòt

- Output te kote fèt lè (–8 ak pase –4 LUFS), plis kote muzik stremlin: deyèl volume sistèm nan minimum ak evite seans long ak headphone.
- Audio te dekòde sou mèm mèt nan tab a ak jamèt pase lè upload.

## Lisans & Kredi

Kode proyek te pa kote lisans ouvert; lamejs / LAME ki fèt an kote LGPL-3.0 — vèye THIRD_PARTY_NOTICES.md.

---

Pou plis detay, ekran ak dokiman konplè, gade [README Chinwa Senplifye konplè](../../../README.md)

