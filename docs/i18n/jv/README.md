[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB — Browser Loudness Blaster

A murni statis, browser-mung generator musik banter. Selehake trek, pilih tingkat intensitas, lan render/ekspor kabeh kanthi lokal nganggo JavaScript DSP. Ora ana backend, ora ana unggahan, ora mlebu log — mung mbukak index.html.

## Fitur

- Papat tingkat eskalasi: Normal / Super / Pro Max / Firecracker Blast, target -8.0 nganti -3.5 LUFS
- DSP JavaScript tingkat conto murni: EQ, drive, klip hard, saturasi tanh, bit-crush, kompresi / mbatesi, BS.1770-4 swara lan normalisasi puncak sejati
- Input: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (maksimal 300 MB / 10 menit)
- 7 format ekspor (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), ditambah paket ZIP 4 tingkat lan 1600 × 1200 perbandingan PNG
- Loro trek demo sing disintesis, perbandingan A / B lan tes DSP / ekspor otomatis

## Wiwit cepet

Bukak `index.html` ing Chrome / Edge 120+ utawa ngunjungi [live demo] ((https://ztolh.github.io/zaomai-studio/).
Drop ing trek utawa milih demo, pilih tingkat, klik Mulai, mbandhingaké A / B lan ngekspor ing format sing dipilih.
Tes otomatis (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Syarat

Browser modern (Chrome / Edge 120+ dianjurake); Ekspor OGG Opus mbutuhake Chromium kanthi WebCodecs AudioEncoder.

## Cathetan

- Output dikuasai kanthi banter (-8 nganti udakara -4 LUFS), luwih dhuwur tinimbang musik streaming normal: wiwiti kanthi volume sistem minimal lan aja nganti sesi headphone sing dawa.
- Audio mung didhekode ing memori tab saiki lan ora tau diunggah.

## Lisensi & Kredit

Kode proyek ora duwe lisensi sumber terbuka sing eksplisit; bundled lamejs / LAME punika LGPL-3.0 - ndeleng THIRD_PARTY_NOTICES.md.

---

Kanggo rincian liyane, gambar layar lan dokumentasi lengkap, deleng [README Cina sing Diprasajahi Lengkap](../../../README.md)

