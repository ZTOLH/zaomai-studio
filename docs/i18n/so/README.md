[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB — Browser Loudness Blaster

Loud music generator kuwa waxaad ku 7eeyo, waa inaad ku 7eeyo inaad ku 7eeyo inaad ku 7eeyo inaad ku 7eeyo inaad ku 7eeyo inaad ku 7eeyo inaad ku 7eeyo inaad ku 7eeyo inaad ku 7eeyo inaad ku 7eeyo inaad ku 7eeyo inaad ku 7eeyo inaad ku 7eeyo inaad ku 7eeyo inaad ku 7eeyo inaad ku 7eeyo inaad ku 7eeyo inaad ku 7eeyo inaad ku 7eeyo inaad ku 7eeyo inaad ku 7eeyo inaad ku 7eeyo inaad ku 7eeyo inaad ku 7eeyo inaad ku 7eeyo inaad ku 7eeyo inaad ku 7eeyo inaad ku 7eeyo inaad ku 7eeyo inaad ku 7eeyo inaad ku 7eeyo inaad ku 7eeyo inaad ku 7eeyo inaad ku 7eeyo inaad ku 7eeyo inaad ku 7eeyo inaad ku 7eeyo inaad ku 7eeyo inaad ku 7eeyo inaad ku 7eeyo inaad ku 7eeyo inaad ku 7eeyo inaad ku 7eeyo inaad ku 7eeyo inaad ku 7eeyo inaad ku 7eeyo inaad ku 7eeyo inaad ku 7eeyo inaad ku 7eeyo inaad ku 7eeyo inaad ku 7eeyo inaad ku 7eeyo inaad ku 7eeyo inaad ku 7eeyo inaad ku 7eeyo inaad ku 7eeyo inaad ku 7eeyo inaad ku 7eeyo inaad ku 7eeyo inaad ku 7eeyo inaad ku 7eeyo inaad ku 7e

## Muuqaalada

- Kuu 4 baadka waxaad ku jirii: Waaqaa / Super / Pro Max / Firecracker Blast, waxaad ku jirii -8.0 go -3.5 LUFS
- Dsp ka mid 3aalo JavaScript: EQ, drive, hard clip, tanh saturation, bit-crush, compression/limiting, BS.1770-4 loudness iyo true-peak normalization
- Kala: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max 300 MB / 10 min)
- 7 kalaadka waaqaa (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), kuwa 4-cuudka ZIP oo jiraan iyo 1600×1200 comparison PNG
- Dhubaadka waa inaad aad ku 3aadiy, A/B waxaad ku 3aadiy, iyo testi ka 3aadiyka DSP/ka 3aadiyka export

## Bilowga degdegga ah

Oo `index.html` waxaad ku dhexaarka in Chrome oo Edge 120+ oo kuu dhexaarka [https://ztolh.github.io/zaomai-studio/](https://ztolh.github.io/zaomai-studio/).
Dhexaarka la xan, ugu yaadka demo, qofa la xan, kala "Start", waa dhammaa A/B, oo ku jiru in ka 3aadka.
Teykariyada (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Shuruudaha

Dhexaarka guud (Chrome / Edge 120+ waxaad ku dhexaarka); OGG Opus waxaad ku dhexaarka kuu dhexaarka in Chromium oo WebCodecs AudioEncoder.

## Xogta

- Waa 3aadka la xan, -8 ka -4 LUFS, waa qorin ku 3aadka la xan: kala xan in system volume waxaad ku dhexaarka, oo kala xan in kala xan in headphone.
- Audio waxaad ku dhexaarka in kuwaan la xan, oo waxaad ku dhexaarka in ka 3aadka.

## Liisanka & Lacagta

Qaarii qorin waxaad ku dhexaarka; lamejs / LAME waxaad ku dhexaarka in LGPL-3.0 — kuu dhexaarka in THIRD_PARTY_NOTICES.md.

---

Wixii faahfaahin dheeraad ah, sawirada shaashadda iyo dukumiintiyada buuxa ka eeg [QAADDIIQKA Shiinaha oo Fududahay](../../../README.md)

