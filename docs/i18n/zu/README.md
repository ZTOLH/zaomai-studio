[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Isiphequluli Loudness Blaster

Umshini wokudala umculo ophakeme ozenzakalelayo, owenziwe ngesiphequluli kuphela. Faka ithrekhi, khetha izinga lokuqina, bese uveza / uthumela konke endaweni ngeJavaScript DSP. Akukho-backend, akukho ukulayisha, akukho ukungena ngemvume ⁇ vula nje i-index.html

## Izici

- Izinga ezine eziphakeme: Okujwayelekile / Super / Pro Max / Firecracker Blast, okuhloswe ngalo -8.0 kuya ku -3.5 LUFS
- I-JavaScript DSP ehlanzekile yezinga lesampula: i-EQ, idrayivu, ikliphu elukhuni, ukugcwala kwe-tanh, ukucindezela okuncane, ukucindezelwa / umkhawulo, i-BS.1770-4 i-latency kanye nokujwayelekile okuphezulu
- Ukufakwa: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max 300 MB / 10 min)
- 7 zokuthekelisa takhiwo (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), plus 4 ezingeni ZIP iqoqo futhi 1600 × 1200 ukuqhathanisa PNG
- Izingoma ezimbili zokuhlola ezakhelwe ngaphakathi, ukuqhathanisa kwe-A / B nokuhlolwa okuzenzakalelayo kwe-DSP / ukuthekelisa

## Qala Ngokushesha

Vula i-`index.html` ku-Chrome / Edge 120 + noma uvakashele [ukudluliswa bukhoma](https://ztolh.github.io/zaomai-studio/).
Faka ithrekhi noma ukhethe idemo, khetha izinga, chofoza Qala, qhathanisa A / B bese ukuthekelisa ifomethi oyikhethile.
Ukuhlolwa okuzenzakalelayo (inothi 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Izidingo

Isiphequluli sesimanje (i-Chrome / Edge 120 + inconyelwe); Ukuthekelisa i-OGG Opus kudinga i-Chromium ene-WebCodecs AudioEncoder.

## Amanothi

- Umphumela ulawulwa ngokuzwakalayo (-8 kuya ku-4 LUFS), okuphezulu kakhulu kunomculo ojwayelekile wokusakaza: qala ngevolumu yesistimu okungenani futhi ugweme izikhathi ezinde zamahedfoni.
- Umsindo uyahlanjululwa kuphela enkumbulweni yethebhu yamanje futhi awukaze ulayishwe.

## Amalayisense Nezikweletu

Ikhodi yephrojekthi ayinayo ilayisense evulekile; i-lamejs / LAME ehlanganisiwe yi-LGPL-3.0 ⁇ bheka i-THIRD_PARTY_NOTICES.md.

---

Ukuze uthole imininingwane eyengeziwe, izithombe zesikrini kanye nedokhumenti ephelele, bheka [INDLELA EYENZEKAYO Yokufunda IsiShayina Esenziwe Lula](../../../README.md)

