[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Browser Loudness Blaster

Yon purman estatik, navigatè sèlman-wo mizik jeneratè. Drop nan yon tras, chwazi yon nivo entansite, ak render / ekspòte tout bagay lokalman ak JavaScript DSP. Pa gen okenn backend, pa gen okenn Uploads, pa gen login ⁇ jis louvri index.html.

## Karakteristik

- Kat nivo eskalye: Normal / Super / Pro Max / Firecracker Blast, vize -8.0 a -3.5 LUFS
- Pye echantiyon-nivo JavaScript DSP: EQ, kondwi, clip difisil, tanh satirasyon, bit-krache, konpresyon / limitasyon, BS.1770-4 twou san fon ak vrè-tèm normalizasyon
- Enpèt: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (maksimòm 300 MB / 10 min)
- 7 fòma ekspòtasyon (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), plis yon pake 4 nivo ZIP ak yon comparison PNG 1600×1200
- De entegre demo track, konparezon A / B ak DSP otomatik/ekspò tès

## Kòmanse rapid

Louvri `index.html` nan Chrome / Edge 120+ oswa vizite [demontre ap viv](https://ztolh.github.io/zaomai-studio/).
Kite nan yon tras oswa chwazi yon demo, chwazi yon nivo, klike sou Kòmanse, konpare A / B ak ekspòte nan fòma ou chwazi.
Tès otomatik (Nòd 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Rechèch

Modèn navigatè (Chrome / Edge 120+ rekòmande); OGG Opus ekspòtasyon mande pou Chromium ak WebCodecs AudioEncoder.

## Nòt

- Pwodwi a se metrize gwo twou san fon (-8 a apeprè -4 LUFS), byen lwen pi wo pase mizik difizyon nòmal: kòmanse ak volim sistèm nan minimòm epi evite sesyon ekoutè long.
- Audio a dekode sèlman nan memwa a nan ki ap travay kounye a ak pa janm telechaje.

## Lisans & Kredi

Kòd pwojè a pa gen okenn lisans louvri sous eksplike; lamejs / LAME pake se LGPL-3.0 ⁇ gade THIRD_PARTY_NOTICES.md.

---

Pou plis detay, ekran ak dokiman konplè, gade [README Chinwa Senplifye konplè](../../../README.md)

