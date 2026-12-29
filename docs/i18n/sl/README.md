[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB — Browser Loudness Blaster

Puresko statično, le v brskalniku generiran generator glasov. Vstavite pesem, izberite stopnjo intenzivnosti in vse izvedete in izvozite lokalno z JavaScript DSP. Ni backend, ni uploadov, ni prijavo — samo odprite index.html.

## Značilnosti

- Četiri naraščajoče nivoje: Normal / Super / Pro Max / Firecracker Blast, namenjeni -8,0 do -3,5 LUFS
- Puresko vsebino vzorca JavaScript DSP: EQ, drive, trdi klip, tanh nasplošitev, bit-crush, kompresija/limitiranje, BS.1770-4 za glasnost in pravi vrhni normalizacijo
- Vhodni formati: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max 300 MB / 10 min)
- 7 izvoznih formatov (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), plus 4-nivojni ZIP paket in primerjavo PNG 1600×1200
- Dve vgrajenih sintetičnih demonstracijskih pesmi, A/B primerjava in avtomatizirani testi DSP/izvoza

## Hitro začetek

Odpri `index.html` v Chrome ali Edge 120+ ali se odprite [živem demo](https://ztolh.github.io/zaomai-studio/).
Pridruži track ali izberi demo, izberi nivo, klikni Start, primerjaj A/B in izvozi v izbranem formatu.
Avtomatizirane teste (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Zahteve

Modern browser (Chrome / Edge 120+ priporočeni); izvoz OGG Opus zahteva Chromium s WebCodecs AudioEncoder.

## Opombe

- Izhod je zaznamovan z visoko glasnostjo (-8 do približno -4 LUFS), znatno višji od običajnega streama glasbe: začni z najmanjšim volumenom sistema in izogibaj se dolgim sesijam s klobukom.
- Zvok je dekodiran le v pomnilniku trenutnega okna in nikoli ni pošljen.

## Licenca in krediti

Koda projekta nima jasno odprte izvorne kode; vključeni lamejs / LAME so pod LGPL-3.0 — glej THIRD_PARTY_NOTICES.md.

---

Za več podrobnosti, zaslone in celotno dokumentacijo glejte [Celotna preprosta kitajska README](../../../README.md)

