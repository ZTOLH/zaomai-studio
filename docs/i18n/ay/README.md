[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB — Browser Loudness Blaster

Un generador de música sonora estático, navegador-axkäta. Insert a track, choose an intensity level, y render/export everything locally with JavaScript DSP. Nin backend ni uploading ni login — simplemente abra index.html

## Características

- Kat'a nivelas askichañ: Normal / Super / Pro Max / Firecracker Blast, -8.0 to -3.5 LUFS
- DSP pura JavaScript sample-level: EQ, drive, hard clip, tanh saturation, bit-crush, compression/limiting, BS.1770-4 loudness and true-peak normalization
- Inputs: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max 300 MB / 10 min)
- 7 exportación formats (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), ukatw un archivo ZIP 4-nivel bundle ukata 1.600×1.200 contrast PNG
- Jan walt'äwinak lurat mä algoritmo, A/B jaqichäwi ukat DSP/exportación automatizada

## Inicio Rápido

Abrir `index.html` en Chrome / Edge 120+ o visitar el [live demo](https://ztolh.github.io/zaomai-studio/).
Arsuñjam mä pista ukaruw arsna, ukatx suyt'añjam saräna. Suyt'añamajja, atipkani, ch'aqhayi, A/B-t jaqiwayi, ukat exportasiwa tumpt'änaki uka formatan.
Tests automatizados (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Requerimientos

Navigater moderno (Chrome/Edge 120+ recomendado); OGG Opus exportaciónx ch'amacha Chrome WebCodecs AudioEncoder-ax.

## Nota

- Satirix mä suma (-8 to about -4 LUFS) nivelanwa, jan walt'äwinxa: akat'añäni sisteman volumenax janiw jaqitkiti ukatw mantawayktan auriculares sat urunaksa.
- Audio-jj mä memórica de la pestaña actual-jjanwa descodifica, janiw kunattejj jaltkiti.

## Licencia & Créditos

Proyecto-n códigox janiwa código abierto licensat jikxatati; lamejs/LAME mantatäki LGPL-3.0 — mira THIRD_PARTY_NOTICES.md

---

Jaqenak jan walt'äwinx, pantallas ukat documentación completat uñjirïta. [Chino simplificado README](../../../README.md)

