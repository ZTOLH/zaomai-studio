[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Blaster Loudness Browser

Generator fuaime go hiomlán staitciúil, brabhsálaí amháin. Cuir isteach ceol, roghnaigh leibhéal dianchta, agus a dhéanamh / allmhairí go háitiúil le JavaScript DSP. Níl aon iar-chúl, gan uploads, gan logáil isteach ⁇ ach oscailt index.html.

## Features

- Ceithre leibhéal éascála: Normal / Super / Pro Max / Firecracker Blast, ag spriocdhíriú -8.0 go -3.5 LUFS
- DSP JavaScript neamh-sampla: EQ, tiomáint, clipe crua, sáithíocht tanh, bit-crush, comhras/ teorainn, fuaime BS.1770-4 agus réasúnaíocht fíor-pico
- Inputs: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max 300 MB / 10 min)
- 7 fhormáid allmhairithe (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), a thuilleadh ar phacáiste 4 leibhéal ZIP agus comparáid PNG 1600 × 1200
- Tá dhá thráca taispeántais sintéiseach suite i, comparáid A/B agus tástálacha DSP / onnmhairithe uathoibrithe

## Tosaíocht Ceart

Oscail `index.html` i Chrome / Edge 120+ nó tabhair cuairt ar an [deimhniú beo](https://ztolh.github.io/zaomai-studio/).
Cuir isteach trac nó roghnaigh demo, roghnaigh leibhéal, cliceáil Start, comparáid A / B agus onnmhairí sa bhformáid a roghnaíonn tú.
Teastálacha uathoibrithe (Nód 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Requirements

Brabhsálaí nua-aimseartha (Chrome / Edge 120+ molta); OGG Opus a onnmhairí éilíonn Chromium le WebCodecs AudioEncoder.

## Nótaí

- Tá an aschur a mhaighnítear go hard (-8 go thart ar -4 LUFS), i bhfad níos airde ná ceol a sruthú: tosaigh le fuaim chórais ar a laghad agus seachnóidh séachtaí headphone fada.
- Déacódtar fuaime ach i gcuimhne an tábla reatha agus ní uaslódáiltear riamh.

## Ceadúnas & Creidtí

Níl ceadúnas oscailte ar bith ag cód an tionscadail; tá lamejs / LAME bundled LGPL-3.0 ⁇ féach THIRD_PARTY_NOTICES.md.

---

Le haghaidh tuilleadh sonraí, grianghraifí scáileán agus doiciméadú iomlán, féach an [Cluiche Aistriúcháin Shínis Simplified README](../../../README.md)

