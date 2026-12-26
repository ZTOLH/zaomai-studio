[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · **Українська** · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# ZAOMAI LAB — Генератор гучного звуку в браузері

Цілком статичний генератор гучного музичного звуку, що працює виключно в браузері. Перетягніть трек, виберіть рівень інтенсивності — увесь рендеринг і експорт виконуються локально засобами JavaScript DSP. Без сервера, без завантаження файлів, без входу — просто відкрийте index.html.

## Ключові можливості

- Чотири наростаючі рівні: Normal / Super / Pro Max / Вибух петарди, цільові значення -8,0 до -3,5 LUFS
- Чистий DSP на рівні семплів у JavaScript: EQ, drive, hard clip, tanh-насичення, bit-crush, компресія/лімітер, гучність BS.1770-4 і нормалізація true-peak
- Вхід: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (макс. 300 МБ / 10 хв)
- 7 форматів експорту (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), а також ZIP-набір із 4 рівнями та png-порівняння 1600×1200
- Два вбудовані синтезовані демотреки, порівняння A/B та автоматичні тести DSP/експорту

## Швидкий старт

Відкрийте `index.html` у Chrome / Edge 120+ або перейдіть на [онлайн-демо](https://ztolh.github.io/zaomai-studio/).
Перетягніть трек або виберіть демо, виберіть рівень, натисніть Start, порівняйте A/B та експортуйте в потрібному форматі.
Автоматичні тести (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Системні вимоги

Сучасний браузер (рекомендовано Chrome / Edge 120+); експорт OGG Opus потребує Chromium із WebCodecs AudioEncoder.

## Примітки

- Результат майстровано дуже гучно (-8 до приблизно -4 LUFS), значно гучніше за звичайну стрімінгову музику: починайте з мінімальної гучності системи й уникайте тривалого прослуховування у навушниках.
- Аудіо декодується лише в пам'яті поточної вкладки й ніколи не завантажується на сервер.

## Ліцензія та авторство

Код проєкту не має явної відкритої ліцензії; включений lamejs / LAME — LGPL-3.0, див. THIRD_PARTY_NOTICES.md.

---

Усі деталі, скріншоти та технічні примітки див. у [Повна документація китайською](README.md)

