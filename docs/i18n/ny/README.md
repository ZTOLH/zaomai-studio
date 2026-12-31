[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Msakatuli Loudness Blaster

A kwathunthu malo amodzi, osatsegula okha mokweza nyimbo jenereta. Pitani mu njanji, sankhani mlingo mwamphamvu, ndi kupereka / katundu chirichonse kwanuko ndi JavaScript DSP. No backend, palibe uploads, palibe malowedwe ⁇ monga kutsegula index.html.

## Zinthu Zake

- Mbali zinayi zowonjezereka: Normal / Super / Pro Max / Firecracker Blast, cholinga -8.0 mpaka -3.5 LUFS
- Choyera chitsanzo mlingo JavaScript DSP: EQ, pagalimoto, zovuta kopanira, tanh kukhuta, pang'ono-kuphwanya, psinjika / kuchepetsa, BS.1770-4 loudness ndi woona-pachimake normalization
- Zolowera: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (osapitirira 300 MB / mphindi 10)
- 7 katundu akamagwiritsa (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), kuphatikiza 4 mlingo ZIP mtolo ndi 1600 × 1200 poyerekeza PNG
- Awiri anamanga-mu anapanga demo mayendedwe, A / B poyerekeza ndi makina DSP / katundu mayesero

## Yambani Mwamsanga

Tsegulani `index.html` mu Chrome / Edge 120+ kapena pitani ku [live demo] ((https://ztolh.github.io/zaomai-studio/).
Ikani mu nyimbo kapena kusankha pachiwonetsero, sankhani mlingo, dinani Start, yerekezerani A / B ndi katundu mu mtundu wanu wosankhidwa.
Kuyesedwa kwa makina (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Zofunika

Zamakono osatsegula (Chrome / Kudera 120+ analimbikitsa); OGG Opus katundu amafuna Chromium ndi WebCodecs AudioEncoder.

## Zosonyeza

- Kutulutsa kumayendetsedwa mokweza (-8 mpaka pafupifupi -4 LUFS), pamwamba kwambiri pa nyimbo zoyenda bwino: yambani ndi voliyumu ya makina osachepera ndikupewa magawo a headphone.
- Audio imasungidwa kokha m'chikumbukiro cha tabu yamakono ndipo siimakwezedwa.

## Chilolezo & Zopatsidwa

Code ya polojekitiyi ilibe layisensi yotseguka; lamejs / LAME yophatikizidwa ndi LGPL-3.0 ⁇ onani THIRD_PARTY_NOTICES.md.

---

Kuti mudziwe zambiri, zithunzi ndi zolemba zonse, onani [Kuwerenga Kachichepere Kokwanira](../../../README.md)

