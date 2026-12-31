[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB — Browser Loudness Blaster

Potpuno statički, samo-browser loud music generator. Dodajte pjesmu, izaberite nivo intenziteta i sve renderirajte i izvežite lokalno s JavaScript DSP. Bez backend-a, bez uploada, bez prijave – samo otvori index.html.

## Označenja

- Četiri napredujuće nivoa: Normal / Super / Pro Max / Firecracker Blast, namještena na -8.0 do -3.5 LUFS
- Potpuno na nivou uzorka JavaScript DSP: EQ, drive, tvrdi klip, tanh saturacija, bit-crush, kompresija/ograničenje, BS.1770-4 normalizacija glasnosti i pravi peak
- Ulazni formati: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (maksimalno 300 MB / 10 min)
- 7 izvojnih formata (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), plus 4-nivozi ZIP paket i PNG sliku za poređenje od 1600×1200
- Dva unaprijed sintetizirana demonstracijska traka, A/B poređenje i automatizirani testovi DSP/izvoza

## Brz početak

Otvorite `index.html` u Chromeu ili Edgeu 120+ ili posjetite [live demo](https://ztolh.github.io/zaomai-studio/).
Pustite trakcu ili odaberite demonstraciju, izaberite nivo, kliknite Početni, usporedite A/B i izvozite u željenom formatu.
Automatizirani testovi (Node.js 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Zahtjevi

Moderni preglednik (Chrome / Edge 120+ preporučuje); izvoz OGG Opus zahtjeva Chromium s WebCodecs AudioEncoder.

## Unimka

- Izlaz je prilagođen jače (-8 do oko -4 LUFS), znatno više od običnog streaming muzike: počnite s najnižim volumenom sistema i izbjegavajte dugotrajne sesije na glavnom uređaju.
- Zvuk se dekodira samo u memoriji trenutnog okvira i nikad ne šalje preko mreže.

## Licencje i krediti

Kôd projekta nema jasno definiranu licencu za otvorenu korištenje; pakirani lamejs / LAME su pod LGPL-3.0 — pogledajte THIRD_PARTY_NOTICES.md.

---

Za više detalja, snimaka zaslona i potpune dokumentacije pogledajte [Potpuni pojednostavljeni kineski README](../../../README.md)

