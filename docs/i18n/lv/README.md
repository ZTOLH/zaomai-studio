[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB — Browser Loudness Blaster

Vispārīgi statisks, tīkla tikai zvēņu generatoris. Ielādējiet traktu, izvēlieties intensitātes līmeni un visu izveidojiet/exportējiet vietēji ar JavaScript DSP. Nav backend, nav augšupielādējumu, nav pieteikuma — tikai atvērt index.html.

## Īpaši

- Četri pieaugoši līmeņi: Normāls / Super / Pro Max / Firecracker Blast, mērījot -8,0 līdz -3,5 LUFS
- Puro sampļu līmenis JavaScript DSP: EQ, drive, siltuma klips, tanh saturācija, bit-crush, kompresija/limitēšana, BS.1770-4 zvēņu normalizācija un patiesais augšējais normālizācijas normālizācija
- Ievades: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (maksimāli 300 MB / 10 min)
- 7 eksporta formāti (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), plus 4 līmeņu ZIP pakets un 1600×1200 salīdzinājuma PNG
- Divi iekļautie sintezētie demonstrācijas trakti, A/B salīdzinājums un automātizēts DSP/eksporta testējums

## Spiediet ātri

Ielādēt `index.html` Chrome vai Edge 120+ vai apmeklēt [live demo](https://ztolh.github.io/zaomai-studio/).
Ielādēt trākumu vai izvēlēties demonstrāciju, izvēlēties līmeni, noklikšķināt "Start", salīdzināt A/B un eksportēt savā izvēlētajā formātā.
Automatizēti testi (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Prasības

Moderns brīvās lietošanas (Chrome / Edge 120+ ieteicams); OGG Opus eksports nepieciešams Chromium ar WebCodecs AudioEncoder.

## Piezīmes

- Izvade ir konservēta izklausība (-8 līdz aptuveni -4 LUFS), ļoti augstāka par normālu strādājošo mūzikas izklausību: sākumā iestatiet sistēmas sonoru līmeni uz minimālu un izvairieties no ilgstošiem ausīm.
- Audio tiek dekodēts tikai pašā taba atmiņā un nekad neizsaku.

## Licences & Kredīti

Projekta kods nav skaidrots atvieglojuma licencējums; iepakotais lamejs / LAME ir LGPL-3.0 — skatīt THIRD_PARTY_NOTICES.md.

---

Vairāk informācijas, ekrāna attēlus un pilnu dokumentāciju [Vispārējais vienkāršots ķīniešu skaitlis](../../../README.md)

