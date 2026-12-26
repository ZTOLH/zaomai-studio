[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · **Русский** · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# ZAOMAI LAB — браузерный генератор громкого аудио

Полностью статический генератор «взрывного» звука, работающий только в браузере. Перетащите трек, выберите уровень — обработка и экспорт выполняются локально на JavaScript. Без сервера, загрузок и входа: просто откройте index.html.

## Ключевые возможности

- Четыре нарастающих уровня: Normal / Super / Pro Max / Firecracker, целевая громкость от -8,0 до -3,5 LUFS
- Чистый JavaScript DSP на уровне сэмплов: EQ, драйв, хард-клиппинг, tanh-насыщение, бит-крашинг, компрессия/лимитинг, измерение BS.1770-4 и нормализация по true peak
- Вход: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (до 300 МБ и 10 минут)
- 7 форматов экспорта (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), ZIP со всеми уровнями и PNG-отчёт 1600×1200
- Два встроенных синтезированных демо-трека, сравнение A/B и автотесты

## Быстрый старт

Откройте `index.html` в Chrome / Edge 120+ или [онлайн-демо](https://ztolh.github.io/zaomai-studio/).
Перетащите трек или выберите демо, укажите уровень, нажмите «Старт», сравните A/B и экспортируйте.
Автотесты (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Требования

Современный браузер (лучше Chrome / Edge 120+); экспорт OGG Opus требует Chromium с WebCodecs AudioEncoder.

## Примечания

- Результат имеет финальную громкость (-8…около -4 LUFS), намного выше обычных стриминговых треков: начните с минимальной громкости системы и избегайте долгого прослушивания в наушниках.
- Аудио декодируется только в памяти текущей вкладки и никуда не отправляется.

## Лицензия и авторство

Код проекта не имеет явной лицензии с открытым исходным кодом; lamejs / LAME — LGPL-3.0, см. THIRD_PARTY_NOTICES.md.

---

Полные детали, скриншоты и технические заметки см. в [Полная документация на китайском](README.md)
