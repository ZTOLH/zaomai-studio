[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · **Nederlands** · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# ZAOMAI LAB — Browseluidheidsgenerator

Een volledig statische, browser-only generator voor luide muziek. Sleep een nummer binnen, kies een intensiteitsniveau en render/exporteer alles lokaal met JavaScript-DSP. Geen backend, geen uploads, geen login — open gewoon index.html.

## Belangrijkste functies

- Vier oplopende niveaus: Normaal / Super / Pro Max / Vuurwerkknaller, gericht op -8,0 tot -3,5 LUFS
- Puur sample-niveau JavaScript-DSP: EQ, drive, hard clipping, tanh-verzadiging, bit-crush, compressie/limiting, BS.1770-4-luidheid en true-peak-normalisatie
- Invoer: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max. 300 MB / 10 min)
- 7 exportformaten (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), plus een ZIP-pakket met 4 niveaus en een 1600×1200-vergelijkings-PNG
- Twee ingebouwde gesynthetiseerde demotracks, A/B-vergelijking en geautomatiseerde DSP-/exporttests

## Snel aan de slag

Open `index.html` in Chrome / Edge 120+ of ga naar de [live demo](https://ztolh.github.io/zaomai-studio/).
Sleep een nummer binnen of kies een demo, kies een niveau, klik op Start, vergelijk A/B en exporteer in het gewenste formaat.
Geautomatiseerde tests (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Systeemvereisten

Moderne browser (Chrome / Edge 120+ aanbevolen); voor OGG Opus-export is Chromium met WebCodecs AudioEncoder vereist.

## Opmerkingen

- De uitvoer is luid gemasterd (-8 tot ongeveer -4 LUFS), veel luider dan normale streamingmuziek: begin met het systeemvolume op minimaal en vermijd langdurig koptelefoongebruik.
- Audio wordt alleen in het geheugen van het huidige tabblad gedecodeerd en nooit geüpload.

## Licentie & bronvermelding

Projectcode heeft geen expliciete opensourcelicentie; de meegeleverde lamejs / LAME is LGPL-3.0 — zie THIRD_PARTY_NOTICES.md.

---

Alle details, schermafbeeldingen en technische notities vindt u in [Volledige Chinese documentatie](README.md)

