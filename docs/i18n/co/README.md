[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB — Browser Loudness Blaster

Un giniraturi di musica puramenti staticu, usatu sulu in lu navigaturi. Trascrivi una pista, scegli un livellu d'intensità è esporta tuttu localmenti cu JavaScript DSP. Nisun backend, nisun caricamentu, nisuna cunniscenza — basta à apriri l'index.html.

## Carattiristichi

- Quattru livelli di escalation: Normal / Super / Pro Max / Firecracker Blast, indirizzendu -8.0 à -3.5 LUFS
- DSP JavaScript à livellu di campionu puro: EQ, drive, clip duro, saturazione tanh, bit-crush, compressione / limitazione, BS.1770-4 loudness e normalizazione true-peak
- Formati di dati supportati: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max 300 MB / 10 min)
- 7 formati di esportazione (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), più un pacchettu ZIP à 4 livelli è un confrontu PNG 1.600 × 1200
- Dui tracce di dimostrazione sintetizzate incorporate, cunfrontu A / B è test DSP / esportazione automatizati

## Avviu rapidu

Aprite `index.html` in Chrome / Edge 120+ o visitate u [demo live] (https://ztolh.github.io/zaomai-studio/).
Agghiunci una pista o scegli na dimu, scegli un liveddu, clicca Start, cumpara A/B è esporta ntô formatu ca cci voli.
Testi automatizati (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Riquisiti

Browser mudernu (Chrome / Edge 120+ raccomandatu); l'esportazione OGG Opus richiede Chromium cù WebCodecs AudioEncoder.

## Note

- L'uscita hè masterizzata à un livellu assai altu (-8 a circa -4 LUFS), assai supra di u flussu normali di musica: cumincià cu lu voluminu dû sistema alzatu ô minimu è evitari sessioni longhi cù l'auriculari.
- L'audiu è decodificatu sulu ntâ memoria dâ linguetta attuale e nun hè mai caricatu.

## Licenza e crediti

U codice di u prugettu ùn hà micca una licenza open-source esplicita; lamejs / LAME hè LGPL-3.0 — vedi THIRD_PARTY_NOTICES.md.

---

Pi cchiù dettagghi, screenshots e documentazzioni cumpleta, vidi u situ web di [README Cinisi Simplificatu Completu](../../../README.md)

