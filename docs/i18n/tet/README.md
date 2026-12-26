[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB — Browser Loudness Blaster

Uma gerador de música estática, navegador-de'it. Hatún iha pista ida, hili nivel intensidade no renderiza/esporta hotu ho JavaScript DSP. La iha backend, la iha uploading, la halo login — so buka index.html

## Karakterístika

- Nível haat ne'ebé aumenta: Normal / Super / Pro Max / Explozaun Petróleu, ho meta -8.0 to -3.5 LUFS
- DSP JavaScript purísimu ho nível amostra: EQ, drive, clip-hard, tanh saturation, bit-crush, compression/limiting, BS.1770-4 loudness no normalizasaun true-peak
- Inputs: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max 300 MB / 10 min)
- 7 formatu esportasaun (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), plus bundle ZIP ho nivel 4 no komparásaun PNG 1.600×1.200
- Duas sintetizadu integradu demo trilhas, A / B komparasaun no DSP automatizada/esportasaun testes

## Inísiu Rápidu

Abre `index.html` iha Chrome / Edge 120+ ka vizita [live demo](https://ztolh.github.io/zaomai-studio/).
Soe iha pista ka hili demo, hili nível ida, hakotu Startu, kompara A/B no esporta ba formatu ne'ebé mak ita-nia hakarak.
Teste automatizadas (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Requirements

Navegadór modernu (Chrome / Edge 120+ recomendadu); Esportasaun OGG Opus presiza Chromium ho WebCodecs AudioEncoder.

## Nota

- Saída mak masterizada boot (-8 to'o -4 LUFS), aas liu streaming múzika normal: hahú ho volumu sistema iha minimu no evita sessaun fone de ouvido longus.
- Áudio dekodifika deit iha memória tab atual no la'ós mai ho boot.

## Lisensiamentu & Kreditu

Projetu kódigu la iha lisensa open-source explísitu; bundled lamejs / LAME is LGPL-3.0 — see THIRD_PARTY_NOTIFICATIONS.md.

---

Para hetan de'it detalhes, screenshots no documentasaun kompletu, hare [Full Simplified Chinese README](../../../README.md)

