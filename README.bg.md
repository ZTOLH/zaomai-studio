[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · **Български** · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# ZAOMAI LAB — Генератор на сила на звука в браузъра

Напълно статичен генератор на много силна музика, работещ само в браузъра. Пуснете парче, изберете ниво на интензивност и цялото рендиране и експортиране се извършва локално с JavaScript DSP. Без сървър, без качвания, без вход — просто отворете index.html.

## Основни функции

- Четири нарастващи нива: Normal / Super / Pro Max / Фойерверкен взрив, цел -8,0 до -3,5 LUFS
- Чист DSP на ниво проба в JavaScript: EQ, drive, hard clip, tanh насищане, bit-crush, компресия/limiter, BS.1770-4 loudness и true-peak нормализация
- Вход: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (макс. 300 MB / 10 мин)
- 7 формата за експорт (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), плюс ZIP пакет с 4 нива и сравнителна PNG 1600×1200
- Две вградени синтезирани демо парчета, A/B сравнение и автоматични DSP/експорт тестове

## Бърз старт

Отворете `index.html` в Chrome / Edge 120+ или посетете [живата демонстрация](https://ztolh.github.io/zaomai-studio/).
Пуснете парче или изберете демо, изберете ниво, щракнете Start, сравнете A/B и експортирайте в желания формат.
Автоматични тестове (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Системни изисквания

Съвременен браузър (препоръчва се Chrome / Edge 120+); експортът OGG Opus изисква Chromium с WebCodecs AudioEncoder.

## Бележки

- Изходът е много силно мастериран (-8 до около -4 LUFS), значително по-силен от обикновената стрийминг музика: започнете с минимална системна сила на звука и избягвайте продължително слушане със слушалки.
- Звукът се декодира само в паметта на текущия раздел и никога не се качва.

## Лиценз и признание

Кодът на проекта няма изричен лиценз с отворен код; включеният lamejs / LAME е LGPL-3.0 — вижте THIRD_PARTY_NOTICES.md.

---

За всички подробности, екранни снимки и технически бележки вижте [Пълна документация на китайски](README.md)

