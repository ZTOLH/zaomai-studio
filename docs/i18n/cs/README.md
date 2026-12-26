[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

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

Podrobnosti, snímky obrazovky a technické poznámky najdete v [Úplná čínská dokumentace](../../../README.md)

