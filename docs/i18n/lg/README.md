[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Browser Loudness Blaster

Enkola ey'okufuula ennyimba ez'amaanyi, eya browser yokka. Ggyayo ennyimba, gulawo omutindo gwa maanyi, era ggyayo buli kimu mu kifo ky'ekifo nga bakozesa JavaScript DSP. Tewali bbanga, tewali kukyusa, tewali kuyingira ⁇ yagezese index.html.

## Ebintu

- Ensonga nnya ez'okweyongera: Normal / Super / Pro Max / Firecracker Blast, nga zigenda ku -8.0 okutuuka ku -3.5 LUFS
- DSP ya JavaScript ey'omutindo gwa samples: EQ, drive, hard clip, tanh saturation, bit-crush, compression/limiting, BS.1770-4 loudness and true-peak normalization
- Ennyingiza: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max 300 MB / 10 min)
- 7 ebitundu eby'okuguza (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), wamu n'ekikopo kya ZIP eky'omutindo 4 ne PNG ey'okufaananya 1600×1200
- Enkola y'okuteekawo ebitundu bibiri, enjawulo ya A/B n'ebikemo bya DSP/okutumya ebikozesebwa mu ngeri ey'obwesimbu

## Okutandika Amangu

Ggula `index.html` mu Chrome / Edge 120+ oba genda ku [demo live](https://ztolh.github.io/zaomai-studio/).
Tandikawo ekitundu oba olonde ekifaananyi, kolawo omutindo, kolera ku Start, geraageranya A/B n'otunda mu ngeri gy'oyagala.
Ebigezo eby'obwesimbu (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Ebisaanyizo

Browser ey'omulembe (Chrome / Edge 120+ ekiragiddwa); OGG Opus export yeetaaga Chromium ne WebCodecs AudioEncoder.

## Ebimu ku byo

- Okutandika okufuluma kuyinza okuba nga kwogera waggulu ennyo (-8 okutuuka -4 LUFS), okusinga ennyimba ezisanze: fuba okutandika n'obuzito bw'ensimbi obutonotono era weewale emboozi z'okuwulira.
- Audio ekikoleddwa mu ndowooza ya tab eno kyokka era terikuzibwa.

## License & Credits

Obukodyo bwa pulojekiti tebulina layisensi ya Open Source; lamejs / LAME ekikwatiddwa ye LGPL-3.0 ⁇ laba THIRD_PARTY_NOTICES.md.

---

Okumanya ebisingawo, ebifaananyi by'ekizikiza n'ebitabo byonna, laba [ENKULU EY'OBUCHINJA Obwanguyiddwa](../../../README.md)

