[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Brauseri kõlarõhk Blaster

Puhtalt staatiline, ainult brauseri jaoks kõva muusika generaator. Lase trikk sisse, vali intensiivsuse tase ja viska/ekspordi kõik kohalikult JavaScript DSP-ga. Ei backendi, ei üleslaadinguid, ei sisselogimist ⁇ lihtsalt avage index.html.

## Eesmärgid

- Nelja tõusu taset: Normaalne / Super / Pro Max / Firecracker plahvatus, sihtimine -8.0 kuni -3.5 LUFS
- Puhas proovi tasandi JavaScript DSP: EQ, kõvaketas, tanh küllastumine, bit-murdmine, kompressioon / piiramine, BS.1770-4 valjuus ja tõeline tipp normaliseerimine
- Sissepääs: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (maksimaalselt 300 MB / 10 min)
- 7 ekspordifomati (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), pluss 4-tasemel ZIP-pakett ja 1600 × 1200 võrdlus PNG
- Kaks sisseehitatud sünteesitud demo raadiot, A/B võrdlus ja automatiseeritud DSP/eksporti katsed

## Kiire algus

Avage `index.html` Chrome'is / Edge 120+-s või külastage [live demo] ((https://ztolh.github.io/zaomai-studio/).
Võtke välja lugu või demo, valige tase, klõpsake alustada, võrdle A/B ja ekspordi oma valitud formaadis.
Automaatsed katsed (noodi 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Nõuded

Kaasaegne brauser (soovitatav Chrome / Edge 120+); OGG Opus eksportimiseks on vajalik Chromium koos WebCodecs AudioEncoder'iga.

## Märkused

- Väljalaskmine on masteeritud valjusti (-8 kuni umbes -4 LUFS), mis on palju kõrgem kui tavaline muusika voogesitamine: alustage süsteemi helitugevuse minimaalsega ja vältige pikki peaklappide istungeid.
- Audio on dekodeeritud ainult praeguse tabi mälus ja kunagi üles laaditud.

## Litsents ja krediidid

Projekti koodil ei ole selgesõnaliselt avatud lähtekoodi litsentsi; pakitud lamejs / LAME on LGPL-3.0 ⁇ vt THIRD_PARTY_NOTICES.md.

---

Täiendava teabe, ekraanilõpe ja täieliku dokumentaatsiooni saamiseks [Kinnakeelne lihtsustatud lugemine](../../../README.md)

