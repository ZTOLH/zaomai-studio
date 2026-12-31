[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Browser Loudness Blaster

Vienīgi statisks, tikai brauciena garšīgs mūzikas ģenerators. Izvēliet trauku, izlēdziet intensitātes līmeni un visu vietēji darītu/eksportējiet ar JavaScript DSP. Bez aizmugurām, bez uzlabojumiem, bez ievadīšanas ⁇ tikai atvērtu index.html.

## Īpaši

- Katru pakāpi: Normals / Supers / Pro Maxs / Pērnkrakers, vērsts uz -8,0 līdz -3,5 LUFS
- Skaista JavaScript DSP parauga līmeņa: EQ, disks, stūrklīpas, tanh saturācija, bit-crush, kompresija/ ierobežošana, BS.1770-4 garums un patiesas maksimālās normalizācijas
- Input: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (maksimālais skaits 300 MB / 10 min)
- 7 eksportēšanas formāti (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), kā arī 4 līmeņa ZIP pakete un 1600×1200 salīdzināšanas PNG
- Divas integrētas sintētiskas demo trases, A/B salīdzinājums un automatizēti DSP/eksports testi

## Spiediet ātri

Atvērt `index.html` Chrome / Edge 120+ vai apmeklēt [live demo](https://ztolh.github.io/zaomai-studio/).
Izvēli demo, izlēdziet līmeni, klikšķiniet Start, salīdziniet A/B un eksportējiet izvēlētā formatā.
Automātiskie testi (nods 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Prasības

Moderna braukla (Rekomendēts Chrome / Edge 120+); OGG Opus eksportam ir nepieciešams Chromium ar WebCodecs AudioEncoder.

## Piezīmes

- Izslēguma ir kontrolēta ar skaistu (-8 līdz aptuveni -4 LUFS), kas ir daudz augstāk par normālu strīmu mūzikas: sākot ar sistēmiskā slodzes minimumu un izvairīties no garām klavieru sesijām.
- Audio dekodē tikai pašreizējā tabā un nekad nav iekļūstas.

## Licences & Kredīti

Projekta kodam nav skaidri pieejamajai atvērtā koda licencijai; iepakoti lamejs / LAME ir LGPL-3.0 ⁇ skatīt THIRD_PARTY_NOTICES.md.

---

Vairāk informācijas, ekrāna attēlus un pilnu dokumentāciju [Vispārējais vienkāršots ķīniešu skaitlis](../../../README.md)

