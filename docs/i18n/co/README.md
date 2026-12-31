[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB - Browser Loudness Blaster

Un generatore di musica puramente statica, solu per navigatore. Fate una pista, sceglite un livellu di intensità, è rende / esporta tuttu in u locu cù JavaScript DSP. Nisun backend, nè uploads, nè login - basta apre index.html.

## Carattiristichi

- Quattru livelli crescente: Normale / Super / Pro Max / Firecracker Blast, destinatu à -8.0 à -3.5 LUFS
- DSP JavaScript puru à livellu di mostra: EQ, drive, clip duru, saturazione tanh, bit-crush, compressione / limitazione, BS.1770-4 loudness è nurmalizazione di u piccu veru
- Ingressi: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max 300 MB / 10 min)
- 7 formati d'esportazione (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), più un bundle ZIP di 4 livelli è un PNG di paragone 1600 × 1200
- Dui tracce demo sintetizzate integrate, paragone A / B è testi DSP / esportazione automatizati

## Avviu rapidu

Aprite `index.html` in Chrome / Edge 120+ o visitate a [demo live] (https://ztolh.github.io/zaomai-studio/).
Scacciate una pista o sceglite una demo, sceglite un livellu, cliccate Start, paragunate A/B è esportate in u vostru furmatu sceltu.
Testi automatizati (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Riquisiti

Navigatore mudernu (Chrome / Edge 120+ cunsigliatu); L'esportazione OGG Opus richiede Chromium cù WebCodecs AudioEncoder.

## Note

- L'output hè maestratu forte (da -8 à circa -4 LUFS), assai sopra à a musica in streaming normale: cumencia cù u voluminu di u sistema à u minimu è evite longu sessioni di cuffie.
- L'audio hè decodificatu solu in a memoria di a tabulazione attuale è ùn hè mai caricatu.

## Licenza e crediti

U codice di u prughjettu ùn hà micca una licenza esplicita di fonte aperta; bundled lamejs / LAME hè LGPL-3.0 - vede THIRD_PARTY_NOTICES.md.

---

Pi cchiù dettagghi, screenshots e documentazzioni cumpleta, vidi u situ web di [README Cinisi Simplificatu Completu](../../../README.md)

