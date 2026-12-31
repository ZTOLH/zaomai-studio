[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB — Browser Loudness Blaster

Prečisto statický, len pre prehľadávateľný generátor hlasového zvuku. Vložte záznam, vyberte úroveň intenzity a vytvorte/exportujte všetko lokálne pomocou JavaScript DSP. Bez backendu, bez nahrávania, bez prihlásenia – len otvorite index.html.

## Vytváranie

- Štyri stúpajúce úrovne: Normálna / Super / Pro Max / Firecracker Blast, cieľom je -8,0 do -3,5 LUFS
- Pura úroveň vzorky JavaScript DSP: EQ, drive, tvrdý klipl, tanh nasycenie, bit-crush, kompresia/limitovanie, BS.1770-4 hlasitosť a pravdivá vrcholová normalizácia
- Vstupy: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max 300 MB / 10 min)
- 7 exportných formátov (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), plus 4-úrovňový ZIP balík a porovnávacia PNG veľkosťou 1600×1200
- Dve vložené syntetizované demonstračné trasy, A/B porovnanie a automatizované testy DSP/exportu

## Rýchly začiatok

Otvor `index.html` v Chrome / Edge 120+ alebo navštívte [live demo](https://ztolh.github.io/zaomai-studio/).
Vložte trakt alebo vyberte demonstráciu, zvoľte úroveň, kliknite na Start, porovnajte A/B a exportujte do zvoleného formátu.
Automatizované testy (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Požiadavky

Moderný prehliadač (Chrome / Edge 120+ odporúčaný); export OGG Opus vyžaduje Chromium s WebCodecs AudioEncoder.

## Poznámky

- Výstup je zvukovo základný (–8 do približne –4 LUFS), veľmi nad normálnym streamovaním hudby: začnite s minimálnym systémovým hlasom a vyhodzte dlhé sessiony na uši.
- Zvuk je dekódovaný len v pamäti aktuálneho záložného okna a nikdy nie je odoslaný.

## Licencia a kreditné prostriedky

Kód projektu nemá explicitný licenčný základ; balený lamejs / LAME je pod LGPL-3.0 – pozrite si THIRD_PARTY_NOTICES.md.

---

Ďalšie podrobnosti, screenshoty a úplná dokumentácia nájdete v [Úplné zjednodušené čínske čítačky](../../../README.md)

