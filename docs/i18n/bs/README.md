[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Browser Loudness Blaster

Čisto statički, samo za preglednik glasni muzički generator. ubaci pjesmu, odabere nivo intenziteta i renderiraj/eksportiraj sve lokalno sa JavaScript DSP-om. bez backenda, bez uploadova, bez prijave ⁇ jednostavno otvori index.html.

## Karakteristike

- Četiri nivoa eskalacije: Normalno / Super / Pro Max / Firecracker Blast, ciljanje -8.0 do -3.5 LUFS
- Javascript DSP na čistom nivou uzorka: EQ, disk, hard klip, tanh zasićenje, bit-crush, kompresija/ograničavanje, BS.1770-4 visina glasnosti i normalizacija istinskog vrhunca
- Ulaz: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (maksimalno 300 MB / 10 min)
- 7 izvoznih formata (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), plus ZIP paket na 4 nivoa i 1600 × 1200 poređenje PNG
- Dvije ugrađene sintetizovane demo trake, A/B poređenje i automatizovani DSP/export testovi

## Brz početak

Otvori `index.html` u Chromeu / Edge 120+ ili posjeti [live demo] ((https://ztolh.github.io/zaomai-studio/).
Ubaci pjesmu ili odaberi demo, izaberi nivo, klikni Start, uporedi A/B i izvozi u izabranom formatu.
Automatska ispitivanja (čvor 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Zahtjevi

Moderni preglednik (preporučuje se Chrome / Edge 120+); izvoz OGG Opusa zahteva Chromium sa WebCodecs AudioEncoder.

## Uznake

- Izlaz se masteriše glasno (-8 do oko -4 LUFS), daleko iznad normalnog strimovanja muzike: počnite sa minimalnom volumenom sistema i izbegavajte duge sesije slušalica.
- Audio je dekodiran samo u trenutnoj memoriji i nikada nije uploadovan.

## Licencje i krediti

Kod projekta nema eksplicitnu licencu otvorenog koda; lamejs / LAME je LGPL-3.0 ⁇ vidi THIRD_PARTY_NOTICES.md.

---

Za više detalja, snimaka ekrana i kompletnu dokumentaciju pogledajte [Cjelokupna pojednostavljena kineska README](../../../README.md)

