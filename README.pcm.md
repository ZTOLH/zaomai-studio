[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · **Nigerian Pidgin** · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# ZAOMAI LAB — Browser Loudness Blaster

One purely static, browser-only loud music generator. Drop one track, pick di intensity level, and render/export everything locally with JavaScript DSP. No backend, no upload, no login — just open index.html.

## Di Main Thing Dem

- Four levels wey dey go up: Normal / Super / Pro Max / Firecracker Blast, target -8.0 to -3.5 LUFS
- Pure sample-level JavaScript DSP: EQ, drive, hard clip, tanh saturation, bit-crush, compression/limiting, BS.1770-4 loudness and true-peak normalization
- Inputs: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max 300 MB / 10 min)
- 7 export formats (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), 4-level ZIP bundle and 1600×1200 comparison PNG
- Two synthesized demo tracks inside, A/B comparison and automated DSP/export tests

## How to Start Am Quick

Open `index.html` for Chrome / Edge 120+ or visit di [live demo](https://ztolh.github.io/zaomai-studio/).
Drop one track or choose demo, pick di level, click Start, compare A/B and export with di format you want.
Automated tests (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Wetin You Need

Modern browser (Chrome / Edge 120+ best); OGG Opus export need Chromium wey get WebCodecs AudioEncoder.

## Take Note

- Di output dey mastered loud (-8 to about -4 LUFS), well above normal streaming music: start with system volume for minimum and no dey use headphone for long time.
- E only dey decode audio inside di current tab memory and e no go upload am.

## License & Credit

Di project code no get explicit open-source license; di lamejs / LAME inside na LGPL-3.0 — check THIRD_PARTY_NOTICES.md.

---

For all di details, screenshots and technical notes, check [Full Chinese Doc](README.md)

