[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · **Filipino** · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# ZAOMAI LAB — Browser Loudness Blaster

Isang purong static, browser-only na generator ng malakas na musika. I-drop ang isang track, pumili ng antas ng intensity, at ang buong rendering at export ay ginagawa nang lokal gamit ang JavaScript DSP. Walang backend, walang upload, walang login — buksan lamang ang index.html.

## Mga Pangunahing Tampok

- Apat na tumataas na antas: Normal / Super / Pro Max / Paputok na Pagsabog, target -8,0 hanggang -3,5 LUFS
- Purong sample-level JavaScript DSP: EQ, drive, hard clip, tanh saturation, bit-crush, compression/limiter, BS.1770-4 loudness at true-peak normalization
- Input: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max 300 MB / 10 min)
- 7 format ng export (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), plus 4-level ZIP bundle at 1600×1200 comparison PNG
- Dalawang built-in synthesized demo track, A/B comparison at automated DSP/export tests

## Mabilis na Pagsisimula

Buksan ang `index.html` sa Chrome / Edge 120+ o bisitahin ang [live demo](https://ztolh.github.io/zaomai-studio/).
I-drop ang track o pumili ng demo, pumili ng antas, i-click ang Start, ikumpara ang A/B at i-export sa napiling format.
Mga automated test (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Mga Kinakailangan sa System

Modern na browser (inirerekomenda ang Chrome / Edge 120+); ang OGG Opus export ay nangangailangan ng Chromium na may WebCodecs AudioEncoder.

## Mga Tala

- Ang output ay mastered nang napakalakas (-8 hanggang humigit-kumulang -4 LUFS), mas malakas kaysa karaniwang streaming music: simulan sa pinakamababang volume ng system at iwasan ang matagal na paggamit ng headphones.
- Ang audio ay dine-decode lamang sa memorya ng kasalukuyang tab at hindi kailanman ina-upload.

## Lisensya at Kredito

Ang code ng proyekto ay walang tahasang open-source license; ang kasamang lamejs / LAME ay LGPL-3.0 — tingnan ang THIRD_PARTY_NOTICES.md.

---

Para sa buong detalye, screenshot at teknikal na tala, tingnan ang [Buong dokumentasyong Tsino](README.md)

