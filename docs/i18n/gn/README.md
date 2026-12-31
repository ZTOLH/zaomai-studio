[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB — Navegador Ñe’ẽpu hatãva

Peteĩ generador de música hatãva puramente estático, navegador-pe g̃uarãnte. Eity peteĩ pista-pe, eiporavo peteĩ nivel intensidad rehegua ha embohasa/emosẽ opa mba’e localmente JavaScript DSP rupive. Ndaipóri backend, ndaipóri subida, ndaipóri jeike — eipe’ánte index.html.

## Mba'eporã

- Irundy nivel ojupíva: Normal / Super / Pro Max / Firecracker Blast, ojehupytyséva -8.0 a -3.5 LUFS
- JavaScript DSP puropyre techapyrã-pe: EQ, disco, clip duro, tanh saturación, bit-crush, compresión/limitado, BS.1770-4 volumen ha normalización pico verdadero
- Oikéva: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (máximo 300 MB / 10 min)
- 7 formato de exportación (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), avei peteĩ ZIP aty 4 nivel ha 1600×1200 comparación PNG
- Mokõi pista demo sintetizada, A/B ñembojoja ha prueba automática DSP/export

## Oñepyrũ pya'e

Eipuru `index.html` Chrome / Edge 120+-pe térã eike [demo en vivo](https://ztolh.github.io/zaomai-studio/).
Eiporavo peteĩ pista térã eiporavo peteî demo, eiporavókena nivel, ejopy Ñepyrû, embojoja A/B ha eikundaha ne mba'e'oka poravopyre.
Umi prueba automática (nudo 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Requisitos

Browser moderno (Chrome / Edge 120+ ojejeruréva); OGG Opus export oikotevẽ Chromium ndive WebCodecs AudioEncoder.

## Ñemohenda:

- Ojekuaauka mbarete (-8 guive -4 LUFS peve), tuichave umi purahéi streaming jepiveguágui: oñepyrũvo volumen sistema-pe sa'ivéva ha anitei oñembopuku headphone rupive.
- Ñehendukuaa ojehai'ypyva'erã mandu'aite pe tague ko'ág̃agua ryepýpe ha araka'eve noñembohasavéi.

## Licencia & Créditos rehegua

Ko apopyrã kódepe ndaipóri peteĩ licencia de código abierto; lamejs / LAME oñembyaty LGPL-3.0 ehecha THIRD_PARTY_NOTICES.md.

---

Jehechakuaa, jehechauka ha documentación completa rehecha [LEED China Simplified Complete README](../../../README.md)

