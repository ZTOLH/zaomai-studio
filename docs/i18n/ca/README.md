[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Blaster de veu del navegador

Un generador de música purament estàtic, només per navegador. Deixar una pista, escollir un nivell d'intensitat i render / exportar tot localment amb JavaScript DSP. No backend, cap submissos, cap login ⁇ simplement obrir index.html.

## Característiques

- Quatre nivells d'escalada: Normal / Super / Pro Max / Firecracker Blast, dirigit a -8.0 a -3.5 LUFS
- DSP de JavaScript pur a nivell d'esment: EQ, disc, clip dur, saturació de tanh, bit-crush, compressió/limitació, alta intensitat BS.1770-4 i normalització real del pic
- Entres: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (maximum 300 MB / 10 min)
- 7 formats d'exportació (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), més un paquet de 4 nivells ZIP i una comparació PNG 1600×1200
- Dos pistes de demostració sintetitzades integrades, comparació A/B i proves DSP/exportació automàtiques

## Un començament ràpid

Obre `index.html` en Chrome / Edge 120+ o visita la demo [viu](https://ztolh.github.io/zaomai-studio/).
Deixar una pista o escollir una demo, triar un nivell, clicar en Inici, comparar A / B i exportar en el format que vostè ha escollit.
Ensenyacions automàtiques (node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Requisits

El navegador modern (Crom / Edge 120+ recomandat); l'exportació OGG Opus requereix Chromium amb WebCodecs AudioEncoder.

## Notes

- La sortida és mestrada en gran veu (-8 a uns -4 LUFS), molt superior a la música de streaming normal: comença amb un volum mínim del sistema i evita sessions llargues d'auriculars.
- L'àudio es decodifica només en la memòria de l'escriptura actual i mai s'encarrega.

## Licència i crèdits

El codi del projecte no té llicència de codi obert explícita; lamejs / LAME en bundle és LGPL-3.0 ⁇ veure THIRD_PARTY_NOTICES.md.

---

Per més detalls, captures d'escrí i documentació completa, consulteu el [Completa lectura simplificada xinesa](../../../README.md)

