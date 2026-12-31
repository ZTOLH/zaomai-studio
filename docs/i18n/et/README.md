[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB – brauseri helitugevuse lõhkeseade

Puhtalt staatiline, ainult brauseris töötav valju muusika generaator. Lisage rada, valige intensiivsuse tase ja renderdage/eksportige kõik kohapeal JavaScripti DSP abil. Ei mingit taustaprogrammi, üleslaadimisi ega sisselogimist – lihtsalt avage index.html.

## Eesmärgid

- Neli suurenevat taset: tavaline / Super / Pro Max / Firecracker Blast, sihitud -8,0 kuni -3,5 LUFS
- Puhas proovitaseme JavaScripti DSP: ekvalaiser, draiv, kõva klipp, tanh küllastus, bitipurustus, tihendus/piiramine, BS.1770-4 helitugevus ja tõelise tipptaseme normaliseerimine
- Sisendid: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max 300 MB / 10 min)
- 7 ekspordivormingut (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), lisaks 4-tasemeline ZIP-pakett ja 1600 × 1200 võrdlus-PNG
- Kaks sisseehitatud sünteesitud demorada, A/B võrdlus ja automatiseeritud DSP/ekspordi testid

## Kiire algus

Avage `index.html` Chrome'is / Edge 120+ või külastage [reaalajas demo](https://ztolh.github.io/zaomai-studio/).
Lükake lugu või valige demo, valige tase, klõpsake nuppu Start, võrrelge A/B-d ja eksportige valitud vormingus.
Automaattestid (sõlm 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Nõuded

Moodne brauser (soovitatav Chrome / Edge 120+); OGG Opuse eksportimiseks on vaja Chromiumi koos WebCodecs AudioEncoderiga.

## Märkused

- Väljundit hallatakse valjult (-8 kuni -4 LUFS), mis on tunduvalt kõrgem kui tavaline muusika voogesitus: alustage süsteemi minimaalse helitugevusega ja vältige pikki kõrvaklappide seansse.
- Heli dekodeeritakse ainult praeguse vahekaardi mälus ja seda ei laadita kunagi üles.

## Litsents ja krediidid

Projekti koodil puudub selgesõnaline avatud lähtekoodiga litsents; komplekteeritud lamejs / LAME on LGPL-3.0 — vt THIRD_PARTY_NOTICES.md.

---

Täiendava teabe, ekraanilõpe ja täieliku dokumentaatsiooni saamiseks [Kinnakeelne lihtsustatud lugemine](../../../README.md)

