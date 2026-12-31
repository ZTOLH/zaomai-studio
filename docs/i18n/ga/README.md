[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB - Blaster Loudness Brabhsálaí

Gineadóir ceoil ard statach, brabhsálaí amháin. Buail isteach rian, roghnaigh leibhéal déine, agus rindreáil / easpórtáil gach rud go háitiúil le JavaScript DSP. Gan inneall, gan aon uaslódála, gan logáil isteach - níl le déanamh ach index.html a oscailt.

## Features

- Ceithre leibhéal formhéadaithe: Gnáth / Super / Pro Max / Firecracker Blast, ag díriú -8.0 go -3.5 LUFS
- JavaScript íon ar leibhéal an tsampla DSP: EQ, tiomántán, gearrthóg crua, sáithiú tan, giotánbhrú, comhbhrú/teorannú, treise BS.1770-4 agus gnáthú fíorbhuaic
- Ionchuir: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (uasmhéid 300 MB / 10 nóim)
- 7 bhformáid easpórtála (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), chomh maith le beart ZIP 4-leibhéal agus PNG comparáide 1600×1200
- Dhá rian taispeána sintéiseithe ionsuite, comparáid A/B agus tástálacha uathoibrithe DSP/onnmhairithe

## Tosaíocht Ceart

Oscail `index.html` i Chrome / Edge 120+ nó tabhair cuairt ar an [taispeántas beo] (https://ztolh.github.io/zaomai-studio/).
Buail isteach rian nó roghnaigh taispeántas, roghnaigh leibhéal, cliceáil Tosaigh, déan comparáid idir A/B agus easpórtáil i do rogha formáid.
Tástálacha uathoibrithe (Nóid 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Requirements

Brabhsálaí nua-aimseartha (moltar Chrome / Edge 120+); Éilíonn easpórtáil OGG Opus Cróimiam le WebCodecs AudioEncoder.

## Nótaí

- Déantar máistreacht ar an aschur os ard (-8 go dtí thart ar -4 LUFS), i bhfad os cionn an ghnáthcheoil sruthaithe: tosaigh le toirt an chórais ar a laghad agus seachain seisiúin fhada cluasáin.
- Ní dhéantar fuaim a dhíchódú ach i gcuimhne an chluaisín reatha agus ní uaslódáiltear í riamh.

## Ceadúnas & Creidtí

Níl ceadúnas foinse oscailte sainráite ag cód an tionscadail; lamejs cuachta / Is é LAME LGPL-3.0 - féach THIRD_PARTY_NOTICES.md.

---

Le haghaidh tuilleadh sonraí, grianghraifí scáileán agus doiciméadú iomlán, féach an [Cluiche Aistriúcháin Shínis Simplified README](../../../README.md)

