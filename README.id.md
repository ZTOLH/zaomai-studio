[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · **Bahasa Indonesia** · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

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

Untuk detail lengkap, tangkapan layar dan catatan teknis, lihat [Dokumentasi lengkap bahasa Mandarin](README.md)

