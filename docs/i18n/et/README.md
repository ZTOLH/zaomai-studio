[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Brauser Loudness Blaster

Puhtalt staatiline, ainult brauseriga kõva muusikagenerator. Lase alla rida, vali intensiivsuse tase ja rendere / eksportida kõik kohalikult JavaScript DSP-ga. Ei tagumikku, ei üles laadita, ei sisselogida ⁇ lihtsalt avage index.html.

## Eesmärgid

- Nelja eskalaatorit: Normaal/Super/Pro Max/Pietrikki Plahvatus, mille eesmärk on -8,0 kuni -3,5 LUFS
- Puhas proovi tasemel JavaScript DSP: EQ, käivitus, kõvakliim, tanh küllastus, bit-crush, kompresssioon/piiramine, BS.1770-4 kõvalikkus ja tõeline tippnormaalsus
- Sisendused: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (maksimaalne 300 MB / 10 min)
- 7 ekspordiformati (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), pluss 4 tasandi ZIP-pakett ja 1600×1200 võrdlus PNG
- Kaks sisestatud sünteesitud demo-raadi, A/B võrdlus ja automatiseeritud DSP/eksportitestid

## Kiire algus

Avage `index.html` Chrome / Edge 120+ või külastage [live demo](https://ztolh.github.io/zaomai-studio/).
Lase alla tee või vali demo, vali taseme, vaata Start, võrrelda A/B ja eksportida oma valitud vormis.
Automaatsed katsed (nod 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Nõuded

Modern brauser (Chrome / Edge 120+ soovitatakse); OGG Opus eksportimine nõuab Chromiumi WebCodecs AudioEncoderiga.

## Märkused

- Tootmine on kõrgesti (-8 kuni -4 LUFS) kontrollitud, mis on kaugemal kui tavaline voolujoon: alustage süsteemi häälusega minimaalselt ja vältige pikka headphone-istungit.
- Audiod on dekodeeritud ainult praeguse tellis ja ei laadita kunagi üles.

## Litsents ja krediidid

Projekti koodil ei ole eksplisiitvat avatud lähtekoodi litsentsi; pakendatud lamejs / LAME on LGPL-3.0 ⁇ vaata THIRD_PARTY_NOTICES.md.

---

Täiendava teabe, ekraanilõpe ja täieliku dokumentaatsiooni saamiseks [Kinnakeelne lihtsustatud lugemine](../../../README.md)

