[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB — Browser Loudness Blaster

Un generador de música sonora estático, navegador-axkäta. Insert a track, choose an intensity level, y render/export everything locally with JavaScript DSP. Nin backend ni uploading ni login — simplemente abra index.html

## Características

- Pusi nivel jilxattiri: Normal / Super / Pro Max / Firecracker Blast, -8.0 ukjat -3.5 LUFS ukjar puriña
- Sampler-level JavaScript DSP: EQ, drive, hard clip, tanh saturación, bit-crush, compresión/limitado, BS.1770-4 jach'a arux chiqpach pico normalización ukamp chika
- Qullqi mantaña: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max 300 MB / 10 min)
- 7 formato de exportación (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), ukjamaraki 4 nivel ZIP paquete ukatx 1600×1200 comparación PNG
- Pä sintetización demo tracks ukamp utacht'ata, A/B uñakipañampi ukat DSP/export yant'äwinakampi

## Inicio Rápido

Abrir `index.html` en Chrome / Edge 120+ o visitar el [live demo](https://ztolh.github.io/zaomai-studio/).
Mä jaylliwi apkatama, mä demo uk ajllt'ama, mä nivel ajllt'am, Start uka chimpu apaqaña, A/B uñakipaña ukat format ukjamat apsuñama.
Jani ukaxa, mä k'añaskuxa
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Requerimientos

Aka pacha uñakipirinaka (Chrome / Edge 120+ iwxt'atawa); OGG Opus ukaru apsuñatakixa Chromium ukampi WebCodecs AudioEncoder ukampiw wakisi.

## Nota

- Qhipürunakax wali jach'at ist'asi (-8 ukjax -4 LUFS), jaypachat sipans jaysawi jayllintañamp qalltaña: sistema ukax juk'a ch'amampiw qalltani, ukatx walja sesiones de auriculares ukanak jan luramti.
- Audio ukax jichha tab uksan imatanakapanwa ukatx janiw jaysawaykiti.

## Licencia & Créditos

Proyecto-n códigox janiwa código abierto licensat jikxatati; lamejs/LAME mantatäki LGPL-3.0 — mira THIRD_PARTY_NOTICES.md

---

Jaqenak jan walt'äwinx, pantallas ukat documentación completat uñjirïta. [Chino simplificado README](../../../README.md)

