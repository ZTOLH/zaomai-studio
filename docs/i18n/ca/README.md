[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB — Browser Loudness Blaster

Un generador de música alta només estàtic, només per al navegador. Introdueix una pista, tria un nivell d'intensitat i representa/exporta-ho tot localment amb JavaScript DSP. Sense backend, sense càrregues, sense inici de sessió; només cal que obriu index.html.

## Característiques

- Quatre nivells creixents: Normal / Super / Pro Max / Firecracker Blast, orientats a -8,0 a -3,5 LUFS
- DSP de JavaScript a nivell de mostra pur: EQ, disc, clip dur, saturació tanh, bit-aixafament, compressió/limitació, sonoritat BS.1770-4 i normalització de pic real
- Entrades: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (màxim 300 MB/10 min)
- 7 formats d'exportació (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), més un paquet ZIP de 4 nivells i un PNG de comparació de 1600 × 1200
- Dues pistes de demostració sintetitzades integrades, comparació A/B i proves automatitzades de DSP/exportació

## Un començament ràpid

Obriu `index.html` a Chrome/Edge 120+ o visiteu la [demo en directe](https://ztolh.github.io/zaomai-studio/).
Introduïu una pista o trieu una demostració, trieu un nivell, feu clic a Inici, compareu A/B i exporteu al format que hàgiu triat.
Proves automatitzades (node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Requisits

Navegador modern (es recomana Chrome/Edge 120+); L'exportació d'OGG Opus requereix Chromium amb WebCodecs AudioEncoder.

## Notes

- La sortida es domina en veu alta (-8 a aproximadament -4 LUFS), molt per sobre de la música en streaming normal: comença amb el volum del sistema al mínim i evita llargues sessions d'auriculars.
- L'àudio només es descodifica a la memòria de la pestanya actual i mai es puja.

## Licència i crèdits

El codi del projecte no té cap llicència explícita de codi obert; lamejs/LAME agrupats és LGPL-3.0; consulteu THIRD_PARTY_NOTICES.md.

---

Per més detalls, captures d'escrí i documentació completa, consulteu el [Completa lectura simplificada xinesa](../../../README.md)

