[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB — pārlūkprogrammas skaļuma blasteris

Tīri statisks, tikai pārlūkprogrammai paredzēts skaļas mūzikas ģenerators. Ieslēdziet ierakstu, izvēlieties intensitātes līmeni un atveidojiet/eksportējiet visu lokāli, izmantojot JavaScript DSP. Nav aizmugursistēmas, nav augšupielādes, nav pieteikšanās — vienkārši atveriet index.html.

## Īpaši

- Četri pieaugošie līmeņi: Normal / Super / Pro Max / Firecracker Blast, mērķauditorijas atlase no -8,0 līdz -3,5 LUFS
- Tīrs izlases līmeņa JavaScript DSP: EQ, diskdzinis, cietais klips, tanh piesātinājums, bitu saspiešana, saspiešana/ierobežošana, BS.1770-4 skaļums un patiesā maksimuma normalizācija
- Ieejas: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (maks. 300 MB / 10 min)
- 7 eksporta formāti (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), kā arī 4 līmeņu ZIP komplekts un 1600 × 1200 salīdzināšanas PNG
- Divi iebūvēti sintezēti demonstrācijas ieraksti, A/B salīdzinājums un automatizēti DSP/eksporta testi

## Spiediet ātri

Atveriet `index.html` pārlūkprogrammā Chrome/Edge 120+ vai apmeklējiet [tiešraides demonstrāciju] (https://ztolh.github.io/zaomai-studio/).
Atlaidiet ierakstu vai izvēlieties demonstrāciju, izvēlieties līmeni, noklikšķiniet uz Sākt, salīdziniet A/B un eksportējiet izvēlētajā formātā.
Automātiskie testi (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Prasības

Moderna pārlūkprogramma (ieteicams Chrome / Edge 120+); OGG Opus eksportēšanai nepieciešams Chromium ar WebCodecs AudioEncoder.

## Piezīmes

- Izvade tiek apgūta skaļi (no -8 līdz aptuveni -4 LUFS), daudz pārsniedzot parasto mūzikas straumēšanu: sāciet ar minimālu sistēmas skaļumu un izvairieties no ilgstošām austiņu sesijām.
- Audio tiek dekodēts tikai pašreizējās cilnes atmiņā un nekad netiek augšupielādēts.

## Licences & Kredīti

Projekta kodam nav skaidras atvērtā pirmkoda licences; komplektā iekļautais lamejs / LAME ir LGPL-3.0 — skatiet THIRD_PARTY_NOTICES.md.

---

Vairāk informācijas, ekrāna attēlus un pilnu dokumentāciju [Vispārējais vienkāršots ķīniešu skaitlis](../../../README.md)

