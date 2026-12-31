[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB — Browser Loudness Blaster

Võrdne statiline, brauseri ainus kõrvalt mängiv mängija. Sisesta trak, vali intensiivsuse taseme ja loo/eksporti kõik loodud JavaScript DSP-ga. Ei ole backendi, ei ole üleslaadimist, ei ole sisse logimist – ainult ava index.html.

## Eesmärgid

- Nelja tõusva taseme: Normaalne / Super / Pro Max / Firecracker Blast, mille eesmärk on -8,0 kuni -3,5 LUFS
- Väli kõrgustaseme JavaScript DSP: EQ, drive, kõrvalt klip, tanh satuur, bit-crush, kompressioon/limitatsioon, BS.1770-4 kõrguse ja tõene-piir normeerimine
- Sisendid: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (maks 300 MB / 10 min)
- 7 eksportivormi (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), plus 4-taseme ZIP pakkumine ja 1600×1200 võrdlus PNG
- Kaks sisendit loodud demo trakki, A/B võrdlus ja automaatne DSP/eksport test

## Kiire algus

Ava `index.html` Chrome või Edge 120+ sisu või küsige [live demo](https://ztolh.github.io/zaomai-studio/).
Laadi ühendust või vali demonstratsioon, vali taseme, vajuta Start, võrdle A/B ja eksporti valitud vormis.
Automaatne test (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Nõuded

Modern browser (Chrome / Edge 120+ soovitav); OGG Opus eksport nõuab Chromiumi WebCodecs AudioEncoderiga.

## Märkused

- Väljund on kõrvaldunud kõrval (−8 kuni umbes −4 LUFS), palju suuremad kui tavaline streamimise musik: alguseks kasuta süsteemi volmi miinimum ja vältige pikkud headphone sessioone.
- Audiokood on dekooditud ainult praegusele väljade mälu ja ei ülevalutata.

## Litsents ja krediidid

Projektikoodi pole selgitatud avatud allikas; kogutud lamejs / LAME on LGPL-3.0 — vaata THIRD_PARTY_NOTICES.md.

---

Täiendava teabe, ekraanilõpe ja täieliku dokumentaatsiooni saamiseks [Kinnakeelne lihtsustatud lugemine](../../../README.md)

