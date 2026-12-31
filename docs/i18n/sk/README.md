[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Browser Loudness Blaster

Čisto statický, len pre prehliadač hlasný hudobný generátor. Vložte skladbu, vyberte úroveň intenzity a všetko lokálne vykreslite/exportujte pomocou JavaScript DSP. Žiadne backend, žiadne nahrávanie, žiadne prihlásenie ⁇ jednoducho otvorte index.html.

## Vytváranie

- Štyri eskalujúce úrovne: Normálny / Super / Pro Max / Firecracker Blast, zameraný na -8.0 až -3.5 LUFS
- Čisté JavaScript DSP na úrovni vzorky: EQ, disk, pevná klipka, tanh nasýtenie, bitové rozdrvenie, kompresia / obmedzenie, BS.1770-4 hlasitosť a normalizácia pravého vrcholu
- Vstupy: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (maximálne 300 MB / 10 min.)
- 7 exportných formátov (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), plus 4-úrovňový ZIP balík a porovnávací PNG 1600 × 1200
- Dve vstavané syntetizované demo skladby, A/B porovnanie a automatizované testy DSP/export

## Rýchly začiatok

Otvorte `index.html` v Chrome / Edge 120+ alebo navštívte [živú demo] ((https://ztolh.github.io/zaomai-studio/).
Zadajte skladbu alebo vyberte si demo, vyberte úroveň, kliknite na Start, porovnajte A/B a exportujte vo zvolenom formáte.
Automatizované skúšky (základný uzol 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Požiadavky

Moderný prehliadač (odporúčané Chrome / Edge 120+); export OGG Opus vyžaduje Chromium s WebCodecs AudioEncoder.

## Poznámky

- Výstup sa ovláda hlasno (-8 až asi -4 LUFS), ďaleko nad bežným streamovaním hudby: začnite s minimálnou hustotou systému a vyhýbajte sa dlhým stretnutiam so sluchátkami.
- Zvuk sa dekóduje iba v pamäti aktuálnej karty a nikdy nie je nahraný.

## Licencia a kreditné prostriedky

Kód projektu nemá žiadnu explicitnú licenciu otvoreného zdroja; balík lamejs / LAME je LGPL-3.0 ⁇ pozri THIRD_PARTY_NOTICES.md.

---

Ďalšie podrobnosti, screenshoty a úplná dokumentácia nájdete v [Úplné zjednodušené čínske čítačky](../../../README.md)

