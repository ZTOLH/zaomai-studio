[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Browser glasnost Blaster

Čisto statični, glasni generator glasbe samo za brskalnik. Vnesite skladbo, izberite raven intenzivnosti in vse lokalno prikažite / izvozite z JavaScript DSP. Brez backenda, brez nalaganja, brez prijave ⁇ preprosto odprite index.html.

## Značilnosti

- Štirje stopnje naraščanja: Normalno / Super / Pro Max / Firecracker Blast, ciljanje -8.0 do -3.5 LUFS
- Čisti JavaScript DSP na ravni vzorca: EQ, pogon, trdi klip, tanh nasičenost, bitno zdrobitev, stiskanje / omejevanje, BS.1770-4 glasnost in normalizacija pravega vrha
- Vhod: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (največ 300 MB / 10 min)
- 7 izvoznih formatov (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), plus 4-stopenjski ZIP paket in primerjava 1600 × 1200 PNG
- Dve vgrajeni sintetizirani demo skladbi, A/B primerjava in avtomatizirani DSP/eksportni testi

## Hitro začetek

Odprite `index.html` v Chromeu / Edge 120+ ali obiščite demo.
Vnesite skladbo ali izberite demo, izberite raven, kliknite Start, primerjajte A/B in izvozite v izbrani obliki.
Avtomatizirani preskusi (vzglavnik 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Zahteve

Sodobni brskalnik (priporočeno Chrome / Edge 120+); izvoz OGG Opus zahteva Chromium z WebCodecs AudioEncoderjem.

## Opombe

- Izhod je obvladovan glasno (-8 do približno -4 LUFS), daleč nad običajnim pretokom glasbe: začnite z minimalno glasnostjo sistema in se izogibajte dolgim zasedanjem s slušalkami.
- Avdio se dekodira samo v pomnilniku trenutnega zavihka in nikoli ne prenese.

## Licenca in krediti

Kodec projekta nima izrecne licence odprtega vira; lamejs / LAME je LGPL-3.0 ⁇ glej THIRD_PARTY_NOTICES.md.

---

Za več podrobnosti, zaslone in celotno dokumentacijo glejte [Celotna preprosta kitajska README](../../../README.md)

