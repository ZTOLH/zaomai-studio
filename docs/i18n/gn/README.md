[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Browser Loudness Blaster

Peteĩ generator de música purahéi estático, navegador-pe añónte. Eike peteĩ pista, eiporavo peteĩ nivel de intensidad ha embohape / emog̃uahẽ opa mba'e localmente JavaScript DSP ndive. Ndaipóri backend, ndaipóri uploads, ndaipóri login ⁇ embohe'a index.html.

## Mba'eporã

- Irundy nivel escala: Normal / Super / Pro Max / Firecracker Explosion, ojehekáva -8.0 a -3.5 LUFS
- Javascript DSP de nivel muestra purahéiva: EQ, disquete, clip duro, saturación tanh, bit-crush, compresión/limitación, BS.1770-4 alto rendimiento ha normalización verdadera máximo
- Umi entrada: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (macho 300 MB / 10 min)
- 7 formato de exportación (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), ha avei 4 nivel ZIP aty ha peteĩ PNG comparación 1600×1200
- Mokõi demo traque sintetizado integrada, comparación A/B ha prueba DSP/export automatizada

## Oñepyrũ pya'e

Eipuru `index.html` Chrome / Edge 120+-pe térã eike [demo en vivo](https://ztolh.github.io/zaomai-studio/).
Eipuru peteĩ purahéi térã eiporavo peteĩ demo, eiporavókena peteĩ nivel, eikutu Ñepyrû, embojoja A/B ha ehekombo'e nde jeporavoha formato-pe.
Prueba automática (nodo 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Requisitos

Browser moderno (Chrome / Edge 120+ ojeporuva'ekue); OGG Opus exportación oikotevẽ Chromium ndive WebCodecs AudioEncoder.

## Ñemohenda:

- Ojejapo mbarete (-8 ha -4 LUFS), tuichaveha música streaming normalidad-gui: emombo'e volumen sistema mínimo ha eheja sesión de auricular puku.
- Audio oñemboguejyva'erã tab-pe ha ndojehupi mo'ãi.

## Licencia & Créditos rehegua

Ko'ã código proyecto ndoguerekói licencia abierta explícita; lamejs / LAME oñembyatyva'ekue LGPL-3.0 ⁇ ehecha THIRD_PARTY_NOTICES.md.

---

Jehechakuaa, jehechauka ha documentación completa rehecha [LEED China Simplified Complete README](../../../README.md)

