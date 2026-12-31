[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB - Blaster Loudness Browser

Mpamorona mozika mafy orina tsy misy afa-tsy amin'ny navigateur ihany. Midira ao amin'ny lalana iray, mifidiana ny haavon'ny hamafin'ny, ary avereno / manondrana ny zava-drehetra eo an-toerana miaraka amin'ny JavaScript DSP. Tsy misy backend, tsy misy fampidinana, tsy misy fidirana — sokafy fotsiny ny index.html.

## Endri-javatra

- Ambaratonga efatra miakatra: Normal / Super / Pro Max / Firecracker Blast, mikendry ny -8.0 ka hatramin'ny -3.5 LUFS
- DSP JavaScript amin'ny ambaratonga santionany madio: EQ, kapila, clip mafy, tanh saturation, bit-crush, famatrarana / famerana, BS.1770-4 haavon'ny feo sy ny normalisation marina
- Fidirana: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (tsy mihoatra ny 300 MB / 10 minitra)
- 7 endrika fanondranana (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), miampy fonosana ZIP misy ambaratonga 4 sy fampitahana 1600 × 1200 PNG
- Roa naorina-in synthesized fihetsiketsehana lalana, A / B fampitahana sy mandeha ho azy DSP / fanondranana fitsapana

## Manomboka haingana

Sokafy ny `index.html` ao amin'ny Chrome / Edge 120+ na tsidiho ny [live demo] ((https://ztolh.github.io/zaomai-studio/).
Alefaso ny hira iray na misafidiana demo, mifidiana ambaratonga, tsindrio Start, ampitahao A/B ary alefaso amin'ny endrika nofidinao.
Fitsapana mandeha ho azy (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Fepetra takiana

Ny navigateur maoderina (Chrome / Edge 120+ no atolotra); ny fanondranana OGG Opus dia mitaky Chromium miaraka amin'ny WebCodecs AudioEncoder.

## Fanamarihana

- Mahery ny feo (-8 ka hatramin'ny -4 LUFS eo ho eo), mihoatra lavitra noho ny mozika mahazatra: atombohy amin'ny haavon'ny rafitra farafahakeliny ary ialàna amin'ny fotoam-pivoriana headphone lava.
- Ny raki-peo dia voafafa ao amin'ny fahatsiarovana ny tabilao ankehitriny ihany ary tsy ampidirina mihitsy.

## Fahazoan-dàlana sy trosa

Ny fehezan-dalàna momba ny tetikasa dia tsy manana fahazoan-dàlana mivelatra mazava; lamejs / LAME dia LGPL-3.0 — jereo THIRD_PARTY_NOTICES.md.

---

Raha mila tsipiriany bebe kokoa, sary sy antontan-taratasy feno dia jereo ny [Famakiana feno amin'ny teny sinoa tsotra](../../../README.md)

