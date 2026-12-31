[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Browser Loudness Blaster

Një gjenerator i muzikës me zë të lartë thjesht statik, vetëm për shfletuesin. Hidhni një këngë, zgjidhni një nivel intensiteti dhe rendëroni / eksportoni gjithçka lokalisht me JavaScript DSP. Pa backend, pa ngarkim, pa hyrje ⁇ thjesht hapni index.html.

## Karakteristikat

- Katër nivele të përshkallëzuara: Normal / Super / Pro Max / Shpërthim Firecracker, duke synuar -8.0 deri në -3.5 LUFS
- DSP i JavaScript-it në nivel të pastër të mostrës: EQ, disk, hard clip, tanh saturation, bit-crush, kompresim / kufizim, BS.1770-4 zhurmë dhe normalizim me kulm të vërtetë
- Input: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (maksimumi 300 MB / 10 min)
- 7 formate eksporti (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), plus një paketë ZIP me 4 nivele dhe një krahasim 1600 × 1200 PNG
- Dy gjurmë demo të integruara, krahasim A / B dhe teste të automatizuara DSP / eksport

## Filloni shpejt

Hapni `index.html` në Chrome / Edge 120+ ose vizitoni [demo live] ((https://ztolh.github.io/zaomai-studio/).
Vendosni një këngë ose zgjidhni një demo, zgjidhni një nivel, klikoni Start, krahasoni A/B dhe eksportoni në formatin tuaj të zgjedhur.
Testet e automatizuara (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Kërkesat

Shfletuesi modern (Rekomandohet Chrome / Edge 120+); Eksporti i OGG Opus kërkon Chromium me WebCodecs AudioEncoder.

## Notat

- Dalja është e zotëruar me zë të lartë (-8 deri në rreth -4 LUFS), shumë mbi muzikën normale streaming: filloni me volumin e sistemit në minimum dhe shmangni seancat e gjata me kufje.
- Audio dekodohet vetëm në kujtesën e tabelës aktuale dhe nuk ngarkohet kurrë.

## Licenca & Kredite

Kodi i projektit nuk ka një licencë të qartë me burim të hapur; lamejs / LAME është LGPL-3.0 ⁇ shih THIRD_PARTY_NOTICES.md.

---

Për më shumë detaje, fotografi të ekranit dhe dokumentim të plotë, shihni [README e plotë i Shqipërisë së Shqipshme](../../../README.md)

