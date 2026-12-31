[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Puruhára Ñe'ẽñemi

Peteĩ puramente estático, navegador-pe g̃uarã añónte, purahéi pu'ae mbarete rehegua generador. Embojuaju peteĩ pista, eiporavo peteĩ nivel de intensidad, ha embojuehe/emondo opaite mba'e localmente JavaScript DSP ndive. Ndaipóri ñemboguejy, noñemboheraguapyvéi, noñemoneĩvéi ⁇ eikutu index.html.

## Mba'eporã

- Irundy nivel ojupíva: Normal / Super / Pro Max / Firecracker Blast, ohekáva -8.0 a -3.5 LUFS
- JavaScript DSP puropyre techapyrãme: EQ, disco, hard clip, tanh saturación, bit-crush, compresión/limitado, BS.1770-4 volumen ha normalización pico verdadero
- Oikéva: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (máximo 300 MB / 10 min)
- 7 formato de exportación (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), avei peteĩ ZIP aty 4 nivel ha 1600×1200 comparación PNG
- Mokõi pista de demostración sintetizada, A/B ñembojoja ha prueba automática DSP/export

## Oñepyrũ pya'e

Eikutu `index.html` Chrome / Edge 120+-pe térã eike [ñemoambue oikovéva]-pe.
Eiporavo peteĩ pista térã demo, eiporavo nivel, ejopy Ñepyrũmby, embojoja A/B ha embohekopyahu ne mba'e'okápe.
Prueba automatizada (nodo 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Requisitos

Browser moderno (Chrome / Edge 120+ ojejeruréva); OGG Opus export oikotevẽ Chromium ndive WebCodecs AudioEncoder.

## Ñemohenda:

- Ñembosarái oñembopu hatã (-8 guive -4 LUFS peve), hetave umi purahéi streaming jepiveguágui: eñepyrũ volumen sistema-pe sa'ivéramo ha ani embohasa headphone ipukuvéva.
- Ñehendukatu oñemboguejy mandu'arenda ko'ág̃a oĩvape añónte ha araka'eve noñemboguapýi.

## Licencia & Créditos rehegua

Ko apopyrã código ndoguerekói licencia de código abierto; lamejs / LAME oñembyaty LGPL-3.0 ⁇ ehecha THIRD_PARTY_NOTICES.md.

---

Jehechakuaa, jehechauka ha documentación completa rehecha [LEED China Simplified Complete README](../../../README.md)

