[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Browser Loudness Blaster

Kayqa puramente estático, browser-only hatun taki generadormi. Qhichwapi takikunata churay, intensidad nivelta akllay, hinaspataq tukuy imakunata localman JavaScript DSPwan renderiza/exporta. Mana ima backend, mana ima uploads, mana ima login ⁇ index.html kichariy.

## Imaynatan

- Tawantin escalando nivel: Normal / Super / Pro Max / Firecracker Explosion, -8.0 to -3.5 LUFS
- JavaScript DSP: EQ, drive, hard clip, tanh saturation, bit-crush, compression/limiting, BS.1770-4 loudness and true-peak normalization
- Input: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max 300 MB / 10 min)
- 7 formatos de exportación (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), aswanqa 4 nivel ZIP paquete y 1600×1200 comparación PNG
- Iskay synthesized demo tracks, A/B comparison y automated DSP/export tests

## Imaynatataq qallariy

`index.html`-ta Chrome/Edge 120+ nisqapi kicharichiy, icha [live demo] (https://ztolh.github.io/zaomai-studio/) nisqaman ripuy.
Qhichwa simiman yaykunaykipaqqa, kaypi qhaway: {{SITENAME}}
Automatizada prueba (nodo 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Imaynanchus

Moderno browser (Chrome / Edge 120+ recomendado); OGG Opus export nisqaqa Chromium nisqapi WebCodecs AudioEncoder nisqawan tiyan.

## Qelqasqa

- Runakunapa uyarisqanqa ancha hatunmi (-8 - 4 LUFS), chaymi aswanta musuq takiymanta uyarikun: qallariypi, k'iti siminwan qallarina, mana unayta uyarikunaykipaq.
- Audio nisqaqa kunan p'anqap memoria-nintinpi qelqasqa, manataq jayk'aqpas apaykachakunchu.

## Licenciakuna & Creditos

Proyecto nisqapiqa manan kanchu licencia de código abierto; lamejs / LAME nisqaqa LGPL-3.0 ⁇ qhaway THIRD_PARTY_NOTICES.md.

---

Juk kutipi willakuyta, ekranokunata hinaspa tukuy documentakunataqa [Qhichwa simita qhelqaspa ñawiriy](../../../README.md)

