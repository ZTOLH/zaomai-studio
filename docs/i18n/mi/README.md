[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Browser Ruruhi Blaster

He pūkaha puoro pūtirotiro- anake, he pūkaha pūakahu. Whakakōnae i te ara, tīpakohia he taumata kaha, me te whakaputa / kaweake i nga mea katoa ki te rohe ki JavaScript DSP. Kaore he backend, kahore uploads, kahore takiuru ⁇ whakatuwhera noa index.html.

## Ngā āhuatanga

- E wha nga taumata e piki haere ana: Normal / Super / Pro Max / Firecracker Blast, te whaainga -8.0 ki -3.5 LUFS
- DSP JavaScript taumata tauira Pure: EQ, puku, clip pakeke, tanh saturation, bit-crush, compression/limitation, BS.1770-4 nui me te pono-maki normalisation
- Nga putanga: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (nui rawa atu i te 300 MB / 10 min)
- 7 hōputu kaweake (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), me te 4 taumata kōpaki ZIP me te 1600×1200 whakataurite PNG
- E rua ngā rārangi demo tāpiri, whakataurite A/B me te whakamātautau DSP / kaweake aunoa

## Te Tīmata Tere

Whakatūwhera `index.html` i roto i Chrome / Edge 120+ ranei toro ki te [tōtai demo ora](https://ztolh.github.io/zaomai-studio/).
Whakahokia i roto i te ara, tīpakohia he demo ranei, whiriwhiri i te taumata, pāwhiri Tīmata, whakataurite A / B me kaweake i roto i to koutou hōputu whiriwhiri.
Whakamātautau aunoa (Kōpeke 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Ngā whakaritenga

Ko te pūtirotiro hou (Chrome / Edge 120+ e taunakitia ana); ko te kaweake OGG Opus e hiahiatia ana a Chromium me te WebCodecs AudioEncoder.

## Ngā mōhiohio

- Ko te putanga e tino nui (-8 ki -4 LUFS), i runga ake i te waiata rere noa: tīmata ki te rōrahi pūnaha iti rawa, me te karo i ngā hui taringa roa.
- Ko te oro anake e decoded i roto i te mahara o te ripa o nāianei, a kahore i whakairihia.

## Raihana & Ngā Kaupapa

Kaore he raihana puna tuwhera o te kaupapa; ko nga lamejs / LAME i kohikohia he LGPL-3.0 ⁇ tirohia THIRD_PARTY_NOTICES.md.

---

Mō ētahi atu taipitopito, pikitia me te tuhinga katoa, tirohia te [TE Pānui Kīngari Whakapaipai](../../../README.md)

