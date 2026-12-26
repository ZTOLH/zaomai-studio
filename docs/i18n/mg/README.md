[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Blaster amin'ny feo avo

Fitaovana mozika mahery vaika tsy miova, amin'ny browser ihany. Ampidiro ny lalana iray, safidio ny haavon'ny hamafisana ary avereno / aondrana eo an-toerana ny zava-drehetra miaraka amin'ny JavaScript DSP. Tsy misy backend, tsy misy fampidinana, tsy misy fidirana ⁇ misokatra fotsiny index.html.

## Endri-javatra

- Ambaratonga efatra miakatra: Normal / Super / Pro Max / Firecracker Blast, mikendry -8.0 ka hatramin'ny -3.5 LUFS
- DSP JavaScript madio amin'ny ambaratonga santionany: EQ, fiara, clip mafy, saturation tanh, bit-crush, famatrarana / fetra, BS.1770-4 avo lenta sy ny tena fanamboarana ny tampon'isa
- Fampidirana: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (fahatratra 300 MB / 10 min)
- Fomba fanondranana 7 (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), miampy fonosana ZIP 4 ambaratonga sy fampitahana PNG 1600 × 1200
- Fitsapana demo roa natambatra, fampitahana A / B ary fitsapana DSP / fanondranana mandeha ho azy

## Manomboka haingana

Sokafy ny `index.html` ao amin'ny Chrome / Edge 120+ na tsidiho ny [demo mivantana](https://ztolh.github.io/zaomai-studio/).
Alefaso ny lalana na mifidy demo, misafidy ny ambaratonga, tsindrio Start, ampitahao A / B ary aondrana amin'ny endrika nofidinao.
Fitsapana mandeha ho azy (Fanondro 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Fepetra takiana

Mpitety tranonkala maoderina (anoroana ny Chrome / Edge 120+); Ny fanondranana OGG Opus dia mitaky Chromium miaraka amin'ny WebCodecs AudioEncoder.

## Fanamarihana

- Ny vokatra dia voafehin'ny feo avo (-8 ka hatramin'ny -4 LUFS), mihoatra lavitra noho ny mozika mahazatra: manomboka amin'ny habetsahan'ny rafitra kely indrindra ary misoroka fivoriana headphone lava.
- Ny feo dia tsy voahidy afa-tsy ao amin'ny fitadidiana ny tabilao ankehitriny ary tsy ampidirina mihitsy.

## Fahazoan-dàlana sy trosa

Tsy manana fahazoan-dàlana misokatra mazava ny kaody tetikasa; LGPL-3.0 ⁇ ny lamejs / LAME mifamatotra ⁇ jereo THIRD_PARTY_NOTICES.md.

---

Raha mila tsipiriany bebe kokoa, sary sy antontan-taratasy feno dia jereo ny [Famakiana feno amin'ny teny sinoa tsotra](../../../README.md)

