[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB — Navegador Loudness Blaster

Le generador u música sonora jach puramente estático, ku páajtal utilizar ti' le navegador. Añadir jump'éel pista, seleccionar un nivel intensidad yéetel reproducir/exportar todo localmente utilizando JavaScript DSP.

## Características

- Cuatro niveles escalando: Normal / Super / Pro Max / Firecracker Blast, dirigido -8.0 a -3.5 LUFS
- DSP JavaScript puro a nivel muestra: EQ, unidad, clip duro, saturación tanh, bit-crush, compresión / limitación, volumen BS.1770-4 yéetel normalización true-peak
- Le convertidor MP3 u Mac jach compatible yéetel le formatos audio populares bey MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (máximo 300 MB / 10 min).
- 7 formatos u exportación (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), yéetel jump'éel paquete ZIP ti' 4 niveles yéetel un archivo PNG de 1.600 x 1200
- Dos pistas demo sintetizadas incorporadas, comparación A / B yéetel pruebas DSP / exportación automatizadas

## Inicio rápido

Abra `index.html` ti' Chrome / Edge 120+ wa visite le [demo en vivo] (https://ztolh.github.io/zaomai-studio/).
Le ka'anatako'ob ku ts'áabal ti' jump'éel pista wa elegir una demo, seleccionar un nivel, clic en Inicio, comparar A/B y exportar en el formato elegido.
Pruebas automatizadas (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Requisitos

Navegador moderno (Chrome / Edge 120+ recomendado); OGG Opus exportación requiere Chromium yéetel WebCodecs AudioEncoder.

## Notas

- Le salida ku masteriza fuerte (-8 a aproximadamente -4 LUFS), le'e' jach superior ti' le volumen normal u streaming música: comience con el sistema al mínimo y evite largas sesiones de auriculares.
- Le audio ku decodifica solo ti' le memoria u pestaña actual yéetel ma' ku carga.

## Licencia & Créditos

Le código le proyecto ma' tiene licencia explícita u fuente abierta; lamejs / LAME ku LGPL-3.0 — ver THIRD_PARTY_NOTICES.md.

---

Para u ma'alo'ob detalles, capturas pantalla yéetel documentación completa, consulte le [Chino simplificado completo README](../../../README.md)

