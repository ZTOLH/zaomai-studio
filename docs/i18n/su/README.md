[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB — Browser Loudness Blaster

Generator musik gedean anyar, henteu di browser. Masang lagu, pilih tingkat kekuatan, lan render/ekspor semuana lokal denangan JavaScript DSP. Tidak ada backend, tidak ada unggahan, tidak ada login — cuma buka index.html.

## Fitur-fitur

- Empat tingkatan naik: Normal / Super / Pro Max / Firecracker Blast, target -8.0 ke -3.5 LUFS
- DSP JavaScript tingkat sampel: EQ, drive, hard clip, tanh saturation, bit-crush, kompresi/limiting, BS.1770-4 kekencangan sareng normalisasi true-peak
- Input: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (maks 300 MB / 10 menit)
- 7 format ekspor (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), plus paket ZIP 4 tingkat sareng PNG perbandingan 1600×1200
- Dua lagu demo dihasilkan otomatis, perbandingan A/B sareng uji otomatis DSP/ekspor

## Mimiti Gancang

Opsi `index.html` di Chrome / Edge 120+ aja, atawa kunjungkeun [demo hidup](https://ztolh.github.io/zaomai-studio/).
Masukkeun track atanapi pilih demo, pilih level, klik Start, bandingkeun A/B, sareng ekspor ke format yang dipilih.
Uji otomatis (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Syarat

Browser moder (Chrome / Edge 120+ disarankan); ekspor OGG Opus pentingkeun Chromium nganggo WebCodecs AudioEncoder.

## Catetan

- Output diatur kana tingkat suara kuat (-8 hingga sekitar -4 LUFS), jauh diatas musik streaming biasa: mulaikeun volume sistem ke minimum, sareng hindari sesi headphone panjang.
- Audio dikonversi cuma di memorinya tab saat ini, tanpa dikirimkeun.

## Lisénsi & Kredit

Kode proyek tanpa lisensi open-source eksplisit; lamejs/LAME yang dibundel di bawah LGPL-3.0 — lihat THIRD_PARTY_NOTICES.md.

---

Pikeun leuwih jéntré, screenshots jeung dokuméntasi lengkep, tingali [Bacaan Basa Cina Nu Dibasajankeun](../../../README.md)

