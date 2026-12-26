[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Browser Loudness Blaster

Igikoresho cy'umuzika gihamye gusa, gitangwa mu mushakisha gusa. Kanda ku murongo, hitamo urwego rw'uburemere, hanyuma ujye ukora / wohereze ibintu byose ahagana aho ukoresheje JavaScript DSP. Nta nyuma, nta kuzamura, nta kwinjira ⁇ fungura index.html gusa.

## Imirimo

- Ibipimo bine bikomeza kwiyongera: Normal / Super / Pro Max / Firecracker Blast, bigamije -8.0 kugeza -3.5 LUFS
- DSP JavaScript y'icyitegererezo cyoroheje: EQ, diski, clip nzima, saturation ya tanh, bit-crush, compression/limiting, BS.1770-4 loudness na true peak normalization
- Input: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (iburebure bwa MB 300 / 10 min)
- 7 amashusho yo kohereza hanze (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), hamwe n'urubuga rw'amabaruwa rw'indangamuntu rw'ibice bine na PNG y'urugero rwa 1600 × 1200
- Imyitozo ibiri ya demo yashyizwe mu nzu, ugereranya A / B no gupima DSP / kohereza hanze

## Gutangira vuba

Fungura `index.html` muri Chrome / Edge 120+ cyangwa se ugende kuri [demo live](https://ztolh.github.io/zaomai-studio/).
Shyiraho umuziki cyangwa uhitemo igitaramo, hitamo urwego, kanda Start, ugereranye A / B hanyuma wohereze mu buryo watoranyije.
Ibikoresho by'ubushakashatsi
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Ibyo usabwa

Porogaramu yo gusesengura ya none (Chrome / Edge 120+ ni byiza); OGG Opus yoherezwa hanze ikenera Chromium ifite WebCodecs AudioEncoder.

## Ibimenyetso

- Umusaruro utegurwa mu ijwi riranguruye (-8 kugeza hafi -4 LUFS), hejuru cyane y'umuzika usanzwe ukoreshwa: tangira ufite umuvuduko w'umurongo muto kandi wirinde ibiganiro birebire bya za headphone.
- Amajwi asomwa mu buryo bw'ububiko gusa mu butumwa bwo ku rubuga, kandi ntiyigera ashyirwa kuri interineti.

## Imirimo y'ubucuruzi

Code y'umushinga nta ruhushya rwanditse rwo gukora isoko ryuguruye; lamejs / LAME yafunzwe ni LGPL-3.0 ⁇ reba THIRD_PARTY_NOTICES.md.

---

Niba ushaka ibindi bisobanuro, amashusho ya screenshot n'inyandiko yuzuye, reba [Gusoma mu rurimi rw'igishinwa cyoroheje](../../../README.md)

