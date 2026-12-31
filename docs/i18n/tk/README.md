[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Brauzeriň Gatylyk Blasteri

Täze statik, diňe brauzer üçin sesli saz generator. Bir parça goýber, bir intensivlik derejesini saýla we JavaScript DSP bilen hemme zady ýerli rendirle / eksport et. Backend ýok, ýüklemeler ýok, giriş ýok ⁇ index.html aç

## Öňki aýratynlyklar

- Dört ýokary derejeli: Normal / Super / Pro Max / Firecracker Blast, -8.0-den -3.5 LUFS-e çenli
- Saf nusga düýpündäki JavaScript DSP: EQ, disk, hard klip, tanh saturasiýa, bit-çakmak, kompressiya/çeperleme, BS.1770-4 sesliligi we hakyky iň ýokary normallaşdyrma
- Girdiş: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (maks 300 MB / 10 min)
- 7 eksport formati (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), üstesine 4 gatly ZIP paket we 1600×1200 deňeşdirme PNG
- Iki sany synteze edilýän demo yzy, A/B deňeşdirme we otomatik DSP/export testi

## Tizden başlamak

`index.html`-i Chrome/Edge 120+-da aç ýa-da [live demo] (https://ztolh.github.io/zaomai-studio/) sahypasyna gidiň.
Bir parça goýber ýa-da bir nusgany saýla, bir düýbi saýla, Başla dep ugrat, A/B deňeşdirip saýlan formadyňda dahyl et.
Awtomatika testi (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Çykgytlar

Häzirki brauzeri (Chrome / Edge 120+ maslahat berilýär); OGG Opus eksport etmek üçin Chromium bilen WebCodecs AudioEncoder gerek.

## Ýapyklamalar

- Çykgyş gaty sesli (-8-den takmynan -4 LUFS), adaty saz akymyndan has ýokary: sistemanyň sesini iň azdan başla we köp wagtlyk qulaqça oturyşyklaryndan gaça dur.
- Ses diňe häzirki täbiň ýadynda çözülýär we hiç haçan ýüklenilmeýär.

## Lisans we kreditler

Projekt kodynda açyk çeşme lisansiýasy ýok; birleşdirilen lamejs / LAME LGPL-3.0 ⁇ seret THIRD_PARTY_NOTICES.md.

---

Galyberse - de, bu barada köpräk bilmek üçin [Gümraçlanan Çinçe okamak](../../../README.md)

