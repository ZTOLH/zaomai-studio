[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB — Penembak Loudness di Browser

Generator musik keras murni statis, khusus browser. Masukkan trek, pilih tingkat intensitas, lalu render/ekspor semuanya secara lokal dengan DSP JavaScript. Tanpa backend, unggahan, atau login — cukup buka index.html.

## Fitur Utama

- Empat tingkat bertingkat: Normal / Super / Pro Max / Firecracker Blast, target -8,0 hingga -3,5 LUFS
- DSP JavaScript murni tingkat sampel: EQ, drive, hard clip, saturasi tanh, bit-crush, kompresi/limiting, normalisasi loudness BS.1770-4 dan true-peak
- Masukan: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (maks. 300 MB / 10 menit)
- 7 format ekspor (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), paket ZIP 4 tingkat, dan PNG perbandingan 1600×1200
- Dua trek demo sintetis bawaan, perbandingan A/B, serta uji otomatis DSP/ekspor

## Mulai Cepat

Buka `index.html` di Chrome / Edge 120+ atau kunjungi [demo langsung](https://ztolh.github.io/zaomai-studio/).
Masukkan trek atau pilih demo, pilih tingkat, klik Start, bandingkan A/B dan ekspor dalam format pilihan Anda.
Uji otomatis (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Persyaratan Sistem

Browser modern (Chrome / Edge 120+ disarankan); ekspor OGG Opus memerlukan Chromium dengan WebCodecs AudioEncoder.

## Catatan

- Hasil dimaster sangat keras (-8 hingga sekitar -4 LUFS), jauh di atas musik streaming biasa: mulai dengan volume sistem minimum dan hindari penggunaan headphone panjang.
- Audio hanya didekode di memori tab saat ini dan tidak pernah diunggah.

## Lisensi & Kredit

Kode proyek tidak memiliki lisensi sumber terbuka eksplisit; lamejs / LAME yang disertakan berlisensi LGPL-3.0 — lihat THIRD_PARTY_NOTICES.md.

---

Untuk detail lengkap, tangkapan layar dan catatan teknis, lihat [Dokumentasi lengkap bahasa Mandarin](../../../README.md)

