[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB — Explorador de sonoridade do navegador

Un xerador de música a alto volumen puramente estático, só no navegador. Introduce unha pista, escolle un nivel de intensidade e representa/exporta todo localmente con JavaScript DSP. Sen backend, sen cargas, sen inicio de sesión, só abre index.html.

## Características

- Catro niveis de escalada: Normal / Super / Pro Max / Firecracker Blast, dirixidos de -8,0 a -3,5 LUFS
- DSP de JavaScript de nivel de mostra puro: ecualizador, unidade, clip duro, saturación tanh, aplastamento de bits, compresión/limitación, sonoridade BS.1770-4 e normalización de pico verdadeiro
- Entradas: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (máximo 300 MB/10 min)
- 7 formatos de exportación (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), ademais dun paquete ZIP de 4 niveis e un PNG de comparación de 1600 × 1200
- Dúas pistas de demostración sintetizadas integradas, comparación A/B e probas de exportación/DSP automatizadas

## Comezo rápido

Abre `index.html` en Chrome/Edge 120+ ou visita a [demo en directo](https://ztolh.github.io/zaomai-studio/).
Engade unha pista ou escolle unha demostración, escolle un nivel, fai clic en Inicio, compara A/B e exporta no formato que escolliches.
Probas automatizadas (nodo 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Requisitos

Navegador moderno (recomendado Chrome/Edge 120+); A exportación de OGG Opus require Chromium con WebCodecs AudioEncoder.

## Notas

- A saída é dominada en alto (-8 a preto de -4 LUFS), moi por riba da música en streaming normal: comeza co volume do sistema ao mínimo e evita longas sesións de auriculares.
- O audio só se decodifica na memoria da pestana actual e nunca se carga.

## Licencias e créditos

O código do proxecto non ten licenza explícita de código aberto; lamejs agrupados/LAME é LGPL-3.0; consulte THIRD_PARTY_NOTICES.md.

---

Para máis detalles, capturas de pantalla e documentación completa, consulte o [Completo README en chino simplificado](../../../README.md)

