[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Browser Loudness Blaster

E dua na generator ni ivakatagi e sega ni dau vakayagataki, e dau vakayagataki ga ena browser. Vakamuria e dua na track, digia e dua na ivakatagedegede ni kaukauwa, ka vakarautaka/veilakoyaki mai na vanua vata kei na JavaScript DSP. Sega na backend, sega na uploads, sega na curu ⁇ dolava ga index.html.

## iTuvatuva

- Va na ivakatagedegede ni tubu: Na ivakarau / Super / Pro Max / Firecracker Blast, e inaki -8.0 ki na -3.5 LUFS
- Na DSP ni JavaScript e na ivakatagedegede ni vakatakarakara: EQ, drive, hard clip, tanh saturation, bit-crush, compression/limiting, BS.1770-4 loudness and true-peak normalization
- Na kena curu: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max 300 MB / 10 min)
- 7 na format ni veilakoyaki (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), vakaikuritaki e dua na 4 na ivakatagedegede ni ZIP kei na dua 1600×1200 comparison PNG
- E rua na demo track ni kena vakacurumi, A/B comparison kei na DSP/export test automated

## Tekivu totolo

Dolava na `index.html` ena Chrome / Edge 120+ se sikova na [live demo](https://ztolh.github.io/zaomai-studio/).
Me biu e dua na ilakolako se digitaka e dua na demo, digia e dua na ivakatagedegede, kiliki Start, vakatauvatani A / B ka vakauta ki na nomu format digitaki.
Na vakatovolei ni vakacuruilavo (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Na ka e gadrevi

Na dauvakadewa ni gauna oqo (Crom / Edge 120+ e tukuni); na kena vakau mai na OGG Opus e gadrevi kina na Chromium kei na WebCodecs AudioEncoder.

## iVakamacala

- Na kena icurucuru e dau rogolevu (-8 ina -4 na LUFS), e sivia sara ga na ivakatagi e dau veitaratara voli: tekivu ena levu ni domo ni ivakarau qai kua ni taura na gauna balavu me rogoci kina na vakarorogo.
- E dau volai ga ena kena iwiliwili na rorogo ni vosa ena gauna qo, qai sega ni vakau.

## Laivani & iTaukei

E sega ni dua na laiseni ni dola-vuqa e tu kina na code ni porokaramu; na lamejs / LAME e tiko ena LGPL-3.0 ⁇ raica na THIRD_PARTY_NOTICES.md.

---

Me ikuri ni ivakamacala, iyaloyalo kei na ivolatukutuku taucoko, raica na [WASE VAKARUA NI VOSA VAKAIVOLATABU](../../../README.md)

