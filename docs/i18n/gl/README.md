[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Browser Loudness Blaster

Un xerador de música só para o navegador. Soltar unha pista, elixir un nivel de intensidade e render/exportar todo localmente con JavaScript DSP. Sen backend, sen cargas, sen login ⁇ simplemente abre index.html.

## Características

- Catro niveis de escalada: Normal / Super / Pro Max / Firecracker Blast, apuntando a -8.0 a -3.5 LUFS
- DSP de JavaScript a nivel de mostra pura: EQ, unidade, clip duro, saturación tanh, bit-crush, compresión/limitación, ruído BS.1770-4 e normalización de pico verdadeiro
- Entradas: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (máximo 300 MB / 10 min)
- 7 formatos de exportación (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), máis un paquete ZIP de 4 niveis e unha comparación PNG 1600 × 1200
- Dúas pistas de demostración sintetizadas incorporadas, comparación A / B e probas automatizadas de DSP / exportación

## Comezo rápido

Abrir `index.html` en Chrome / Edge 120+ ou visitar a [demo ao vivo] ((https://ztolh.github.io/zaomai-studio/).
Engade unha pista ou elixe unha demo, escolla un nivel, fai clic en Inicio, compara A/B e exporta no formato que escollas.
Ensaios automatizados (nodo 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Requisitos

Moderno navegador (Chrome / Edge 120+ recomendado); OGG Opus exportación require Chromium con WebCodecs AudioEncoder.

## Notas

- A saída é controlada en voz alta (-8 a aproximadamente -4 LUFS), moi por riba da música de transmisión normal: comece co volume do sistema no mínimo e evite longas sesións de auriculares.
- O audio só se decodifica na memoria da ficha actual e nunca se carga.

## Licencias e créditos

O código do proxecto non ten unha licenza de código aberto explícita; lamejs / LAME agrupado é LGPL-3.0 ⁇ véxase THIRD_PARTY_NOTICES.md.

---

Para máis detalles, capturas de pantalla e documentación completa, consulte o [Completo README en chino simplificado](../../../README.md)

