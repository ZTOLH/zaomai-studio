[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Umuvuduko w'imashini

Umuyagankuba utagira aho uhengamiye, ukoresha gusa urubuga rwa internet. Gushiraho umurongo, guhitamwo urugero rw'umwitwarariko, no gutanga/kuzana ibintu vyose mu karere na JavaScript DSP. Nta backend, nta kwinjiza, nta kwinjira ⁇ ufungura index.html.

## Ibimenyetso

- Ibice bine vy'umuriro: Normal / Super / Pro Max / Firecracker Blast, ugamije -8.0 gushika kuri -3.5 LUFS
- JavaScript DSP yo ku rugero rw'ikigereranyo: EQ, drive, hard clip, tanh saturation, bit-crush, compression/limiting, BS.1770-4 loudness and true-peak normalization
- Amajwi: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max 300 MB / 10 min)
- Ama format 7 yo guhererekanya amakuru (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), hamwe n'ibikoresho vy'indome 4 hamwe na 1600×1200 vyo kugereranya PNG
- Inzira zibiri zo kwerekana, kugereranya A / B no gupima DSP / export

## Gutangura ningoga

Fungura `index.html` muri Chrome / Edge 120+ canke ugende kuri [live demo] ((https://ztolh.github.io/zaomai-studio/).
Nushireho akaririmbo canke ukore demo, uhitemwo urwego, ufyonde Start, ugereranye A/B hanyuma usohore mu buryo wahisemwo.
Ibigeragezo vyakozwe mu buryo bwikora (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Ibisabwa

Ibikoresho vya none (Chrome / Edge 120+ vyasabwe); OGG Opus export isaba Chromium hamwe na WebCodecs AudioEncoder.

## Amanota

- Ubuhinga bwo guhanahana amajwi bukoreshwa n'ijwi ryinshi (-8 gushika kuri -4 LUFS), hejuru cane y'umuziki usanzwe: tangura n'urugero rw'ijwi ku rugero rutoyi kandi wirinde umwanya muremure wo kwumviriza.
- Amajwi asobanurwa gusa mu bwenge bw'aka gapapuro, ntiyigera yandikwa.

## Urutonde rw'ibitabu vy'umutsindo

Ikodegitekerezo c'umushinga ntikigira uruhusha rw'isoko ryuguruye; lamejs / LAME iri muri LGPL-3.0 ⁇ raba THIRD_PARTY_NOTICES.md.

---

Ushaka kumenya n'ibindi, amafoto y'icaduka be n'ibitabu vy'ido n'ido, raba [INKURU Y'IGICHINESE YORONDIWE mu buryo bworoshe](../../../README.md)

