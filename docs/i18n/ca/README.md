[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Browser Loudness Blaster

Un generador de música en veu alta purament estàtic, només per al navegador. Introduïu una pista, trieu un nivell d'intensitat i facin / exporteu tot localment amb JavaScript DSP. No hi ha backend, no hi ha càrregues, no hi hi ha connexió ⁇ simplement obriu index.html.

## Característiques

- Quatre nivells d'escalada: Normal / Super / Pro Max / Explosió de petards, apuntant a -8.0 a -3.5 LUFS
- DSP de JavaScript pur a nivell d'exemplar: EQ, disc dur, tanh saturació, bit-crush, compressió / limitació, BS.1770-4 intensitat i normalització de pic veritable
- Entrades: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max 300 MB / 10 min)
- 7 formats d'exportació (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), més un paquet ZIP de 4 nivells i una comparació PNG 1600 × 1200
- Dues pistes de demostració sintetitzades integrades, comparació A / B i proves automàtiques DSP / exportació

## Un començament ràpid

Obre `index.html` a Chrome / Edge 120+ o visita la [demo en viu]
Introduïu un tema o trieu una demo, seleccioneu un nivell, feu clic a Start, comparareu A/B i exporteu en el format escollit.
Proveïments automàtics (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Requisits

Navegador modern (Chrome / Edge 120+ recomanat); l'exportació d'OGG Opus requereix Chromium amb WebCodecs AudioEncoder.

## Notes

- La sortida es domina fort (-8 a aproximadament -4 LUFS), molt per sobre de la música en streaming normal: començar amb el volum del sistema al mínim i evitar llargues sessions d'auriculars.
- L'àudio es descodifica només a la memòria de la pestanya actual i mai es carrega.

## Licència i crèdits

El codi del projecte no té llicència de codi obert explícita; lamejs / LAME bundled és LGPL-3.0 ⁇ veure THIRD_PARTY_NOTICES.md.

---

Per més detalls, captures d'escrí i documentació completa, consulteu el [Completa lectura simplificada xinesa](../../../README.md)

