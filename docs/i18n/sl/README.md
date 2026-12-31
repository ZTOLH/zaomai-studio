[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB — Razstreljevalec glasnosti brskalnika

Čisto statičen generator glasne glasbe samo v brskalniku. Spustite skladbo, izberite stopnjo intenzivnosti in upodabljajte/izvozite vse lokalno z JavaScript DSP. Brez zaledja, brez nalaganja, brez prijave - samo odprite index.html.

## Značilnosti

- Štiri stopnje stopnjevanja: Normal / Super / Pro Max / Firecracker Blast, ciljanje -8,0 do -3,5 LUFS
- Čisti JavaScript DSP na ravni vzorca: EQ, pogon, trdi posnetek, nasičenost tanh, bit-crush, kompresija/omejitev, glasnost BS.1770-4 in normalizacija dejanskih vrhov
- Vhodi: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (največ 300 MB / 10 min)
- 7 izvoznih formatov (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), plus 4-nivojski sveženj ZIP in primerjalni PNG 1600×1200
- Dve vgrajeni sintetizirani demo skladbi, primerjava A/B in avtomatizirani DSP/izvozni testi

## Hitro začetek

Odprite `index.html` v Chromu / Edge 120+ ali obiščite [demo v živo](https://ztolh.github.io/zaomai-studio/).
Spustite skladbo ali izberite predstavitev, izberite raven, kliknite Začni, primerjajte A/B in izvozite v izbrani obliki.
Avtomatizirani testi (vozlišče 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Zahteve

Sodoben brskalnik (priporočeno Chrome / Edge 120+); Izvoz OGG Opus zahteva Chromium z WebCodecs AudioEncoder.

## Opombe

- Izhod je glasen (-8 do približno -4 LUFS), daleč nad običajnim pretakanjem glasbe: začnite z minimalno glasnostjo sistema in se izogibajte dolgim ​​sejam s slušalkami.
- Zvok se dekodira samo v pomnilniku trenutnega zavihka in se nikoli ne naloži.

## Licenca in krediti

Projektna koda nima eksplicitne odprtokodne licence; paket lamejs / LAME je LGPL-3.0 — glejte THIRD_PARTY_NOTICES.md.

---

Za več podrobnosti, zaslone in celotno dokumentacijo glejte [Celotna preprosta kitajska README](../../../README.md)

