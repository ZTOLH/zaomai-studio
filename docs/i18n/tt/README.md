[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB — Browser Loudness Blaster

Төгәл һәм браузер өчен җитәрлек, күпкә җитәрлек була, җитәрлек үзенә күрсәтә. Күрсәте, үзенә күрсәтә, һәм JavaScript DSP аркылы үзенә күрсәтә. Беренсе була, үзенә күрсәтә, үзенә күрсәтә, үзенә күрсәтә — индекс.html-гә күчә.

## Функцияләр

- Төгәл һәм җитәрлек була: Нормал / Супер / Про Макс / Фиреккер Бласт, -8.0 ләгәнге -3.5 LUFS-га тәкъдим ителә.
- Төгәл сәйәхәт һәм JavaScript DSP: EQ, drive, hard clip, tanh saturation, bit-crush, compression/limiting, BS.1770-4 loudness һәм true-peak normalization
- Күрсәте: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (максимум 300 МБ / 10 минут)
- 7 экспорт форматы (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), һәм 4-сезгә ZIP бүлек, һәм 1600×1200 төгәл сәйәхәт PNG
- Әйләнмәләр: 2 үзенә күрсәтә, A/B салынган, автоматик DSP/экспорт тестләре

## Тиздән башлау

`index.html` ачылган Chrome / Edge 120+ күрән яки [жәй тәкъдим](https://ztolh.github.io/zaomai-studio/) күрәлә.
Тракт дәвамында яки тәкъдимны танып, сапын танып, "Башлангыч" басып, А/В нәтиҗәләрен салып, төзәтмәләрне һәм форматларны сайла.
Автоматик тестләр (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Таләпләр

Якты браузер (Chrome / Edge 120+ күрән, төзәтмәләр күрән); OGG Opus экспорт өчен Chromiumда WebCodecs AudioEncoder кирәк.

## Искәрмәләр

- Нәтиҗә — күп һәм төгәл булган (—8 га —4 LUFS) — нормалык теләк өчен күп, системалы күрән күрән башланган һәм уңай була.
- Аудио текшерелә һәм үзенең табигатында һәм яхшы күрән булмый.

## Лицензия һәм кредитлар

Проект коды — ачылган ачылган лицензия була; бирелгән lamejs / LAME — LGPL-3.0 — THIRD_PARTY_NOTICES.md өчен.

---

Тулырак мәгълүмат, скриншотлар һәм тулы документлар өчен [Тулысынча гадиләштерелгән кытай теленнән укырга](../../../README.md)

