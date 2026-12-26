[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Browser Loudness Blaster

Hiji generator musik murni statis, browser-only sora. Drop dina lagu, milih tingkat intensitas, sarta render / ékspor sagalana sacara lokal kalawan JavaScript DSP. No backend, no uploads, no login ⁇ ngan muka index.html.

## Fitur-fitur

- Opat tingkat escalating: Normal / Super / Pro Max / Firecracker Blast, sasaran -8.0 mun -3.5 LUFS
- DSP JavaScript murni tingkat sampel: EQ, drive, klip keras, saturasi tanh, bit-crush, komprési / watesan, BS.1770-4 kacida luyu jeung normalization vérni-puncak
- Input: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max 300 MB / 10 min)
- 7 format ékspor (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), ditambah bundel ZIP 4 tingkat jeung 1600×1200 comparison PNG
- Dua lagu demo sintétik diwangun-di, A / B perbandingan jeung otomatis DSP / ékspor tés

## Mimiti Gancang

Buka `index.html` di Chrome / Edge 120+ atawa buka [demo live](https://ztolh.github.io/zaomai-studio/).
Ngundeur lagu atawa milih demo, pilih tingkat, klik Start, ngabandingkeun A / B jeung ékspor dina format nu dipilih.
Tés otomatis (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Syarat

Browser modéren (Chrome / Edge 120+ disarankeun); OGG Opus ékspor merlukeun Chromium kalawan WebCodecs AudioEncoder.

## Catetan

- Kaluaran diwasa sora (-8 mun ngeunaan -4 LUFS), jauh leuwih luhur musik streaming normal: mimitian jeung volume sistem minimum sarta ulah sesi headphone panjang.
- Audio téh diédit ngan dina mémori tab ayeuna jeung teu pernah dimuat.

## Lisénsi & Kredit

Kode proyék teu boga lisénsi open-source eksplisit; bundled lamejs / LAME nyaéta LGPL-3.0 ⁇ tingali THIRD_PARTY_NOTICES.md.

---

Pikeun leuwih jéntré, screenshots jeung dokuméntasi lengkep, tingali [Bacaan Basa Cina Nu Dibasajankeun](../../../README.md)

