[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Loudness Blaster í vafra

A hreinlega statískt, vafra-aðeins hátt tónlistargeneratör. Drop í lag, veldu styrkleika stigi, og gera / flytja allt á staðnum með JavaScript DSP. Engin bakhlið, engin upphleðsla, engin innskráning ⁇ bara opna index.html.

## Líkleikar

- Fjórar stig sem hækka: Venjulegt / Super / Pro Max / Firecracker Blast, miða -8.0 til -3.5 LUFS
- Hreinn JavaScript DSP á sýnishæfi: EQ, disk, harður klippur, tanh metrun, bit-crush, þjöppun / takmörkun, BS.1770-4 hljóðstyrkur og sannar toppnormalisering
- Inntök: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (hámark 300 MB / 10 mín)
- 7 útflutningsskrá (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), auk 4 stigs ZIP pakka og 1600 × 1200 samanburð PNG
- Tveir innbyggðir samsettir sýningarbrautir, A / B samanburður og sjálfvirk DSP / útflutningspróf

## Hraða byrjun

Opnaðu `index.html` í Chrome / Edge 120+ eða heimsækja [live demo] ((https://ztolh.github.io/zaomai-studio/).
Sláðu inn lag eða veldu demó, veldu stig, smelltu á Start, bera saman A / B og flytja út í valinu sniði.
Sjálfvirkar prófanir (núð 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Þörf

Nútíma vafra (Chrome / Edge 120+ mælt með); OGG Opus útflutningur krefst Chromium með WebCodecs AudioEncoder.

## Viðskiptablaði

- Útgangur er stjórnað hátt (-8 til um -4 LUFS), langt yfir venjulegt straum tónlist: byrjaðu með kerfishljóðstyrk í lágmarki og forðast langa heyrnartól.
- Hljóð er aðeins afkóðað í minni núverandi flipa og aldrei hlaðið upp.

## Leyfingar og lán

Kóð verkefnisins er ekki með skýrt leyfi; lamejs / LAME er LGPL-3.0 ⁇ sjá THIRD_PARTY_NOTICES.md.

---

Til að fá nánari upplýsingar, skjáskot og fullri heimildir sjá [Fullur einfaldur kínverski README](../../../README.md)

