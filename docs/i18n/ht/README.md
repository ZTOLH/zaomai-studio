[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB — Browser Loudness Blaster

Yon dèlko mizik piman estatik, navigatè sèlman byen fò. Mete yon tras, chwazi yon nivo entansite, epi rann/ekspòte tout bagay lokalman ak JavaScript DSP. Pa gen backend, pa gen uploads, pa gen okenn login - jis louvri index.html.

## Karakteristik

- Kat nivo eskalade: Nòmal / Super / Pro Max / Firecracker Blast, vize -8.0 a -3.5 LUFS
- Pi bon kalite echantiyon-nivo JavaScript DSP: EQ, kondwi, clip difisil, tanh saturation, bit-kraze, konpresyon/limitasyon, BS.1770-4 loudness ak nòmalizasyon vre-pik
- Antre: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max 300 MB / 10 min)
- 7 fòma ekspòtasyon (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), plis yon pake ZIP 4-nivo ak yon konparezon 1600 × 1200 PNG
- De bati-an sentetiz tren Demo, konparezon A / B ak otomatik DSP / tès ekspòtasyon

## Kòmanse rapid

Louvri `index.html` nan Chrome / Edge 120+ oswa vizite [Demo ap viv la] (https://ztolh.github.io/zaomai-studio/).
Depoze yon tras oswa chwazi yon Demo, chwazi yon nivo, klike sou Kòmanse, konpare A/B ak ekspòtasyon nan fòma ou chwazi a.
Tès otomatik (nœud 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Rechèch

Navigatè modèn (Chrome / Edge 120+ rekòmande); Ekspòtasyon OGG Opus mande pou Chromium ak WebCodecs AudioEncoder.

## Nòt

- Sòti a metrize byen fò (-8 a apeprè -4 LUFS), byen lwen pi wo pase mizik difizyon nòmal: kòmanse ak volim sistèm nan minimòm epi evite sesyon kask long.
- Odyo dekode sèlman nan memwa tab aktyèl la epi li pa janm telechaje.

## Lisans & Kredi

Kòd pwojè pa gen okenn lisans eksplisit sous louvri; pake lamejs / LAME se LGPL-3.0 — gade THIRD_PARTY_NOTICES.md.

---

Pou plis detay, ekran ak dokiman konplè, gade [README Chinwa Senplifye konplè](../../../README.md)

