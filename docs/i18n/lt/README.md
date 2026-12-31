[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB – naršyklės garsumo pūtiklis

Grynai statinis, tik naršyklei skirtas garsios muzikos generatorius. Įtraukite takelį, pasirinkite intensyvumo lygį ir atvaizduokite / eksportuokite viską vietoje naudodami „JavaScript“ DSP. Jokios užpakalinės programos, jokių įkėlimų, jokio prisijungimo – tiesiog atidarykite index.html.

## Įvairūs požymiai

- Keturi didėjantys lygiai: normalus / „Super“ / „Pro Max“ / „Firecracker Blast“, taikomas nuo -8,0 iki -3,5 LUFS
- Gryno pavyzdžio lygio JavaScript DSP: ekvalaizeris, diskas, standusis įrašas, tanh sodrumas, bitų suspaudimas, suspaudimas / ribojimas, BS.1770-4 garsumas ir tikrojo maksimumo normalizavimas
- Įvestys: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (maks. 300 MB / 10 min.)
- 7 eksporto formatai (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), taip pat 4 lygių ZIP paketas ir 1600 × 1200 palyginimo PNG
- Du integruoti sintezuoti demonstraciniai takeliai, A/B palyginimas ir automatizuoti DSP/eksporto testai

## Greitas pradžia

Atidarykite `index.html` naršyklėje „Chrome“ / „Edge 120+“ arba apsilankykite [tiesioginėje demonstracijoje] (https://ztolh.github.io/zaomai-studio/).
Įjunkite takelį arba pasirinkite demonstracinę versiją, pasirinkite lygį, spustelėkite Pradėti, palyginkite A/B ir eksportuokite pasirinktu formatu.
Automatiniai testai (18+ mazgas):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Reikalavimas

Šiuolaikinė naršyklė (rekomenduojama Chrome / Edge 120+); OGG Opus eksportavimui reikalingas Chromium su WebCodecs AudioEncoder.

## Pastabos

- Išvestis valdoma garsiai (nuo -8 iki maždaug -4 LUFS), daug daugiau nei įprastai transliuojama muzika: pradėkite nuo minimalaus sistemos garsumo ir venkite ilgų ausinių seansų.
- Garsas iššifruojamas tik dabartinio skirtuko atmintyje ir niekada neįkeliamas.

## Licencijos ir kreditai

Projekto kodas neturi aiškios atvirojo kodo licencijos; lamejs / LAME yra LGPL-3.0 – žr. THIRD_PARTY_NOTICES.md.

---

Daugiau informacijos, ekrano nuotraukų ir išsamios dokumentacijos galima rasti [Visas paprastesnis kinų kalbos skaitymas](../../../README.md)

