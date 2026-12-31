[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# LAB ZAOMAI — Blaster Cryfder Porwr

Cynhyrchydd cerddoriaeth swnllyd pur statig, porwr yn unig. Galwch heibio trac, dewiswch lefel dwyster, a rendr / allforio popeth yn lleol gyda JavaScript DSP. Dim backend, dim uwchlwythiadau, dim mewngofnodi - dim ond agor index.html.

## Mae'r nodweddion

- Pedair lefel gynyddol: Normal / Super / Pro Max / Firecracker Blast, gan dargedu -8.0 i -3.5 LUFS
- JavaScript lefel sampl pur DSP: EQ, gyriant, clip caled, dirlawnder tanh, maluriad did, cywasgu/cyfyngu, cryfder BS.1770-4 a normaleiddio brig gwirioneddol
- Mewnbynnau: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (uchafswm 300 MB / 10 mun)
- 7 fformat allforio (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), ynghyd â bwndel ZIP 4 lefel a PNG cymhariaeth 1600 × 1200
- Dau drac demo integredig wedi'u syntheseiddio, cymhariaeth A/B a phrofion DSP/allforio awtomataidd

## Dechreuad cyflym

Agorwch `index.html` yn Chrome / Edge 120+ neu ewch i'r [demo byw] (https://ztolh.github.io/zaomai-studio/).
Galwch heibio trac neu ddewis demo, dewis lefel, cliciwch Start, cymharu A/B ac allforio yn eich dewis fformat.
Profion awtomataidd (Nodyn 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Gofynion

Porwr modern (argymhellir Chrome / Edge 120+); Mae allforio OGG Opus angen Chromium gyda WebCodecs AudioEncoder.

## Nodynnau

- Mae'r allbwn wedi'i feistroli'n uchel (-8 i tua -4 LUFS), ymhell uwchlaw cerddoriaeth ffrydio arferol: dechreuwch gyda chyfaint y system o leiaf ac osgoi sesiynau clustffon hir.
- Mae sain yn cael ei ddadgodio yng nghof y tab cyfredol yn unig ac nid yw byth yn cael ei uwchlwytho.

## Cyfarwydded & Credyd

Nid oes gan god y prosiect drwydded ffynhonnell agored benodol; lamejs bwndelu / LAME yw LGPL-3.0 — gweler THIRD_PARTY_NOTICES.md.

---

Am fwy o fanylion, lluniau sgrin a chyfrifydrwydd llawn, gweler y [Ystyr geiriau:](../../../README.md)

