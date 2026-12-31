[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB — Browser Loudness Blaster

Generator suara gedhe sing mlebu browser, tanpa komponen backend, tanpa upload, tanpa login — cukup buka index.html.

## Fitur

- Empat tingkatan sing naik: Normal / Super / Pro Max / Firecracker Blast, nyasar -8.0 sampeh -3.5 LUFS
- DSP JavaScript sing murni tingkat sampel: EQ, drive, hard clip, tanh saturation, bit-crush, kompresi/limiting, BS.1770-4 loudness lan normalisasi true-peak
- Input: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (maks 300 MB / 10 menit)
- 7 format ekspor (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), plus paket ZIP 4 tingkat lan PNG perbandingan 1600×1200
- Dua trek demo sing dibangun internal, perbandingan A/B lan uji otomatis DSP/ekspor

## Wiwit cepet

Opsi `index.html` ing Chrome / Edge 120+ aja, atawa kunjungi [demo langsung](https://ztolh.github.io/zaomai-studio/).
Drop track aja, atawa pilih demo, pilih level, klik Start, bandingkan A/B, lanjutkeu eksport den kana format sing dipilih.
Uji otomatis (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Syarat

Browser modern (Chrome / Edge 120+ disarankan); eksport OGG Opus penting Chromium nganggo WebCodecs AudioEncoder.

## Cathetan

- Output diatur kuat (-8 sampai sekitar -4 LUFS), jauh lebih tinggi tinimbang musik streaming biasa: mulai den kana volume sistem minimum, lanjutkeu hindari sesi headphone panjang.
- Audio di-decode mungkina ing memorinya sing dipakai den kana tab sekarang, ana jadi tidak dikirim.

## Lisensi & Kredit

Kode proyek ora punya lisensi open-source eksplisit; lamejs/LAME sing dibawa dina LGPL-3.0 — lihat THIRD_PARTY_NOTICES.md.

---

Kanggo rincian liyane, gambar layar lan dokumentasi lengkap, deleng [README Cina sing Diprasajahi Lengkap](../../../README.md)

