[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Browser Loudness Blaster

Igikoresho co gucapura umuziki gifise ijwi rirenga, kirimwo gusa ivyuma vy'ugupimisha. Gushira mu kibanza c'umutsindo, gutora urugero rw'uburemere, no gutanga/gucuruza ibintu vyose ku butaka ukoresheje JavaScript DSP. Nta nyuma, nta kwinjiza canke kwinjira ⁇ fungura index.html gusa.

## Ibimenyetso

- Ibipimo bine bikwiye kwongerekana: Normal / Super / Pro Max / Firecracker Blast, bigamije -8.0 gushika -3.5 LUFS
- DSP JavaScript y'urugero rw'icerekana: EQ, drive, hard clip, tanh saturation, bit-crush, compression/limitation, BS.1770-4 loudness and true peak normalization
- Input: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max 300 MB / 10 min)
- 7 amafomati yo kwunguruza (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), hamwe n'isandugu y'indero z'amazinga 4 na PNG yo kugereranya 1600×1200
- Imirongo ibiri y'ukwerekana, igereranya ry'A/B n'igerageza ry'ubuhinga bwa DSP/ubuhinduzi bw'ibitabu

## Gutangura ningoga

Niwikingure `index.html` muri Chrome / Edge 120+ canke uje kuri [demo] z'ubuzima(https://ztolh.github.io/zaomai-studio/).
Niwiture umuziki canke uhitemwo igiteramo, hitamwo ikibanza, ukande ku ntambwe ya Start, ugereranye A/B hanyuma ucire hanze mu buryo wahisemwo.
Ibikoresho vy'ubushakashatsi
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Ibisabwa

Umuvugizi w'ubu (Chrome / Edge 120+ ni vyo vyasabwa); OGG Opus yoherezwa hanze irasaba Chromium ifise WebCodecs AudioEncoder.

## Amanota

- Umuvuduko w'umuziki urakomeye cane (kuva ku 8 gushika ku -4 LUFS), ukaba uri hejuru cane y'uwusanzwe utuma umuziki uca mu buhinga bwa none: nuce utangura n'umuvuduko mutoyi cane, kandi wirinde ibiganiro birebire vy'amajwi.
- Amajwi arasomwa gusa mu bubiko bw'ibitabu biriho ubu, kandi ntiyigera ashirwa ku rubuga.

## Urutonde rw'ibitabu vy'umutsindo

Code y'umushinga nta ruhusha rw'urubuga ruseruka rufise; LAME/LAME ni LGPL-3.0 ⁇ raba THIRD_PARTY_NOTICES.md.

---

Ushaka kumenya n'ibindi, amafoto y'icaduka be n'ibitabu vy'ido n'ido, raba [INKURU Y'IGICHINESE YORONDIWE mu buryo bworoshe](../../../README.md)

