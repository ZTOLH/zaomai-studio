[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Browser Hlasnost Blaster

Čisté statický, hlasný generátor hudby len prehľadávača. Odložte skladbu, vyberte úroveň intenzity a zobrazte / vyvážite všetko lokálne s JavaScript DSP. Žiadny backend, žiadne uploady, žiadny prihlásenie ⁇ jednoducho otvor index.html.

## Vytváranie

- Štyria stupňa eskalacieho stupňa: Normálny / Super / Pro Max / Pevákový výbuch, zameraný na -8,0 až -3,5 LUFS
- DSP JavaScript na úrovni vzorky: EQ, disk, pevný klip, nasýtenosť tanh, bit-crush, stlačenie/obmedzenie, hlasitosť BS.1770-4 a normalizácia pravého vrcholu
- Vstupy: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max 300 MB / 10 min)
- 7 exportných formátov (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), plus 4-úrovnný súbor ZIP a porovnávací PNG 1600×1200
- Dve vstavané syntetické demo tracks, porovnanie A/B a automatizované testy DSP/exportu

## Rýchly začiatok

Otvorte `index.html` v Chrome / Edge 120+ alebo navštívte [live demo](https://ztolh.github.io/zaomai-studio/).
Vložte skladbu alebo vyberte demo, vyberte úroveň, kliknite na začiatok, porovnajte A/B a vyvážte vo zvolenom formáte.
Automatické testy (núdol 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Požiadavky

Moderný prehliadač (Chrome / Edge 120+ odporúčané); export OGG Opus vyžaduje Chromium s WebCodecs AudioEncoder.

## Poznámky

- Výstup je zvládnutý nahlas (-8 až približne -4 LUFS), čo je oveľa vyššie ako normálna streamovacia hudba: začnite s minimálnym objemom systému a vyhýbajte sa dlhým počúvanie.
- Audio je dekódované iba v pamäti aktuálnej karty a nikdy sa neuploaduje.

## Licencia a kreditné prostriedky

Projektový kód nemá výslovnú licenciu open-source; spájacie lamejs / LAME je LGPL-3.0 ⁇ pozri THIRD_PARTY_NOTICES.md.

---

Ďalšie podrobnosti, screenshoty a úplná dokumentácia nájdete v [Úplné zjednodušené čínske čítačky](../../../README.md)

