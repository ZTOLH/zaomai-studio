[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Arxatir Jach'a Chhijchhi

Mä generador de música sonora puramente estática, navegador ukatakikiti. mä jayllint'äwi apkatama, intensidad uk ajllt'ama, ukatx JavaScript DSP ukamp taqi ukanak uñstayaña/exportam. jan kuna wakichata (backend), jan kuna apaqawinaka (uploads), jan uñt'ayasiñanaka (login) ⁇ index.html jist'araña.

## Características

- Pusi escalando nivel: Normal / Super / Pro Max / Firecracker Blast, -8.0 ukjat -3.5 LUFS ukjamar puriña
- Pure sample-level JavaScript DSP: EQ, drive, hard clip, tanh saturation, bit-crush, compression/limiting, BS.1770-4 loudness and true-peak normalization
- Qullqi mantawinaka: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max 300 MB / 10 min)
- 7 formatos de exportación (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), ukjamaraki mä paquete ZIP de 4 niveles ukatx 1600×1200 comparación PNG
- Pä sintetizaciones demo tracks, A/B comparación ukat DSP/exportación automática yant'äwinaka

## Inicio Rápido

Open `index.html` in Chrome / Edge 120+ jan ukax visit the [live demo] ((https://ztolh.github.io/zaomai-studio/).
Mä k'uchir jayllintaña jan ukax mä uñacht'äwi ajlliña, mä nivel ajlliña, qalltañ chimpu apaqaña, A/B uñakipaña ukatx formato ajllisktan ukar apsuña.
Testa automática (Nodo 18+): Uka yant'äwinakax akham luratawa:
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Requerimientos

Jichha pacha uñakipawinaka (Chrome / Edge 120+ iwxt'atawa); OGG Opus apanaqawix Chromium ukamp WebCodecs AudioEncoder ukampiw munasi.

## Nota

- Jamuqax wali jach'at ist'asitawa (-8 ukjax -4 LUFS), normal jayllintawinakat sipan juk'amp jach'awa: sistemax mä juk'a ch'amampiw qallti, ukatx walja sesiones de auriculares ukanak jan luramti.
- Audio ukax jichha tab uksan imatanakapanwa ukatx janiw kunapachas apkatatäkiti.

## Licencia & Créditos

Proyecto-x janiw mä licencia de código abierto ukankiti; lamejs / LAME ukax LGPL-3.0 ukamp chikt'atawa ⁇ THIRD_PARTY_NOTICES.md uñxatt'ama.

---

Jaqenak jan walt'äwinx, pantallas ukat documentación completat uñjirïta. [Chino simplificado README](../../../README.md)

