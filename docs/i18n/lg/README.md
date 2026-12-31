[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB — Ekyuma ekikuba amaloboozi ga Browser

Ekyuma ekikola ennyimba eziwulikika nga tezikyukakyuka, nga zikozesa browser yokka. Suula mu track, londa eddaala ly'amaanyi, era okole/okufulumya buli kimu mu kitundu ne JavaScript DSP. Tewali backend, tewali uploads, tewali login — just open index.html.

## Ebintu

- Emitendera ena egiyongera: Empisa / Super / Pro Max / Firecracker Blast, ekigendererwa -8.0 okutuuka ku -3.5 LUFS
- Pure sample-level JavaScript DSP: EQ, drive, hard clip, tanh saturation, bit-crush, compression/limiting, BS.1770-4 loudness and true-peak normalization
- Ennyingiza: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (ekigero kya 300 MB / 10 min)
- Enkola 7 ez'okutambuza (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), n'empapula ya ZIP ey'emirundi 4 ne 1600×1200
- Ebitambi bibiri eby'okulaga ebizimbiddwa, okugeraageranya A/B n'ebigezo bya DSP/okufulumya ebya automated

## Okutandika Amangu

Ggulawo `index.html` mu Chrome / Edge 120+ oba genda ku [live demo] ((https://ztolh.github.io/zaomai-studio/).
Yingiza akayimba oba londawo demu, londa omutendera, sooka okakase Start, geraageranya A/B era ogule mu kika ky'olondemu.
Ebigezo eby'omulembe (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Ebisaanyizo

Browser ey'omulembe (Chrome / Edge 120+ ekkirizibwa); OGG Opus export yeetaaga Chromium ne WebCodecs AudioEncoder.

## Ebimu ku byo

- Okufulumya kussibwa mu ddoboozi ery'omwanguka (-8 okutuuka ku -4 LUFS), okusinga n'eddoboozi ly'ennyimba ezisaasaanira: tandika n'omuwendo gw'olulimi ogusembayo era weewale okuteekawo eddirisa eringi.
- Audio esomebwa mu bujjukizi bwa ttab eno yokka era tebuggibwawo.

## License & Credits

Koodi ya pulojekiti terina layisinsi ya open-source etegeerekeka; bundled lamejs / LAME ye LGPL-3.0 — laba EBIRANGO_EBINTU_BY'OKUSATU.md.

---

Okumanya ebisingawo, ebifaananyi by'ekizikiza n'ebitabo byonna, laba [ENKULU EY'OBUCHINJA Obwanguyiddwa](../../../README.md)

