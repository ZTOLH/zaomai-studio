[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Browser Loudness Blaster

Zopangira nyimbo zokhazokha, zolimba za msakatuli. Dulani njanji, sankhani mphamvu, ndikupereka / kutumiza zonse pamalopo ndi JavaScript DSP. Palibe kumbuyo, palibe kukweza, palibe kulowa ⁇ kungotsegula index.html.

## Zinthu Zake

- Mlingo wa 4 wokwera: Normal / Super / Pro Max / Firecracker Blast, kutengera -8.0 mpaka -3.5 LUFS
- Pure chitsanzo mlingo JavaScript DSP: EQ, galimoto, zovuta clip, tanh kukhuta, bit-kuphwanya, kupsinjika / malire, BS.1770-4 mkulu ndi kwenikweni pachimake normalization
- Zopatsa mphamvu: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max 300 MB / 10 min)
- 7 katundu akamagwiritsa (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), kuphatikiza 4 mlingo ZIP gulu ndi 1600 × 1200 poyerekeza PNG
- Zithunzi ziwiri zopangidwa ndi ma demo, kuyerekezera A / B ndi kuyesa kwa DSP / kutumiza kwapaulendo

## Yambani Mwamsanga

Tsegulani `index.html` mu Chrome / Edge 120+ kapena pitani ku [monga demo](https://ztolh.github.io/zaomai-studio/).
Ikani njanji kapena sankhani chiwonetsero, sankhani mlingo, dinani Start, yerekezerani A / B ndi katundu mu mtundu mwasankha.
Kuyesedwa kwa makina (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Zofunika

Msakatuli wamakono (Chrome / Edge 120+ akulimbikitsidwa); OGG Opus kutumiza kumafuna Chromium ndi WebCodecs AudioEncoder.

## Zosonyeza

- Kutulutsa kumakhala kwakukulu kwambiri (-8 mpaka pafupifupi -4 LUFS), pamwamba pa nyimbo zoyendetsera mwachizolowezi: yambani ndi voliyumu ya dongosolo yochepa kwambiri ndipo pewani magawo a mahedifoni ataliatali.
- Audio imangolembedwa mu tabu ya kukumbukira ndipo siimaloledwa.

## Chilolezo & Zopatsidwa

Code ya polojekiti ilibe chilolezo chowonekera cha Open Source; bundled lamejs / LAME ndi LGPL-3.0 ⁇ onani THIRD_PARTY_NOTICES.md.

---

Kuti mudziwe zambiri, zithunzi ndi zolemba zonse, onani [Kuwerenga Kachichepere Kokwanira](../../../README.md)

