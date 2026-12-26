[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB — Mai Fashe Sauti a Burauza

Mai samar da kiɗa mai ƙarfi sosai, cikakken tsaye, wanda ke aiki a burauza kaɗai. Saka waƙa, zaɓi matakin ƙarfi, sannan samar da fitarwa duka a gida ta DSP na JavaScript. Babu uwar garken, babu lodawa, babu shiga — buɗe index.html kawai.

## Manyan Siffofi

- Matakai huɗu masu ƙarfi: Normal / Super / Pro Max / Firecracker Blast, manufa -8.0 zuwa -3.5 LUFS
- Tsaftataccen DSP na JavaScript matakin samfur: EQ, drive, yanke mai ƙarfi, tanh saturation, bit-crush, compression/limiting, daidaita ƙarfi BS.1770-4 da true-peak
- Shigarwa: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (matsakaicin 300 MB / minti 10)
- Tsarin fitarwa 7 (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), kunshin ZIP na matakai 4 da hoton kwatance 1600×1200
- Waƙoƙin gwaji guda biyu da aka haɗa, kwatancen A/B da gwaje-gwajen DSP/fitarwa ta atomatik

## Fara Da Sauri

Buɗe `index.html` a Chrome / Edge 120+ ko ziyarci [gwajin kai tsaye](https://ztolh.github.io/zaomai-studio/).
Saka waƙa ko zaɓi gwaji, zaɓi mataki, danna Start, kwatanta A/B kuma fitar da tsarin da kake so.
Gwaje-gwaje na atomatik (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Abubuwan Da Ake Bukata

Burauza ta zamani (Chrome / Edge 120+ an ba da shawara); fitar da OGG Opus yana buƙatar Chromium mai WebCodecs AudioEncoder.

## Bayanan Kula

- An ƙara wa fitarwa ƙarfi sosai (-8 zuwa kusan -4 LUFS), nesa da kiɗan yawo na yau da kullun: fara da ƙaramin sautin tsarin kuma guji amfani da belun kunne na dogon lokaci.
- Ana fassara sauti a cikin ƙwaƙwalwar shafin yanzu kaɗai kuma ba a taɓa lodawa ba.

## Lasisi da Godiya

Lambar aikin ba ta da takamaiman lasisin buɗaɗɗen tushe; lamejs / LAME da aka haɗa LGPL-3.0 ne — duba THIRD_PARTY_NOTICES.md.

---

Don cikakkun bayanai, hotunan allo da bayanan fasaha, duba [Cikakken Takardar Sinanci](../../../README.md)

