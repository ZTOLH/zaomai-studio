[简体中文](README.md) · **English** · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# ZAOMAI LAB — Browser Loudness Blaster

A purely static, browser-only loud music generator. Drop in a track, pick an intensity level, and render/export everything locally with JavaScript DSP. No backend, no uploads, no login — just open index.html.

## Key Features

- Four escalating levels: Normal / Super / Pro Max / Firecracker Blast, targeting -8.0 to -3.5 LUFS
- Pure sample-level JavaScript DSP: EQ, drive, hard clip, tanh saturation, bit-crush, compression/limiting, BS.1770-4 loudness and true-peak normalization
- Inputs: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max 300 MB / 10 min)
- 7 export formats (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), plus a 4-level ZIP bundle and a 1600×1200 comparison PNG
- Two built-in synthesized demo tracks, A/B comparison and automated DSP/export tests

## Quick Start

Open `index.html` in Chrome / Edge 120+ or visit the [live demo](https://ztolh.github.io/zaomai-studio/).
Drop in a track or choose a demo, pick a level, click Start, compare A/B and export in your chosen format.
Automated tests (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Requirements

Modern browser (Chrome / Edge 120+ recommended); OGG Opus export requires Chromium with WebCodecs AudioEncoder.

## Notes

- Output is mastered loud (-8 to about -4 LUFS), far above normal streaming music: start with system volume at minimum and avoid long headphone sessions.
- Audio is decoded only in the current tab's memory and never uploaded.

## License & Credits

Project code has no explicit open-source license; bundled lamejs / LAME is LGPL-3.0 — see THIRD_PARTY_NOTICES.md.

---

For full details, screenshots and technical notes, see [Full Chinese documentation](README.md)
