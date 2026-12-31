[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Browser Loudness Blaster

Yon purman estatik, navigatè-sèlman fò mizik dèlko. Drop nan yon tras, chwazi yon nivo entansite, ak rann / ekspòte tout bagay lokalman ak JavaScript DSP. Pa gen backend, pa gen okenn Uploads, pa gen login ⁇ jis louvri index.html.

## Karakteristik

- Kat nivo eskalade: nòmal / Super / Pro Max / Firecracker eksplozyon, vize -8.0 pou -3.5 LUFS
- Pure echantiyon-nivo JavaScript DSP: EQ, kondwi, clip difisil, tanh satire, ti kras-kraze, konpresyon / limite, BS.1770-4 lou ak vre-pik nòmalizasyon
- Antre: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max 300 MB / 10 min)
- 7 fòma ekspòtasyon (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), plis yon pake 4-nivo ZIP ak yon konparezon 1600 × 1200 PNG
- De bati-an sentèz demo tras, A / B konparezon ak otomatik DSP / tès ekspòtasyon

## Kòmanse rapid

Louvri `index.html` nan Chrome / Edge 120+ oswa vizite [Live Demo] ((https://ztolh.github.io/zaomai-studio/).
Drop nan yon track oswa chwazi yon Demo, chwazi yon nivo, klike sou Kòmanse, konpare A / B ak ekspòtasyon nan fòma ou chwazi.
Tès otomatik (Nòd 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Rechèch

Modèn navigatè (Chrome / Edge 120+ rekòmande); OGG Opus ekspòtasyon mande pou Chromium ak WebCodecs AudioEncoder.

## Nòt

- Pwodiksyon an se metrize byen fò (-8 a apeprè -4 LUFS), byen lwen pi wo pase mizik difizyon nòmal: kòmanse ak volim sistèm nan minimòm epi evite sesyon kas ekoutè long.
- Audio se dekode sèlman nan memwa a tab aktyèl la epi pa janm Uploaded.

## Lisans & Kredi

Kòd pwojè a pa gen okenn lisans sous louvri eksplisit; lamejs / LAME pake se LGPL-3.0 ⁇ gade THIRD_PARTY_NOTICES.md.

---

Pou plis detay, ekran ak dokiman konplè, gade [README Chinwa Senplifye konplè](../../../README.md)

