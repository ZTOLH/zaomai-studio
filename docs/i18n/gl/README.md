[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB — Browser Loudness Blaster

Un xenerador puramente estático, que funciona só no navegador e produce música forte. Engade unha traxectoria, elixi un nivel de intensidade e renderiza/exporta todo localmente con JavaScript DSP. Non hai backend, non hai subidas, non hai login — só abra index.html.

## Características

- Caurte niveis escalonados: Normal / Super / Pro Max / Firecracker Blast, que atiñen -8.0 a -3.5 LUFS
- DSP en nivel de mostra puramente en JavaScript: EQ, drive, corte duro, saturación tanh, bit-crush, compresión/limitación, normalización de intensidade BS.1770-4 e de pico real
- Entradas: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (máximo 300 MB / 10 minutos)
- 7 formatos de exportación (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), máis un paquete ZIP de 4 niveis e unha comparación PNG de 1600×1200
- Dous traxectorias sintéticas incorporadas, comparación A/B e testos automatizados de DSP/exportación

## Comezo rápido

Abre `index.html` no Chrome / Edge 120+ ou visita o [demo en directo](https://ztolh.github.io/zaomai-studio/).
Engade unha traxectaria ou elixi un demo, escoxa un nivel, clicade "Start", compara A/B e exporta no formato que desexas.
Testos automatizados (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Requisitos

Navegador moderno (Chrome / Edge 120+ recomendados); a exportación en OGG Opus requere Chromium con WebCodecs AudioEncoder.

## Notas

- A saída está mesturada de forma forte (-8 a cerca de -4 LUFS), moi acima da música normal en fluxo: comeza cun volume do sistema no mínimo e evita sesiones lonas de headphones.
- O audio só se decodifica na memoria da pestaña actual e nunca se subix.

## Licencias e créditos

O código do proxecto non ten licenza aberta explícita; o lamejs / LAME embutido é LGPL-3.0 — vea THIRD_PARTY_NOTICES.md.

---

Para máis detalles, capturas de pantalla e documentación completa, consulte o [Completo README en chino simplificado](../../../README.md)

