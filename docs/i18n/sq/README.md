[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB - Browser Loudness Blaster

Një gjenerator i muzikës me zë të lartë thjesht statik, vetëm me shfletues. Hiqni një pjesë, zgjidhni një nivel intensiteti dhe jepni/eksportoni gjithçka në nivel lokal me JavaScript DSP. Pa backend, pa ngarkime, pa hyrje - thjesht hapni index.html.

## Karakteristikat

- Katër nivele të përshkallëzuara: Normal / Super / Pro Max / Firecracker Blast, duke synuar -8.0 deri -3.5 LUFS
- JavaScript DSP i pastër i nivelit të mostrës: EQ, disku, kapëse e ngurtë, ngopje tanh, shtypje bit, ngjeshje/kufizim, zhurmë BS.1770-4 dhe normalizim i vërtetë i pikut
- Hyrja: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (maksimumi 300 MB / 10 min)
- 7 formate eksporti (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), plus një paketë ZIP me 4 nivele dhe një PNG krahasimi 1600×1200
- Dy këngë demo të sintetizuara të integruara, krahasimi A/B dhe teste të automatizuara DSP/eksporti

## Filloni shpejt

Hap `index.html` në Chrome / Edge 120+ ose vizito [demon e drejtpërdrejtë] (https://ztolh.github.io/zaomai-studio/).
Hiqni një këngë ose zgjidhni një demo, zgjidhni një nivel, klikoni Start, krahasoni A/B dhe eksportoni në formatin tuaj të zgjedhur.
Testet e automatizuara (Nyja 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Kërkesat

Shfletuesi modern (rekomandohet Chrome / Edge 120+); Eksportimi OGG Opus kërkon Chromium me WebCodecs AudioEncoder.

## Notat

- Dalja zotërohet me zë të lartë (-8 deri në rreth -4 LUFS), shumë më lart se muzika e transmetimit normal: filloni me volumin e sistemit në minimum dhe shmangni seancat e gjata të kufjeve.
- Audioja deshifrohet vetëm në memorien e skedës aktuale dhe nuk ngarkohet kurrë.

## Licenca & Kredite

Kodi i projektit nuk ka licencë të qartë me burim të hapur; lamejs të paketuara / LAME është LGPL-3.0 — shiko THIRD_PARTY_NOTICES.md.

---

Për më shumë detaje, fotografi të ekranit dhe dokumentim të plotë, shihni [README e plotë i Shqipërisë së Shqipshme](../../../README.md)

