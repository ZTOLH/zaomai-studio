[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB — Гъал-гъал музыкадин лаборатория

Браузерда тек static музыкадин generator. Маниachy сӏериз качир, гъал-гъалдин севийе айлахь, DSP локальный ийида ва экспорт ийида; backend, upload, login авач, `index.html` клик ягъиз ишлейда.

## Функциялар

- Кьуд севийе: Normal / Super / Pro Max / Firecracker, -8.0..-3.5 LUFS
- JavaScript DSP: EQ, drive, hard clip, tanh, bit crush, compressor/limiter, BS.1770-4
- MP3/WAV/FLAC/OGG/M4A/AAC/Opus/AIFF/WebM, 300 MB, 10 минут
- 7 экспорт формат, кьуд севийе ZIP ва 1600×1200 PNG
- Кьве синтез намуна, A/B ва 7 форматдин тест

## Ваддик Башлаву

`index.html` клик (Chrome / Edge 120+) яки [онлайн демо](https://ztolh.github.io/zaomai-studio/).
Маниа ачир, севийе айлахь, 「开始炸麦」 ва экспорт.
Тест (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Талабар

Заманави браузер (Chrome / Edge 120+); OGG Opus патал WebCodecs AudioEncoder.

## Кьетӏен ахвар

- Чикьин loudness (-8..-4 LUFS):системдин сес авал агъа ягъиз, наушник яв гъичиз чӏухмаз.
- Аудио тек tab-дин памятьда decode ийида, сервердиз садни рана ийизвач.

## Лицензия ва рахмет

Код патал license авач; lamejs / LAME LGPL-3.0, THIRD_PARTY_NOTICES.md.

---

Вириrolysis Details, сиретар ва тафсифат патал [Китай чӏалдин сад-сад README](../../../README.md)

