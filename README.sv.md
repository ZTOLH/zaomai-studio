[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · **Svenska** · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# ZAOMAI LAB — Webbläsarens ljudstyrkegenerator

En helt statisk ljudstyrkegenerator som enbart körs i webbläsaren. Släpp in ett spår, välj intensitetsnivå och rendera/exportera allt lokalt med JavaScript DSP. Ingen server, inga uppladdningar, ingen inloggning — öppna bara index.html.

## Huvudfunktioner

- Fyra stegrande nivåer: Normal / Super / Pro Max / Fyrverkerismäll, mål -8,0 till -3,5 LUFS
- Ren DSP på sample-nivå i JavaScript: EQ, drive, hard clip, tanh-mättnad, bit-crush, komprimering/limiter, BS.1770-4-ljudstyrka och true-peak-normalisering
- Indata: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max 300 MB / 10 min)
- 7 exportformat (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), plus ZIP-paket med 4 nivåer och jämförelse-PNG 1600×1200
- Två inbyggda syntetiserade demospår, A/B-jämförelse och automatiska DSP-/exporttester

## Snabbstart

Öppna `index.html` i Chrome / Edge 120+ eller besök [live-demon](https://ztolh.github.io/zaomai-studio/).
Släpp in ett spår eller välj ett demo, välj nivå, klicka Start, jämför A/B och exportera i önskat format.
Automatiska tester (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Systemkrav

Modern webbläsare (Chrome / Edge 120+ rekommenderas); OGG Opus-export kräver Chromium med WebCodecs AudioEncoder.

## Anteckningar

- Utdata är kraftigt mastrad (-8 till ca -4 LUFS), långt högre än vanlig strömningsmusik: börja med systemvolymen på minimum och undvik långvarigt hörlursbruk.
- Ljud avkodas endast i den aktuella flikens minne och laddas aldrig upp.

## Licens och erkännanden

Projektkoden har ingen uttrycklig öppen källkodslicens; medföljande lamejs / LAME är LGPL-3.0 — se THIRD_PARTY_NOTICES.md.

---

Alla detaljer, skärmbilder och tekniska anteckningar finns i [Fullständig kinesisk dokumentation](README.md)

