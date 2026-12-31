[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB - Browser Loudness Blaster

Eingöngu kyrrstæður, hávær tónlistargjafi fyrir vafra. Slepptu lag, veldu styrkleikastig og skildu/flyttu allt út á staðnum með JavaScript DSP. Enginn bakendi, engin upphleðsla, engin innskráning - opnaðu bara index.html.

## Líkleikar

- Fjögur stigvaxandi stig: Normal / Super / Pro Max / Firecracker Blast, miðar á -8,0 til -3,5 LUFS
- Hreint JavaScript DSP á sýnishorni: EQ, drif, harður klemmur, litamettun, bita-mölun, þjöppun/takmörkun, BS.1770-4 hávær og eðlileg hámarksstilling
- Inntak: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (hámark 300 MB / 10 mín)
- 7 útflutningssnið (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), auk fjögurra þrepa ZIP búnts og 1600×1200 samanburðar PNG
- Tvö innbyggð tilbúin kynningarlög, A/B samanburður og sjálfvirk DSP/útflutningspróf

## Hraða byrjun

Opnaðu `index.html` í Chrome / Edge 120+ eða farðu á [lifandi kynningu](https://ztolh.github.io/zaomai-studio/).
Slepptu lag eða veldu kynningu, veldu stig, smelltu á Start, berðu saman A/B og flyttu út á þínu valdu sniði.
Sjálfvirk próf (hnútur 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Þörf

Nútíma vafri (Mælt er með Chrome / Edge 120+); OGG Opus útflutningur krefst Chromium með WebCodecs AudioEncoder.

## Viðskiptablaði

- Úttakið er hávært (-8 til um -4 LUFS), langt yfir venjulegri streymandi tónlist: byrjaðu með kerfisstyrk að lágmarki og forðastu langar heyrnartólalotur.
- Hljóð er aðeins afkóðað í minni núverandi flipa og aldrei hlaðið upp.

## Leyfingar og lán

Verkefnakóði hefur ekkert skýrt opið leyfi; búnt lamejs / LAME er LGPL-3.0 — sjá THIRD_PARTY_NOTICES.md.

---

Til að fá nánari upplýsingar, skjáskot og fullri heimildir sjá [Fullur einfaldur kínverski README](../../../README.md)

