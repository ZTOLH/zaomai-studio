[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB — Böngészős hangosító stúdió

Teljesen statikus, kizárólag böngészőben futó hangoszenei generátor. Húzzon be egy számot, válasszon intenzitási szintet, és minden renderelés és export helyben történik JavaScript DSP-vel. Nincs szerver, nincs feltöltés, nincs bejelentkezés — csak nyissa meg az index.html-t.

## Fő funkciók

- Négy fokozatos szint: Normal / Super / Pro Max / Tűzijáték-robbanás, cél -8,0 és -3,5 LUFS között
- Tiszta mintaszintű JavaScript DSP: EQ, drive, hard clip, tanh telítés, bit-crush, tömörítés/limiter, BS.1770-4 hangerő és true-peak normalizálás
- Bemenet: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max. 300 MB / 10 perc)
- 7 exportformátum (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), plusz 4 szintes ZIP-csomag és 1600×1200 összehasonlító PNG
- Két beépített szintetizált demoszám, A/B összehasonlítás és automatikus DSP-/exporttesztek

## Gyors indítás

Nyissa meg az `index.html` fájlt Chrome / Edge 120+ böngészőben, vagy látogassa meg az [élő demót](https://ztolh.github.io/zaomai-studio/).
Húzzon be egy számot vagy válasszon demót, válasszon szintet, kattintson a Startra, hasonlítsa össze A/B-ben és exportálja a kívánt formátumban.
Automatikus tesztek (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Rendszerkövetelmények

Modern böngésző (Chrome / Edge 120+ ajánlott); az OGG Opus export Chromiumot igényel WebCodecs AudioEncoderrel.

## Megjegyzések

- A kimenet erősen masterelt (-8 és kb. -4 LUFS), jóval hangosabb a szokásos streamingzenénél: induljon minimális rendszerhangerővel, és kerülje a hosszú fejhallgatós hallgatást.
- A hangot csak a jelenlegi lap memóriája dekódolja, és soha nem kerül feltöltésre.

## Licenc és köszönetnyilvánítás

A projektkódnak nincs kifejezett nyílt forráskódú licencese; a mellékelt lamejs / LAME LGPL-3.0 — lásd THIRD_PARTY_NOTICES.md.

---

A részletekért, képernyőképekért és műszaki megjegyzésekért lásd [Teljes kínai dokumentáció](../../../README.md)

