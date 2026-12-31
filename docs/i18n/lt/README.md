[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB — Browser Loudness Blaster

Visiškai statinis, tik naršyklėje naudojamas garsų generavimas. Įdėkite kūrinį, pasirinkite intensyvumą ir viską lokaliai su JavaScript DSP atvaizduokite/eksportuokite. Be serverio, be įkėlimo, be prisijungimo – tik atidarykite index.html.

## Įvairūs požymiai

- Keturi kylačiai lygių: Normal / Super / Pro Max / Firecracker Blast, nustatant -8.0 iki -3.5 LUFS
- Visiškai pavyzdžio lygio JavaScript DSP: EQ, drive, stipri klipavimas, tanh pasirinkimas, bit-crush, kompresija/limitavimas, BS.1770-4 garsų ir tikrojo didžiausio vėrinimo normalizacija
- Įvestys: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (maks. 300 MB / 10 min)
- 7 eksportavimo formatų (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), plus 4 lygių ZIP paketas ir 1600×1200 porinio palyginimo PNG
- Du įsivaizduoti sintezuoti demo kūriniai, A/B palyginimas ir automatinė DSP/eksportavimo testai

## Greitas pradžia

Atidaryk `index.html` naršyklėje Chrome / Edge 120+ arba apsilankyk [gyvą demonstraciją](https://ztolh.github.io/zaomai-studio/).
Įdėk tracką ar pasirinkk demo, pasirinkk lygį, spausk „Pradėti“, palygink A/B ir eksportuok į tavo pasirinktą formatą.
Automatiniai testai (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Reikalavimas

Modernus naršyklės (Chrome / Edge 120+ rekomenduojama); OGG Opus eksportas reikalauja Chromium su WebCodecs AudioEncoder.

## Pastabos

- Išvojimas yra švelnintas garsiai (-8 iki apie -4 LUFS), daug didesnis nei įprastas žaidimo garsas: pradėk su sistemos garso lygiu minimaliu ir vengk longų ausų sesijų.
- Garsas dekoduojamas tik esamame lange ir niekada neįkeliamas.

## Licencijos ir kreditai

Projektų kodas nėra aiškiai atidarytas open-source licencija; įsiklausymo modulis / LAME yra LGPL-3.0 – žiūrėk THIRD_PARTY_NOTICES.md.

---

Daugiau informacijos, ekrano nuotraukų ir išsamios dokumentacijos galima rasti [Visas paprastesnis kinų kalbos skaitymas](../../../README.md)

