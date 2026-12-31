[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Blaster de sa fortza de su navigadore

Unu generadore de mùsica fortza, puramente istàticu, solu pro su navigatore. B'at a fàghere una pista, a leare unu livellu de intensidade e a rendere/exportare totu in logu cun JavaScript DSP. No backend, no uploads, no login ⁇ apert just index.html.

## Caraterìsticas

- Quatru livellu de iscalada: Normale / Super / Pro Max / Blast Firecracker, sighende -8.0 a -3.5 LUFS
- DSP JavaScript de livellu pro campione puru: EQ, dischinu, clip duru, saturazione tanh, bit-crush, cumpressione/limitatzione, BS.1770-4 fortza e normalizatzione de picu veros
- Input: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max 300 MB / 10 min)
- 7 formatos de esportatzione (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), prus unu bundle ZIP de 4 livellos e una PNG de cunfrontu 1600×1200
- Duas tratas de dimostrazione sintetizadas integradas, cunfrontu A/B e test automàticos DSP/export

## Comintzu de s'isperimentu

Abriende `index.html` in Chrome / Edge 120+ o visitare sa [demo live](https://ztolh.github.io/zaomai-studio/).
Intra una pista o sceghet una demo, scelghet unu livellu, cliccat in Start, comparat A/B e esportat in su formadu de sa scelta.
Is testis automàticos (Nodu 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Requisitos

Su navigadore modernu (Crom / Edge 120+ cunsigliadu); s'exportatzione OGG Opus rechet Chromium cun WebCodecs AudioEncoder.

## Notas

- Sa sorta est domìniga a forte (-8 a belle -4 LUFS), meda subra de sa mùsica normale de streaming: cumintzare cun su volume de sistema minimu e evitare sesiones longas de fruneddos.
- S'àudio est decodificadu solu in sa memòria de s'incàrriga curriente e no est mai incùdidu.

## Licèntzia e creditos

Su còdighe de su progetu non tenet una lìsenza de fonte aberta esplicita; lamejs / LAME bundled est LGPL-3.0 ⁇ bìdere THIRD_PARTY_NOTICES.md.

---

Pro prus detàllios, iscranes e documentatzione cumpleta, agatare su [Completa Lìtera de su chinesu simplificadu](../../../README.md)

