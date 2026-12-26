[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Naršyklės garsas Blaster

Tik statinis, tik naršyklės garsus muzikos generatoras. Padėkite traukinį, pasirinkite intensyvumo lygį ir viską perteikkite / eksportuokite vietiniu būdu naudojant JavaScript DSP.

## Įvairūs požymiai

- Keturi eskalacijos lygiai: Normalus / Super / Pro Max / Šaukštelė sprogimas, taikomus -8,0-3,5 LUFS
- Išmestas pavyzdžio lygio JavaScript DSP: EQ, diską, kietą klipą, tanh saturation, bit-crush, kompresija/limiting, BS.1770-4 garsumas ir tikro viršūnės normalizacija
- Įvedimai: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (maxima 300 MB / 10 min)
- 7 eksporto formatai (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), plus 4 lygio ZIP paketas ir palyginimo PNG 1600×1200
- Dvi integruoti sintetiniai demo traukos, A/B palyginimas ir automatizuojami DSP/eksportiniai testai

## Greitas pradžia

Atskirkite `index.html` Chrome / Edge 120+ arba apsilankykite [live demo](https://ztolh.github.io/zaomai-studio/).
Įtraukite dainą arba pasirinkite demo, pasirinkite lygį, spustelėkite "Start", lyginkite A/B ir eksportuokite savo pasirinktu formatu.
Automatiniai bandymai (nodas 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Reikalavimas

Šiuolaikinis naršyklė (Chrome / Edge 120+ rekomenduojama); OGG Opus eksportuoti reikia Chromium su WebCodecs AudioEncoder.

## Pastabos

- Išėjimo lygis yra geresnis nei įprastai, -8 iki maždaug -4 LUFS. Pradėkite nuo minimalaus sistemos garsumo ir vengkite ilgai klausyklų sesijų.
- Garsas dekoduojamas tik dabartinio įrankio atmintyje ir niekada neperkeltas.

## Licencijos ir kreditai

Projekto kodas neturi aiškios atviro kodo licencijos; kartu su LAME yra LGPL-3.0 ⁇ žr. THIRD_PARTY_NOTICES.md.

---

Daugiau informacijos, ekrano nuotraukų ir išsamios dokumentacijos galima rasti [Visas paprastesnis kinų kalbos skaitymas](../../../README.md)

