[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB - Brauzeriň sesini peseltmek

Diňe statiki, brauzerde diňe sesli generator. Trackolda taşlaň, intensiwlik derejesini saýlaň we JavaScript DSP bilen hemme zady ýerli görnüşde görkeziň / eksport ediň. Yzky sahypa ýok, ýükleme ýok, giriş ýok - diňe index.html açyň.

## Öňki aýratynlyklar

- Dört ýokarlanýan dereje: -8.0 -3.5 LUFS nyşana alýan adaty / Super / Pro Max / Firecracker partlamasy
- Arassa nusga derejeli JavaScript DSP: EQ, disk, gaty gysgyç, tanh doýgunlygy, bitirmek, gysmak / çäklendirmek, BS.1770-4 gaty ses we hakyky pik kadalaşma
- Girişler: MP3, WAV, FLAC, OGG / OGA, M4A, AAC, Opus, AIFF / AIF, WebM (iň ýokary 300 MB / 10 min)
- 7 eksport formaty (WAV 16/24 / 32f, MP3, FLAC, OGG Opus, AIFF), 4 derejeli ZIP bukjasy we 1600 × 1200 deňeşdirme PNG
- Içinde sintez edilen demo ýollary, A / B deňeşdirme we awtomatiki DSP / eksport synaglary

## Tizden başlamak

Chrome / Edge 120+ -da `index.html` açyň ýa-da [göni ýaýlymda] (https://ztolh.github.io/zaomai-studio/) giriň.
Trackolda taşlaň ýa-da demo saýlaň, derejäni saýlaň, Başlamak düwmesine basyň, A / B deňeşdiriň we saýlan formatda eksport ediň.
Awtomatlaşdyrylan synaglar (düwün 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Çykgytlar

Häzirki zaman brauzeri (Chrome / Edge 120+ maslahat berilýär); OGG Opus eksporty, WebCodecs AudioEncoder bilen Hromy talap edýär.

## Ýapyklamalar

- Çykyş gaty güýçli özleşdirilýär (-8-den -4 LUFS), adaty akym sazyndan has ýokary: iň azyndan ulgamyň sesinden başlaň we nauşnik sessiýalaryndan gaça duruň.
- Ses diňe häzirki goýmanyň ýadynda kodlanýar we hiç haçan ýüklenmeýär.

## Lisans we kreditler

Taslamanyň kody açyk çeşme ygtyýarnamasy ýok; birikdirilen lamejler / LAME LGPL-3.0 - THIRD_PARTY_NOTICES.md serediň.

---

Galyberse - de, bu barada köpräk bilmek üçin [Gümraçlanan Çinçe okamak](../../../README.md)

