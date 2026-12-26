[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · **Hausa** · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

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

Don cikakkun bayanai, hotunan allo da bayanan fasaha, duba [Cikakken Takardar Sinanci](README.md)

