[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Blaster za glasnost pretraživača

Čisto statički, samo za preglednike glasni muzički generator. Spusti u trag, odaberite nivo intenziteta i renderišite / izvozite sve lokalno sa JavaScript DSP-om. Nema backend, nema uploadova, nema prijave ⁇ samo otvorite index.html.

## Karakteristike

- Četiri nivoa eskalacije: Normal / Super / Pro Max / Firecracker Blast, ciljanje -8.0 do -3.5 LUFS
- DSP JavaScript na nivou uzorka: EQ, disk, tvrdi klip, saturacija tanha, bit-crush, kompresija/limitacija, BS.1770-4 glasnost i prava normalizacija vrhunca
- Uvod: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max 300 MB / 10 min)
- 7 izvoznih formata (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), plus paket sa 4 nivoa ZIP-a i PNG za upoređenje 1600×1200
- Dvije ugrađene sintetizirane demo staze, A/B upoređenje i automatizovani testovi DSP/eksport

## Brz početak

Otvorite `index.html` u Chrome / Edge 120+ ili posjetite [live demo](https://ztolh.github.io/zaomai-studio/).
Ubaci pjesmu ili izaberi demo, odaberite nivo, kliknite na Start, uporedi A/B i izvozi u odabranom formatu.
Automatski testovi (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Zahtjevi

Moderni preglednik (preporučen je Chrome / Edge 120+); izvoz OGG opusa zahteva Chromium sa WebCodecs AudioEncoderom.

## Uznake

- Izlaz je dominiran glasno (-8 do oko -4 LUFS), daleko iznad normalne stručne muzike: počnite sa minimalnim sistemskim volumenom i izbjegavajte dugih sesija slušalica.
- Audio se dešifruje samo u memoriji trenutne kartice i nikada se ne naknadi.

## Licencje i krediti

Projektni kod nema eksplicitnu licencu otvorenog koda; lamejs / LAME je LGPL-3.0 ⁇ pogledajte THIRD_PARTY_NOTICES.md.

---

Za više detalja, snimaka ekrana i kompletnu dokumentaciju pogledajte [Cjelokupna pojednostavljena kineska README](../../../README.md)

