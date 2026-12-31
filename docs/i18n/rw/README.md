[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Ibikoresho byo gupima urusaku

Gahunda yo gukora umuziki mu ijwi riranguruye, ikora gusa kuri mushakisha. Kureka umurongo, ugahitamo urwego rwimbaraga, hanyuma ugatanga / kohereza ibintu byose aho uherereye hamwe na JavaScript DSP. Nta backend, nta kohereza, nta kwinjira ⁇ fungura index.html.

## Imirimo

- Amashami ane y'inyongera: Ibisanzwe / Super / Pro Max / Firecracker Blast, igamije -8.0 kugeza -3.5 LUFS
- Icyitegererezo cyuzuye cya JavaScript DSP: EQ, disiki, hard clip, tanh saturation, bit-crush, compression / limiting, BS.1770-4 loudness na true-peak normalisation
- Ibyinjira: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max 300 MB / 10 min)
- Imiterere 7 yo kohereza (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), hiyongereyeho inyandiko ya ZIP y'ibyiciro 4 hamwe na 1600 × 1200 igereranya PNG
- Inzira ebyiri zubatswe muri synthesized demo, A / B kugereranya na automated DSP / ibizamini byo kohereza hanze

## Gutangira vuba

Fungura `index.html` muri Chrome / Edge 120+ cyangwa usuye [live demo] ((https://ztolh.github.io/zaomai-studio/).
Shyiraho indirimbo cyangwa uhitemo demo, hitamo urwego, kanda Gutangira, ugereranye A / B no kohereza muburyo wahisemo.
Ibizamini byikora (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Ibyo usabwa

Mushakisha igezweho (Chrome / Edge 120+ byasabwe); OGG Opus kohereza bisaba Chromium hamwe na WebCodecs AudioEncoder.

## Ibimenyetso

- Ibisohoka bigenzurwa cyane (-8 kugeza hafi -4 LUFS), birenze kure umuziki usanzwe: tangira hamwe nubunini bwa sisitemu ku gipimo cyo hasi kandi wirinde amasomo maremare ya headphone.
- Amajwi asobanurwa gusa mubyibuke bya tabu ya none kandi ntabwo yigeze yoherezwa.

## Imirimo y'ubucuruzi

Kodegisi y'umushinga ntabwo ifite uruhushya rwihariye rw'isoko ifunguye; lamejs / LAME iherekejwe na LGPL-3.0 ⁇ reba THIRD_PARTY_NOTICES.md.

---

Niba ushaka ibindi bisobanuro, amashusho ya screenshot n'inyandiko yuzuye, reba [Gusoma mu rurimi rw'igishinwa cyoroheje](../../../README.md)

