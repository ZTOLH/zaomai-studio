[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · **Español** · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB — generador de audio potente en navegador

Generador de música de máximo volumen totalmente estático y exclusivo del navegador. Arrastra una canción, elige un nivel y todo el DSP y la exportación ocurren en local. Sin backend, sin subidas, sin inicio de sesión: abre index.html.

## Funciones principales

- Cuatro niveles crecientes: Normal / Super / Pro Max / Firecracker, con targets de -8,0 a -3,5 LUFS
- DSP puro en JavaScript a nivel de muestra: EQ, drive, hard clip, saturación tanh, bit-crush, compresión/limitación, medición BS.1770-4 y normalización a true peak
- Entradas: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (máx. 300 MB / 10 min)
- 7 formatos de exportación (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), ZIP de los 4 niveles y PNG comparativo de 1600×1200
- Dos pistas de demostración sintetizadas, comparación A/B y pruebas automáticas

## Inicio rápido

Abre `index.html` en Chrome / Edge 120+ o visita la [demo en línea](https://ztolh.github.io/zaomai-studio/).
Arrastra una pista o elige una demo, selecciona el nivel, pulsa Iniciar, compara A/B y exporta.
Pruebas automáticas (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Requisitos

Navegador moderno (Chrome / Edge 120+ recomendado); OGG Opus requiere Chromium con WebCodecs AudioEncoder.

## Notas

- La salida está masterizada a un volumen muy alto (-8 a unos -4 LUFS): baja el volumen del sistema al mínimo antes de escuchar y evita sesiones largas con auriculares.
- El audio solo se decodifica en la memoria de la pestaña y nunca se sube a ningún servidor.

## Licencia y créditos

El código del proyecto no especifica licencia open source; lamejs / LAME es LGPL-3.0, ver THIRD_PARTY_NOTICES.md.

---

Para detalles completos, capturas y notas técnicas, consulte [Documentación completa en chino](../../../README.md)
