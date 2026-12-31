[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Brawser sesliligi blaster

Täze statik, diňe tarapyndan gürültülü muziki generator. Trajka düşürip, güýçlilygy saýla we JavaScript DSP bilen ýerli derejede ähli zady render/eksport et. Ýagdaý ýok, yüklemän, giriş bolman ⁇ index.html açylýar.

## Öňki aýratynlyklar

- Dört derejede: Normal / Super / Pro Max / Firecracker Blast, -8.0 -3.5 LUFS
- Tämiz nusga düzewi JavaScript DSP: EQ, sürüji, agyr klip, tanh doýgunlylygy, bit-crush, gysgalma/mähelleme, BS.1770-4 sesliligi we hakyky çakyry normallaşmak
- Girdiler: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (maksimum 300 MB / 10 min)
- 7 daşary çykyş formatlary (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), artyk 4 derejeli ZIP paket we 1600×1200 deňeşdirme PNG
- Iki gurluşykly sintetik demo-track, A/B deňeşdirme we avtomatik DSP/sortyş testi

## Tizden başlamak

Chrome / Edge 120+ -de `index.html` açyň ýa-da [dirik demo](https://ztolh.github.io/zaomai-studio/-i görüň.
Bir trajka düşürip ýa-da demo saýlaň, bir derejä çykaryň, Başlap basyň, A/B deňeşdirip, saýlan formatyňy eksport ediň.
Awtomatlaşdyrylýan testiler (Noda 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Çykgytlar

Häzirki tarapyndan barlaýjy (Chrome / Edge 120+ maslahat berilýär); OGG Opus eksport üçin WebCodecs AudioEncoder bilen Chromium gerek.

## Ýapyklamalar

- Çykyş sesli (-8 -4 LUFS) gürültü bilen başartylýar, bu normal stream aýdymdan has ýokary: sistemanyň sesini minimumda ulanmaga başla we uzyn sesiýadan gaça dur.
- Saýlagy diňe häzirki tab ýadynda çözülýär we hiç haçan yüklenmeýär.

## Lisans we kreditler

Proýekt kodynyň açyk-başdan serişdesine rugsat berilmeýär; guşalan lamejs / LAME LGPL-3.0 ⁇ gör III_PARTY_NOTICES.md

---

Galyberse - de, bu barada köpräk bilmek üçin [Gümraçlanan Çinçe okamak](../../../README.md)

