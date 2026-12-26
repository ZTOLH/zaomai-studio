[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Blaster Llyf Browsers

Generydd cerddoriaeth uchel yn unig ar-lein, ffitio mewn trac, dewis lefel o intensrwydd, a darganfod / allforio popeth yn lleol gyda JavaScript DSP. Dim cefndir, dim llwytho i fyny, dim login ⁇ agor index.html yn unig.

## Mae'r nodweddion

- Pedwar lefel esglataeth: Normal / Super / Pro Max / Firecracker Blast, gan baratoi -8.0 i -3.5 LUFS
- DSP JavaScript lefel samplau pur: EQ, gyrru, clip caled, cyfyngiad tanh, bit-crush, cwympo/gyfyngu, BS.1770-4 uchelder a thorri prawf
- Ychwanegwch y wybodaeth am y ffeiliau a'r data sydd wedi'u defnyddio i'w ddefnyddio.
- 7 fformatau allforio (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), ynghyd â bwnc 4 lefel o ZIP a PNG cymharu 1600 × 1200
- Dwy trac demo synthetig wedi'i grynho, cymharu A/B a profiadau DSP/seifro awtomatig

## Dechreuad cyflym

Agor `index.html` yn Chrome / Edge 120+ neu ymweld â'r [demos byw](https://ztolh.github.io/zaomai-studio/).
Rhowch mewn trac neu ddewis demo, dewis lefel, cliciwch Dechreuad, cymharu A / B a allforio yn y fformat rydych chi wedi'i ddewis.
Testau awtomatig (Nod 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Gofynion

Browswr modern (Crom / Edge 120 + argymhellir); mae allforio OGG Opus angen Chromium gyda WebCodecs AudioEncoder.

## Nodynnau

- Mae'r output yn cael ei benodol â llais (-8 i tua -4 LUFS), llawer uwch na cerddoriaeth straen arferol: cychwyn gyda llwch system o leiaf a osgoi sesiynau gwydriau gwydr.
- Mae sain yn cael ei ddisgwyl yn y cof ar-lein yn unig ac ni chaiff ei lawrlwytho erioed.

## Cyfarwydded & Credyd

Nid oes gan cod y prosiect unrhyw reisiwn ffynhonnell agored explicit; mae lamejs / LAME yn bwnc yn LGPL-3.0 ⁇ gweler THIRD_PARTY_NOTICES.md.

---

Am fwy o fanylion, lluniau sgrin a chyfrifydrwydd llawn, gweler y [Ystyr geiriau:](../../../README.md)

