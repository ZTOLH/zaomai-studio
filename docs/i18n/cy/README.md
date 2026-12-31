[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Blaster Loudness Browser

Mae'n gynhyrchydd cerddoriaeth uchel statig, porwr yn unig. Rhowch mewn trac, dewiswch lefel dwysedd, a rendro / allforio popeth yn lleol gyda DSP JavaScript. Dim cefndir, dim llwytho i fyny, dim mewngofnodi ⁇ dim ond agor index.html.

## Mae'r nodweddion

- Pedair lefel sy'n cynyddu: Normal / Super / Pro Max / Firecracker Blast, gan dargedu -8.0 i -3.5 LUFS
- DSP JavaScript lefel sampl pur: EQ, gyrru, clip caled, tanh saturation, bit-crush, cywasgu/cyfyngu, BS.1770-4 llais a normaleiddio true-peak
- Ystyriadau: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (hyd at 300 MB / 10 munud)
- 7 fformat allforio (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), yn ogystal â bundel ZIP 4 lefel a 1600 × 1200 cymharu PNG
- Dau drac demo synthetig wedi'u hadeiladu, cymhariaeth A / B a phrofiadau DSP / allforio awtomatig

## Dechreuad cyflym

Agor `index.html` yn Chrome / Edge 120+ neu ewch i'r [demo byw] ((https://ztolh.github.io/zaomai-studio/).
Gollwng mewn trac neu ddewis demo, dewis lefel, cliciwch Dechrau, cymharu A / B ac allforio yn eich fformat a ddewiswyd.
Profiadau awtomataidd (Nod 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Gofynion

Mae porwr modern (Chrome / Edge 120+ yn cael ei argymell); mae'n ofynnol i allforio OGG Opus Chromium gyda WebCodecs AudioEncoder.

## Nodynnau

- Mae'r allbwn yn cael ei meistroli'n uchel (-8 i tua -4 LUFS), yn llawer uwch na cherddoriaeth ffrydio arferol: cychwyn gyda llawr y system ar y lleiafrif ac osgoi sesiynau headphone hir.
- Mae sain yn cael ei ddad-godi dim ond mewn cof y tab cyfredol ac nid yw'n cael ei uwchlwytho byth.

## Cyfarwydded & Credyd

Nid oes gan cod y prosiect drwydded ffynhonnell agored amlwg; mae lamejs / LAME wedi'i gwasgu yn LGPL-3.0 ⁇ gweler THIRD_PARTY_NOTICES.md.

---

Am fwy o fanylion, lluniau sgrin a chyfrifydrwydd llawn, gweler y [Ystyr geiriau:](../../../README.md)

