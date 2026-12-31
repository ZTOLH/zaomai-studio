[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Browser Loudness Blaster

E dua na generator ni ivakatagi rogolevu, browser-ga. Lutu ena dua na salatu, digitaka e dua na ivakatagedegede ni kaukauwa, ka render/volai tani na veika kece ena vanua vata kei na JavaScript DSP. Sega ni backend, sega ni uploads, sega ni curu ⁇ dolava ga na index.html.

## iTuvatuva

- E va na ivakatagedegede ni tubu cake: Normal / Super / Pro Max / Firecracker Blast, targeting -8.0 to -3.5 LUFS
- DSP ni JavaScript ena ivakatagedegede ni ivakaraitaki savasava: EQ, draiva, hard clip, tanh saturation, bit-crush, compression/limiting, BS.1770-4 loudness and true-peak normalization
- Na icurucuru: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (na levu duadua e 300 MB / 10 na miniti)
- 7 na ituvatuva ni kena vakau (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), vakakina e dua na 4-level ZIP bundle kei na 1600×1200 vakatauvatani PNG
- E rua na built-in synthesized demo tracks, A/B comparison and automated DSP/export tests

## Tekivu totolo

Dolava na `index.html` ena Chrome/Edge 120+ se sikova na [live demo] ((https://ztolh.github.io/zaomai-studio/).
Vakacuruma e dua na sere se digitaka e dua na demo, digia e dua na ivakatagedegede, kiliki Tekivu, vakatauvatana A/B ka vakauta ena nomu ituvatuva digitaki.
Na vakatovotovo vakalivaliva (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Na ka e gadrevi

Na barausa ni gauna oqo (Chrome/Edge 120+ e vakatututaki); OGG Opus export requires Chromium with WebCodecs AudioEncoder.

## iVakamacala

- Na icavacava e lewa na domolevu (-8 me baleta -4 LUFS), yawa cake mai na ivakatagedegede ni ivakatagi vakawasoma: tekivu ena kena levu duadua na ivakarau ni gacagaca ka levea na gauna balavu ni headphone.
- Na rorogo e decoded ga ena vakanananu ni tab ena gauna oqo ka sega ni uploaded.

## Laivani & iTaukei

Na nabavuni ni cakacaka e sega ni dua na laiseni dolava-ivakadewa; bundled lamejs / LAME sa LGPL-3.0 ⁇ raica na THIRD_PARTY_NOTICES.md.

---

Me ikuri ni ivakamacala, iyaloyalo kei na ivolatukutuku taucoko, raica na [WASE VAKARUA NI VOSA VAKAIVOLATABU](../../../README.md)

