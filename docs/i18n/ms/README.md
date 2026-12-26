[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB — Penjana Kuat Bunyi Pelayar

Penjana muzik kuat yang sepenuhnya statik dan hanya berjalan dalam pelayar. Jatuhkan lagu, pilih tahap intensiti, dan semua pemaparan serta eksport dilakukan secara setempat dengan JavaScript DSP. Tiada pelayan, tiada muat naik, tiada log masuk — cuma buka index.html.

## Ciri Utama

- Empat tahap bertambah kuat: Normal / Super / Pro Max / Letupan Bunga Api, sasaran -8,0 hingga -3,5 LUFS
- DSP tulen peringkat sampel dalam JavaScript: EQ, drive, hard clip, tepu tanh, bit-crush, mampatan/limiter, kekuatan BS.1770-4 dan normalisasi true-peak
- Input: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (maks. 300 MB / 10 min)
- 7 format eksport (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), serta pakej ZIP 4 tahap dan PNG perbandingan 1600×1200
- Dua lagu demo sintesis terbina, perbandingan A/B dan ujian DSP/eksport automatik

## Mula Pantas

Buka `index.html` dalam Chrome / Edge 120+ atau lawati [demo langsung](https://ztolh.github.io/zaomai-studio/).
Jatuhkan lagu atau pilih demo, pilih tahap, klik Start, bandingkan A/B dan eksport dalam format yang dipilih.
Ujian automatik (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Keperluan Sistem

Pelayar moden (Chrome / Edge 120+ disyorkan); eksport OGG Opus memerlukan Chromium dengan WebCodecs AudioEncoder.

## Nota

- Output dimaster dengan kuat (-8 hingga kira-kira -4 LUFS), jauh lebih kuat daripada muzik strim biasa: mulakan dengan volum sistem minimum dan elakkan penggunaan fon telinga yang lama.
- Audio hanya dinyahkod dalam ingatan tab semasa dan tidak pernah dimuat naik.

## Lesen & Penghargaan

Kod projek tiada lesen sumber terbuka tersurat; lamejs / LAME yang disertakan ialah LGPL-3.0 — lihat THIRD_PARTY_NOTICES.md.

---

Untuk butiran lengkap, tangkapan skrin dan nota teknikal, lihat [Dokumentasi penuh bahasa Cina](../../../README.md)

