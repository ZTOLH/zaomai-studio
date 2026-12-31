[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB — Browser Loudness Blaster

Ur c'heflusker sonerezh kreñv a-walc'h, evit ar merdeer hepken. Lakaat un heuliad, dibab ul live nerzh, ha reiñ/ezporzhiañ pep tra lec'hel gant JavaScript DSP. N'eus backend ebet, n'eus pellgargadenn ebet, n'eus kennask ebet — digeriñ index.html hepken.

## Perzhioù

- Pevar live kreskiñ: Normal / Super / Pro Max / Firecracker Blast, o klask -8.0 da -3.5 LUFS
- JavaScript DSP live skouer glan: EQ, lenner, klip kalet, saturadur tanh, bit-crush, gwaskañ/bevenniñ, kreñvder BS.1770-4 ha normalizadur gwir-pik
- Mont e-barzh: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (300 MB d'ar muiañ / 10 munutenn)
- 7 stumm ezporzhiañ (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), ouzhpenn ur pakad ZIP 4 live hag ur PNG keñveriañ 1600×1200
- Daou hent demo sintezet enkorfet, keñveriañ A/B ha testennoù DSP/ezporzhiañ emgefre

## Loc' hañ buan

Digeriñ `index.html` e Chrome / Edge 120+ pe gweladenniñ an [live demo](https://ztolh.github.io/zaomai-studio/).
Lakait un ton pe dibabit un demo, dibabit ul live, klikit war Start, keñveriit A/B hag ezporzhiit er stumm dibabet ganeoc'h.
Testennoù emgefre (Nodenn 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Reoù ret

Merdeer modern (Chrome / Edge 120+ erbedet); Ret eo kaout Chromium gant WebCodecs AudioEncoder evit ezporzhiañ OGG Opus.

## Notenn

- Mestroniet eo an disoc'h kreñv (-8 da war-dro -4 LUFS), kalz uheloc'h eget ar sonerezh streaming normal: krogit gant mouezh ar reizhiad da nebeutañ ha diwallit ouzh ar prantadoù hir gant ar c'hefluskerioù.
- N'eo digodet ar son nemet e memor an ivinell bremanel ha ne vez ket pellgarget biskoazh.

## Aotre & titouroù

N'eus aotre digor splann ebet gant kod ar raktres; bundled lamejs / LAME is LGPL-3.0 — see THIRD_PARTY_NOTICES.md.

---

Evit muioc'h a munudoù, skramm-lastez ha teuliadur leun, gwelit ar [README Sinaek eeunaet](../../../README.md)

