[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Brabhsálaí Loudness Blaster

Is gineadóir ceoil ard static, brabhsálaí amháin é. Tarraing rian isteach, roghnaigh leibhéal déine, agus déan / onnmhairiú gach rud go háitiúil le DSP JavaScript. Gan chúlchríoch, gan uaslódáil, gan logáil isteach ⁇ díreach index.html oscailte.

## Features

- Ceithre leibhéal ag éascú: Normal / Super / Pro Max / Firecracker Blast, ag díriú -8.0 go -3.5 LUFS
- DSP JavaScript ar leibhéal samplach íon: EQ, tiomáint, clipe crua, saturation tanh, brú beag, comhbhrú / teorainnithe, BS.1770-4 loudness agus normáil fíor-spic
- Iontrálacha: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (uasmhéid 300 MB / 10 nóiméad)
- 7 bhformáid onnmhairiúcháin (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), chomh maith le bundle ZIP 4 leibhéal agus comparáid 1600 × 1200 PNG
- Dhá rianta taispeána sintéiseacha tógtha isteach, comparáid A / B agus tástálacha uathoibrithe DSP / onnmhairithe

## Tosaíocht Ceart

Oscail `index.html` i Chrome / Edge 120+ nó tabhair cuairt ar an [demo beo] ((https://ztolh.github.io/zaomai-studio/).
Tarraing isteach rian nó tagh taispeántas, roghnaigh leibhéal, cliceáil ar Thosaigh, comparáid A/B agus easpórtáil i bhformáid a roghnaigh tú.
Tástálacha uathoibrithe (Nód 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Requirements

Brabhsálaí nua-aimseartha (mholtar Chrome / Edge 120+); teastaíonn Chromium le WebCodecs AudioEncoder ó OGG Opus chun é a onnmhairiú.

## Nótaí

- Tá an t-aschur máistreáilte go hard (-8 go thart ar -4 LUFS), i bhfad níos airde ná ceol sruthú gnáth: tosú le tobar an chórais ag an íosmhéid agus seisiúin fada cluasáin a sheachaint.
- Déantar an fuaim a dhíchódú ach amháin i gcuimhne an táib reatha agus ní uaslódáiltear é riamh.

## Ceadúnas & Creidtí

Níl ceadúnas foinse oscailte sainráite ag cód an tionscadail; tá lamejs / LAME LGPL-3.0 le chéile ⁇ féach THIRD_PARTY_NOTICES.md.

---

Le haghaidh tuilleadh sonraí, grianghraifí scáileán agus doiciméadú iomlán, féach an [Cluiche Aistriúcháin Shínis Simplified README](../../../README.md)

