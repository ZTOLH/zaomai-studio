[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Blaster za glasnost pretraživača

Čisto statički, samo za preglednike glasnog glazbenog generatora. Odbacite pjesmu, odaberite razinu intenziteta i render / izvozite sve lokalno s JavaScript DSP. Nema pozadine, nema uploadova, nema prijave ⁇ samo otvorite index.html.

## Označenja

- Četiri stupnjeva: Normal / Super / Pro Max / Firecracker Blast, ciljan -8.0 do -3.5 LUFS
- U skladu s člankom 4. stavkom 1. točka 3..
- Uvod: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (maksimalno 300 MB / 10 min)
- 7 izvoznih formata (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), plus paket ZIP-a na 4 razine i PNG za usporedbu 1600×1200
- Ugrađeni dva sintetizirana demo staza, A/B usporedba i automatska DSP/izvozna testiranja

## Brz početak

Otvorite `index.html` u Chrome / Edge 120+ ili posjetite [live demo](https://ztolh.github.io/zaomai-studio/).
Ubaci pjesmu ili izaberi demo, odaberite razinu, kliknite na Start, usporedite A/B i izvozite u odabranom formatu.
U slučaju da se ne može utvrditi u skladu s člankom 4.4.2.
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Zahtjevi

Moderni preglednik (preporučen Chrome / Edge 120+); izvoz OGG opusa zahtijeva Chromium s WebCodecs AudioEncoderom.

## Unimka

- Izlaz je ovlašten glasno (-8 do oko -4 LUFS), daleko iznad normalne stručne glazbe: počnite s minimalnim sustavskim glasom i izbjegavajte dugih sesija slušalica.
- Audio se dekodira samo u memoriji trenutne kartice i nikada nije postavljen.

## Licencje i krediti

Projektni kod nema izričito licencu otvorenog koda; pakirana lamejs / LAME je LGPL-3.0 ⁇ gledajte THIRD_PARTY_NOTICES.md.

---

Za više detalja, snimaka zaslona i potpune dokumentacije pogledajte [Potpuni pojednostavljeni kineski README](../../../README.md)

