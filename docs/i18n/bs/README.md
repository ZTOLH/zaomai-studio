[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB — Browser Loudness Blaster

Potpuno statički, samo-browser loud music generator. Uključite pjesmu, odaberite nivo intenziteta i sve generišite i izvežite lokalno pomoću JavaScript DSP. Bez backend-a, bez uploada, bez prijave – samo otvori index.html.

## Karakteristike

- Četiri nivoa koji rastu: Normal / Super / Pro Max / Firecracker Blast, ciljajući -8.0 do -3.5 LUFS
- Potpuno na nivou uzorka JavaScript DSP: EQ, drive, hard clip, tanh saturacija, bit-crush, kompresija/limitiranje, BS.1770-4 normalizacija zvuka i istinski peak
- Ulazni formati: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (maksimalno 300 MB / 10 min)
- 7 izvođenih formata (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), dodatno 4-nivozi ZIP paket i 1600×1200 komparativni PNG
- Dva unutrašnja sintetizirana demonstracijska traka, A/B poređenje i automatizovane testove DSP/izvođenja

## Brz početak

Otvorite `index.html` u Chrome-u ili Edge-u 120+ ili posetite [live demo](https://ztolh.github.io/zaomai-studio/).
Pustite track ili izaberite demonstraciju, odaberi nivo, kliknite Start, poređajte A/B i izvežite u željenom formatu.
Automatizovane teste (Node.js 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Zahtjevi

Moderni preglednik (Chrome / Edge 120+ preporučuje); izvoz OGG Opus zahtjeva Chromium s WebCodecs AudioEncoder.

## Uznake

- Izlaz je prilagođen jači (-8 do oko -4 LUFS), znatno više od običnog streama muzike: počnite sa najnižim volumenom sistema i izbegavajte dugotrajne sesije na glasnicima.
- Zvuk se dekodira samo u memoriji trenutnog taba i nikad ne šalje preko mreže.

## Licencje i krediti

Kôd projekta nema jasno definiranu licencu otvorenog koda; paket lamejs / LAME je LGPL-3.0 — pogledajte THIRD_PARTY_NOTICES.md.

---

Za više detalja, snimaka ekrana i kompletnu dokumentaciju pogledajte [Cjelokupna pojednostavljena kineska README](../../../README.md)

