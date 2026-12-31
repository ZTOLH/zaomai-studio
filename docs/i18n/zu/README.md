[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Isiphequluli Loudness Blaster

I-generator yomculo wezwi eliphezulu engashintshi, esebenza kusiphequluli kuphela. Faka ithrekhi, ukhethe izinga lokuqina, futhi wenze / uthumele yonke into endaweni yangakini nge-JavaScript DSP. Ayikho i-backend, akukho ukulayisha, akukho ukungena ngemvume ⁇ vele uvule index.html.

## Izici

- Amazinga amane akhuphukayo: Okujwayelekile / Super / Pro Max / Ukuqhuma kwe-Firecracker, okubhekiswe ku -8.0 kuya ku -3.5 LUFS
- I-JavaScript DSP esezingeni lesampula: EQ, idrayivu, i-hard clip, ukusuthiswa kwe-tanh, ukuchotshozwa kwamabhithi, ukucindezela / ukukhawulela, i-BS.1770-4 ukuphakama komsindo nokujwayelekile okuyiqiniso
- Okufakiwe: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (okungenani 300 MB / 10 amaminithi)
- Amafomethi wokuthekelisa ayi-7 (i-WAV 16/24/32f, i-MP3, i-FLAC, i-OGG Opus, i-AIFF), kanye neqoqo le-ZIP elinamazinga ama-4 ne-1600 × 1200 ukuqhathanisa i-PNG
- Izingoma ezimbili ezihlanganisiwe ze-demo, ukuqhathanisa kwe-A / B kanye nokuhlolwa okuzenzakalelayo kwe-DSP / ukuthekelisa

## Qala Ngokushesha

Vula i-`index.html` ku-Chrome / Edge 120+ noma uvakashele [idemo bukhoma] ((https://ztolh.github.io/zaomai-studio/).
Faka ithrekhi noma ukhethe i-demo, khetha izinga, chofoza u-Qala, qhathanisa A/B bese uthumela ngefomethi oyikhethile.
Ukuhlolwa okuzenzakalelayo (iNode 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Izidingo

Isiphequluli sesimanje (Kunconywa i-Chrome / Edge 120+); ukuthekelisa i-OGG Opus kudinga i-Chromium ene-WebCodecs AudioEncoder.

## Amanothi

- Umsindo wokukhipha ulawulwa kakhulu (-8 kuya cishe ku-4 LUFS), ungaphezulu kakhulu komculo ojwayelekile wokusakaza: qala ngevolumu yohlelo okungenani futhi ugweme izikhathi ezinde zamahedfoni.
- Umsindo uhunyushwa kuphela enkumbulweni yethebhu yamanje futhi ungalokothi ulayishwe.

## Amalayisense Nezikweletu

Ikhodi yephrojekthi ayinayo ilayisense yomthombo ovulekile; i-lamejs / LAME ehlanganisiwe yi-LGPL-3.0 ⁇ bheka THIRD_PARTY_NOTICES.md.

---

Ukuze uthole imininingwane eyengeziwe, izithombe zesikrini kanye nedokhumenti ephelele, bheka [INDLELA EYENZEKAYO Yokufunda IsiShayina Esenziwe Lula](../../../README.md)

