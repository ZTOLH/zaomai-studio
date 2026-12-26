[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB — Laboratorio de Sonido Fuerte

Jenerador de musika «zaomai» 100% estatiko en el navegador. Arrastre una kansion, eskoja nivel de potensia, procesa DSP lokalmente i eksporta; sin backend, sin subida, sin login, doble klik en index.html basta.

## Karakteristikas

- Kuatro niveles: Normal / Super / Pro Max / Firecracker, loudness -8.0 a -3.5 LUFS
- DSP en JavaScript puro a nivel de muestra: EQ, drive, hard clip, saturasion tanh, bit crush, kompresor/limitador, medision BS.1770-4 i normalisasion de pico verdadero
- Entrada MP3/WAV/FLAC/OGG/M4A/AAC/Opus/AIFF/WebM, hasta 300 MB i 10 minutos
- 7 formatos de eksportasion (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), ZIP de kuatro niveles i PNG 1600×1200
- Dos kaniones sintetizados en tiempo real, komparasion A/B i prueba automatika de 7 formatos

## Empieso Rapido

Abrir `index.html` (Chrome / Edge 120+) o la [demo en linea](https://ztolh.github.io/zaomai-studio/).
Arrastrar un kansion o eskojer ejemplo, presionar un nivel, klik 「开始炸麦」, komparar A/B i eksportar.
Pruebas automatikas (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Rekizitos

Navegador moderno (Chrome / Edge 120+); OGG Opus requiere Chromium kon WebCodecs AudioEncoder.

## Notas

- La salida es muy alto (-8 a -4 LUFS): baja el volumen del sistema antes de eskuchar i no uses audifonos mucho tyempo.
- El audio solo se dekodifica en la memoria de la pestaña, nunca se sube a ningun servidor.

## Lisensia i Rekonosimiento

Kodigo sin lisensia eksplisita; lamejs / LAME es LGPL-3.0, ver THIRD_PARTY_NOTICES.md.

---

Para mas detalyos, imajes i dokumentasion kompleta, mirar el [README Kompleto en Chino Simplifikado](../../../README.md)

