[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Brauserio garsumo blokatorius

Tai yra statinis garsus muzikos generatorius, skirtas tik naršyklėms. Įveskite dainą, pasirinkite intensyvumo lygį ir viską išvaizduokite / eksportuokite vietiniu būdu su JavaScript DSP. Be užkardo, be įkeliamų įrašų, be prisijungimo ⁇ tiesiog atidarykite index.html.

## Įvairūs požymiai

- Keturi didėjantys lygiai: Normal / Super / Pro Max / Firecracker Blast, nukreiptas nuo -8.0 iki -3.5 LUFS
- grynas pavyzdinio lygio JavaScript DSP: EQ, diskas, kietasis klipas, tanh prisotinimas, bitų susmulkinimas, suspaudimas / apribojimas, BS.1770-4 garsumas ir tikrosios viršūnės normalizavimas
- Įvesties: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (maks. 300 MB / 10 min.)
- 7 eksporto formatai (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), taip pat 4 lygių ZIP rinkinys ir 1600 × 1200 palyginimo PNG
- Dvi integruotos sintetinės demonstracinės juostos, A/B palyginimas ir automatizuotas DSP/eksporto bandymai

## Greitas pradžia

Atidarykite `index.html` "Chrome" / "Edge 120+" arba apsilankykite [gyvojoje demonstracijoje] ((https://ztolh.github.io/zaomai-studio/).
Įveskite dainą arba pasirinkite demo, pasirinkite lygį, spustelėkite Pradėti, palyginkite A/B ir eksportuokite pasirinktame formate.
Automatiniai bandymai (18+ mazgas):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Reikalavimas

Šiuolaikinė naršyklė (rekomenduojama "Chrome / Edge 120+"); OGG Opus eksportas reikalauja "Chromium" su "WebCodecs AudioEncoder".

## Pastabos

- Išėjimo garsas (-8 iki maždaug -4 LUFS), gerokai didesnis nei įprasta muzikos transliacija: pradėkite nuo mažiausio sistemos garso ir vengkite ilgų ausinių sesijų.
- Garso įrašas yra dekoduojamas tik dabartinės kortelės atmintyje ir niekada nėra įkeltas.

## Licencijos ir kreditai

Projekto kodas neturi aiškios atviro kodo licencijos; sujungtas lamejs / LAME yra LGPL-3.0 ⁇ žr. THIRD_PARTY_NOTICES.md.

---

Daugiau informacijos, ekrano nuotraukų ir išsamios dokumentacijos galima rasti [Visas paprastesnis kinų kalbos skaitymas](../../../README.md)

