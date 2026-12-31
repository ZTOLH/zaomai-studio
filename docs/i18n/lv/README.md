[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Browser Loudness Blaster

Stāsts, kas tiek izmantots tikai pārlūkprogrammā. Ievietojiet ierakstu, izvēlieties intensitātes līmeni un visu vietēji renderizē/eksporējiet ar JavaScript DSP. Bez aizmugures, bez augšupielādējumiem, bez ievadīšanas ⁇ vienkārši atveriet index.html.

## Īpaši

- Četri pakāpeniski paaugstinātie līmeņi: Normal / Super / Pro Max / Firecracker Blast, mērķtiecīgi -8.0 līdz -3.5 LUFS
- Javascript DSP: EQ, disks, cietā klips, tanh piesātinājums, bitšķērsošana, kompresija/apgrūtināšana, BS.1770-4 skaņas intensitāte un patiesas maksimālās normalizācija
- Ieejas: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (maksimāli 300 MB / 10 min.)
- 7 eksporta formāti (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), kā arī 4 līmeņu ZIP pakets un 1600 × 1200 salīdzinājuma PNG
- Divas integrētas sintētiskas demonstrācijas, A/B salīdzinājums un automatizēti DSP/eksporta testi

## Spiediet ātri

Atveriet `index.html` Chrome / Edge 120+ vai apmeklējiet [live demo] ((https://ztolh.github.io/zaomai-studio/).
Ievietojiet ierakstu vai izvēlieties demo, izvēlieties līmeni, noklikšķiniet uz Start, salīdziniet A/B un eksportējiet izvēlētajā formātā.
Automātiskie testi (nods 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Prasības

Moderna pārlūkprogramma (ieteikts Chrome / Edge 120+); OGG Opus eksportam nepieciešams Chromium ar WebCodecs AudioEncoder.

## Piezīmes

- Izvades skaņas tiek kontrolētas skaļi (-8 līdz aptuveni -4 LUFS), tālu virs parasto straumēšanas mūziku: sāciet ar minimālo sistēmas skaņu un izvairīties no garām auskaru sesijām.
- Audija tiek dekodēta tikai pašreizējās lapas atmiņā un nekad netiek pārsūtīta.

## Licences & Kredīti

Projekta kodam nav skaidras atvērtā koda licences; kopītais lamejs / LAME ir LGPL-3.0 ⁇ skatīt THIRD_PARTY_NOTICES.md.

---

Vairāk informācijas, ekrāna attēlus un pilnu dokumentāciju [Vispārējais vienkāršots ķīniešu skaitlis](../../../README.md)

