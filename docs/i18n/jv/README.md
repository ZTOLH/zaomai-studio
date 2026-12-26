[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Blaster Loudness Browser

Generator musik sing mung statis, browser-mung. Nglebokake trek, pilih level intensitas, lan render / ekspor kabeh kanthi lokal nganggo JavaScript DSP. Ora ana backend, ora upload, ora mlebu ⁇ bukak index.html.

## Fitur

- Papat tingkat escalating: Normal / Super / Pro Max / Firecracker Blast, target -8.0 kanggo -3.5 LUFS
- DSP JavaScript tingkat sampel murni: EQ, drive, klip keras, saturasi tanh, bit-crush, kompresi / watesan, BS.1770-4 ketinggian lan normaalisasi puncak nyata
- Input: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max 300 MB / 10 min)
- 7 format ekspor (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), ditambah bundel ZIP 4 tingkat lan comparison PNG 1600×1200
- Rong trek demo sintesis sing dibangun, perbandingan A / B lan tes DSP / ekspor otomatis

## Wiwit cepet

Bukak `index.html` ing Chrome / Edge 120+ utawa bukak [demo urip](https://ztolh.github.io/zaomai-studio/).
Ngundhuh trek utawa milih demo, pilih level, klik Mulai, mbandhingake A / B lan ekspor ing format sing dipilih.
Tes otomatis (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Syarat

Browser modern (Chrome / Edge 120+ dianjurake); ekspor OGG Opus mbutuhake Chromium kanthi WebCodecs AudioEncoder.

## Cathetan

- Output diwasa kanthi swara (-8 nganti udakara -4 LUFS), luwih dhuwur tinimbang musik streaming normal: wiwiti kanthi volume sistem paling sithik lan aja sesi headphone sing dawa.
- Audio mung dicode ing memori tab saiki lan ora pernah diunggah.

## Lisensi & Kredit

Kode proyek ora duwe lisensi open-source sing jelas; lamejs / LAME bundled LGPL-3.0 ⁇ deleng THIRD_PARTY_NOTICES.md.

---

Kanggo rincian liyane, gambar layar lan dokumentasi lengkap, deleng [README Cina sing Diprasajahi Lengkap](../../../README.md)

