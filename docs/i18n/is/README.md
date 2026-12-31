[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB — Browser Loudness Blaster

Einn hlutur stilla, bara á netfólk, hægri musíkagreining. Sláðu inn einn spilun, velja nivå, og reikna/úthluta allt lokállega með JavaScript DSP. Engin bakend, engin upplýsingar, engin innskýring – bara opna index.html.

## Líkleikar

- Fjóra hægri nivá: Normal / Super / Pro Max / Firecracker Blast, sem ákveða -8.0 til -3.5 LUFS
- Hægt að nota eftir stærð, JavaScript DSP: EQ, drive, hard clip, tanh saturation, bit-crush, kompression/limiting, BS.1770-4 hættustyrk og reikning af sviði
- Inntak: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (mála 300 MB / 10 min)
- 7 úthlutaformátt (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), samt 4-niv á ZIP og 1600×1200 samband PNG
- Tvær byggðar demo spilun, A/B samband og automatík DSP/úthluta testir

## Hraða byrjun

Opna `index.html` í Chrome eða Edge 120+ eða búa til [live demo](https://ztolh.github.io/zaomai-studio/).
Sláðu inn greiðslu eða veldu dæmi, velja nivø, klikka á Start, sýna A/B og útfæra í vald formátt.
Automatík tölva (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Þörf

Nýtt gæslu (Chrome / Edge 120+ reiknað); útsetning með OGG Opus þarf Chromium með WebCodecs AudioEncoder.

## Viðskiptablaði

- Uppfærsla er í hægri stíð (-8 til um -4 LUFS), langt hærra en normál streama musíka: börn við system volume á minni og undirhverfa langar hljóða á hljóða.
- Hljóð er dekkað einungis í gæslu á kynningu og verður alveg ekki sendur.

## Leyfingar og lán

Kóði projekts hefur ekki kláðaða open-source lís; bundin lamejs / LAME er LGPL-3.0 — séð THIRD_PARTY_NOTICES.md.

---

Til að fá nánari upplýsingar, skjáskot og fullri heimildir sjá [Fullur einfaldur kínverski README](../../../README.md)

