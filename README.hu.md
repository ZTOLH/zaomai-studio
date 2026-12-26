[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · **Magyar** · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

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

A részletekért, képernyőképekért és műszaki megjegyzésekért lásd [Teljes kínai dokumentáció](README.md)

