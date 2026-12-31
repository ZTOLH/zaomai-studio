[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB — Igikoresho co gutera ijwi ry'umucukumbuzi

Umuziki utagira aho uhengamiye, ukoreshwa n'abashakashatsi gusa. Koresha akaririmbo, hitamwo urugero rw'urugero, hanyuma utange/utware ibintu vyose mu kibanza cawe ukoresheje JavaScript DSP. Nta backend, nta kurungika, nta kwinjira gusa ufungure index.html.

## Ibimenyetso

- Ibice bine vy'umuriro: Normal / Super / Pro Max / Firecracker Blast, ugamije -8.0 gushika kuri -3.5 LUFS
- JavaScript DSP yo ku rugero rw'ikigereranyo: EQ, drive, hard clip, tanh saturation, bit-crush, compression/limiting, BS.1770-4 loudness na true-peak normalization
- Amajwi: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max 300 MB / 10 min)
- 7 ama format yo gutwara ibintu (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), hamwe n'ibikoresho vy'indondoro y'impapuro z'ubutumwa biri ku rwego rwa 4 hamwe na porogaramu yo kugereranya ya PNG iri kuri 1600×1200
- Inzira zibiri z'ibiteramo, kugereranya A/B no gupima DSP/export

## Gutangura ningoga

Fungura `index.html` muri Chrome / Edge 120+ canke ugende kuri [live demo] ((https://ztolh.github.io/zaomai-studio/).
Ushireho indirimbo canke uhitemwo demo, hitamwo urwego, ufyonde Start, ugereranye A/B hanyuma ukore export mu buryo wahisemwo.
Ibipimo vy'imashini (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Ibisabwa

Ibikoresho vya none (Chrome / Edge 120+ nivyo vyasabwe); OGG Opus export isaba Chromium hamwe na WebCodecs AudioEncoder.

## Amanota

- Amajwi avugwa mu buryo bw'amajwi arimwo ijwi ryinshi (-8 gushika ku -4 LUFS), akaba ari menshi cane kuruta umuziki usanzwe uvugirwa: batangure n'ijwi ritoyi cane kandi mwirinde gukoresha amajwi menshi mu matwi.
- Amajwi aca ahindurwa gusa mu bwenge bw'aka gapapuro, ntiyigere ashirwa kuri ako gapapuro.

## Urutonde rw'ibitabu vy'umutsindo

Kode y’umugambi nta ruhusha rwo gukoresha inkomoko yuguruye; lamejs / LAME ni LGPL-3.0 — raba AMATANGAZO_Y'UMUGAMBI_WA GATATU.md.

---

Ushaka kumenya n'ibindi, amafoto y'icaduka be n'ibitabu vy'ido n'ido, raba [INKURU Y'IGICHINESE YORONDIWE mu buryo bworoshe](../../../README.md)

