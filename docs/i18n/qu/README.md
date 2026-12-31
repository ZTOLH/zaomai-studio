[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Browser Loudness Blaster (Qhapaq Ñan)

Kayqa puramente estático, browser-llapaq ancha kallpawan takiy generador. Qhichwapi qhichwa simipi takikunata churay, chantapis intensidad nivelta akllay, tukuy ima ima localman JavaScript DSP nisqawan renderiza/exporta. Mana ima backend, mana ima upload, mana ima yaykunapaq ⁇ index.html nisqallapi kichariy.

## Imaynatan

- Tawa ch'aqway: Normal / Super / Pro Max / Firecracker Blast, -8.0 -3.5 LUFS
- Samanta JavaScript DSP: EQ, drive, hard clip, tanh saturation, bit-crush, compression/limiting, BS.1770-4 loudness and true-peak normalization
- Rikuykuna: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (maypi 300 MB / 10 min)
- 7 export formats (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), plus a 4-level ZIP bundle and a 1600×1200 comparison PNG
- Iskay siminchaykuna, A/B kikinchaykuna, DSP/exportación automática

## Imaynatataq qallariy

`index.html`-ta Chrome/Edge 120+pi kichariy icha [live demo] (https://ztolh.github.io/zaomai-studio/) nisqaman ripuy.
Qhichwa simiman yaykunaykipaq, huk raphipi qillqay, chaymantapas huk raphiwan, huk nivelta akllay, Start nisqapi k'itiy, A/B nisqawan kikinchay, hinaspa ima formatopichus munasqaykita churay.
Automatizado prueba (nodo 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Imaynanchus

Kunan pacha browser (Chrome / Edge 120+ recomendado); OGG Opus export nisqaqa Chromium nisqapi WebCodecs AudioEncoder nisqawan llamk'achin.

## Qelqasqa

- Kayqa ancha kallpa (-8 - 4 LUFS) nisqawan, aswan hatun waqachinapaq: qallariypi k'uchilla kaqtin, ama unayta uyarikuychu.
- Audioqa kunan p'anqata yuyarinapaqmi, mana jayk'aqpas apaykachakunchu.

## Licenciakuna & Creditos

Proyecto nisqa mana mayqenpis licencia de código abierto kanchu; lamejs / LAME nisqaqa LGPL-3.0 ⁇ qhaway THIRD_PARTY_NOTICES.md.

---

Juk kutipi willakuyta, ekranokunata hinaspa tukuy documentakunataqa [Qhichwa simita qhelqaspa ñawiriy](../../../README.md)

