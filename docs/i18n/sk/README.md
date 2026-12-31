[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB — Browser Loudness Blaster

Čisto statický generátor hlasnej hudby iba v prehliadači. Vložte stopu, vyberte úroveň intenzity a všetko vykresľujte/exportujte lokálne pomocou JavaScript DSP. Žiadny backend, žiadne nahrávanie, žiadne prihlásenie – stačí otvoriť index.html.

## Vytváranie

- Štyri eskalujúce úrovne: Normal / Super / Pro Max / Firecracker Blast, zacielenie -8,0 až -3,5 LUFS
- JavaScript DSP na úrovni čistej vzorky: EQ, pohon, pevný klip, saturácia tanh, bit-crush, kompresia/obmedzenie, hlasitosť BS.1770-4 a normalizácia skutočných špičiek
- Vstupy: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max 300 MB / 10 min)
- 7 exportných formátov (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), plus 4-úrovňový balík ZIP a porovnávacie PNG s rozlíšením 1600×1200
- Dve vstavané syntetizované demo stopy, porovnanie A/B a automatické DSP/exportné testy

## Rýchly začiatok

Otvorte `index.html` v prehliadači Chrome / Edge 120+ alebo navštívte [živú ukážku] (https://ztolh.github.io/zaomai-studio/).
Pustite si skladbu alebo si vyberte ukážku, vyberte úroveň, kliknite na Štart, porovnajte A/B a exportujte vo vami zvolenom formáte.
Automatizované testy (Uzol 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Požiadavky

Moderný prehliadač (odporúča sa Chrome / Edge 120+); Export OGG Opus vyžaduje Chromium s WebCodecs AudioEncoder.

## Poznámky

- Výstup je zvládnutý nahlas (-8 až asi -4 LUFS), čo je oveľa viac ako bežné streamovanie hudby: začnite s minimálnou hlasitosťou systému a vyhnite sa dlhým reláciám slúchadiel.
- Zvuk sa dekóduje iba v pamäti aktuálnej karty a nikdy sa neodovzdá.

## Licencia a kreditné prostriedky

Kód projektu nemá explicitnú licenciu na otvorený zdroj; pribalený lamejs / LAME je LGPL-3.0 – pozri THIRD_PARTY_NOTICES.md.

---

Ďalšie podrobnosti, screenshoty a úplná dokumentácia nájdete v [Úplné zjednodušené čínske čítačky](../../../README.md)

