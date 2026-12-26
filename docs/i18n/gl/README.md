[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Blaster de volume do navegador

Un xerador de música só estático, só para navegador. Deixar unha pista, escoller un nivel de intensidade e render / exportar todo localmente con JavaScript DSP.

## Características

- Cuatro niveis de escalada: Normal / Super / Pro Max / Firecracker Blast, dirixido a -8.0 a -3.5 LUFS
- DSP JavaScript de nivel de mostra puro: EQ, unidade, clip duro, saturación de tanh, bit-crush, compresión/limitación, alta frecuencia BS.1770-4 e normalización real de pico
- As entradas: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (máximo 300 MB / 10 min)
- 7 formatos de exportación (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), máis un paquete ZIP de 4 niveis e unha PNG de comparación 1600×1200
- Dous circuítos de demostración sintéticos incorporados, comparación A/B e testes automatizados DSP/export

## Comezo rápido

Abre `index.html` en Chrome / Edge 120+ ou visita a demo en vivo.
Deixar unha pista ou escoller unha demo, elixir un nivel, facer clic en Inicio, comparar A / B e exportar no formato que elixe.
Ensaios automatizados (nodo 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Requisitos

O navegador moderno (Crom / Edge 120+ recomendado); OGG Opus exportación require Chromium con WebCodecs AudioEncoder.

## Notas

- A saída é controlada en voz alta (-8 a aproximadamente -4 LUFS), moito por encima da música de transmisión normal: comeza co volume mínimo do sistema e evita sesións longas de auriculares.
- O audio só se decodifica na memoria da pestaña actual e nunca se carga.

## Licencias e créditos

O código do proxecto non ten licenza de código aberto explícita; lamejs / LAME en paquete é LGPL-3.0 ⁇ ver THIRD_PARTY_NOTICES.md.

---

Para máis detalles, capturas de pantalla e documentación completa, consulte o [Completo README en chino simplificado](../../../README.md)

