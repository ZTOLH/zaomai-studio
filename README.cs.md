[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · **Čeština** · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# ZAOMAI LAB — Generátor hlasité hudby v prohlížeči

Čistě statický generátor hlasité hudby fungující výhradně v prohlížeči. Přetáhněte skladbu, zvolte úroveň intenzity a veškeré vykreslení i export probíhá lokálně pomocí JavaScript DSP. Bez serveru, bez nahrávání, bez přihlášení — stačí otevřít index.html.

## Hlavní funkce

- Čtyři stupňující se úrovně: Normal / Super / Pro Max / Ohňostrojová rána, cílová hlasitost -8,0 až -3,5 LUFS
- Čisté DSP na úrovni vzorků v JavaScriptu: EQ, drive, hard clip, tanh saturace, bit-crush, komprese/limitace, hlasitost BS.1770-4 a normalizace true-peak
- Vstupy: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max. 300 MB / 10 min)
- 7 formátů exportu (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), plus ZIP balíček se 4 úrovněmi a srovnávací PNG 1600×1200
- Dvě vestavěné syntetizované demo skladby, porovnání A/B a automatizované testy DSP/exportu

## Rychlý start

Otevřete `index.html` v Chrome / Edge 120+ nebo navštivte [živé demo](https://ztolh.github.io/zaomai-studio/).
Přetáhněte skladbu nebo zvolte demo, vyberte úroveň, klikněte na Start, porovnejte A/B a exportujte v požadovaném formátu.
Automatizované testy (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Systémové požadavky

Moderní prohlížeč (doporučeno Chrome / Edge 120+); export OGG Opus vyžaduje Chromium s WebCodecs AudioEncoder.

## Poznámky

- Výstup je nahlas masterovaný (-8 až přibližně -4 LUFS), výrazně hlasitější než běžná streamovací hudba: začněte s minimální hlasitostí systému a vyhněte se dlouhému poslechu ve sluchátkách.
- Zvuk je dekódován pouze v paměti aktuální záložky a nikdy se nenahrává.

## Licence a poděkování

Kód projektu nemá výslovnou open-source licenci; přibalený lamejs / LAME je LGPL-3.0 — viz THIRD_PARTY_NOTICES.md.

---

Podrobnosti, snímky obrazovky a technické poznámky najdete v [Úplná čínská dokumentace](README.md)

