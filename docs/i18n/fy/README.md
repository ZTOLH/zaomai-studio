[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB - Browser Loudness Blaster

In suver statyske, blêder-allinne lûde muzykgenerator. Drop in spoar yn, kies in yntensiteitsnivo en render / eksportearje alles lokaal mei JavaScript DSP. Gjin backend, gjin uploads, gjin oanmelding - gewoan iepenje index.html.

## Funksjes

- Fjouwer eskalearjende nivo's: Normaal / Super / Pro Max / Firecracker Blast, rjochte op -8.0 oant -3.5 LUFS
- Pure sample-nivo JavaScript DSP: EQ, drive, hurde klip, tanh saturation, bit-crush, kompresje / beheine, BS.1770-4 lûdens en wiere-peak normalisaasje
- Ynputen: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max 300 MB / 10 min)
- 7 eksportformaten (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), plus in 4-nivo ZIP-bundel en in 1600 × 1200 fergeliking PNG
- Twa ynboude synthesized demo-tracks, A/B-fergeliking en automatisearre DSP/eksporttests

## Snelstart

Iepenje `index.html` yn Chrome / Edge 120+ of besykje de [live demo] (https://ztolh.github.io/zaomai-studio/).
Drop in spoar yn of kies in demo, kies in nivo, klikje op Start, fergelykje A/B en eksportearje yn jo keazen formaat.
Automatisearre tests (knooppunt 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Fersiken

Moderne browser (Chrome / Edge 120+ oanrikkemandearre); OGG Opus-eksport fereasket Chromium mei WebCodecs AudioEncoder.

## Notysje

- Utfier wurdt lûd behearske (-8 oant sawat -4 LUFS), fier boppe normale streamende muzyk: begjin mei systeemvolumint op minimum en foarkom lange koptelefoansesjes.
- Audio wurdt allinich dekodearre yn it ûnthâld fan 'e hjoeddeistige ljepper en wurdt nea upload.

## Lisinsje en tankbewiis

Projektkoade hat gjin eksplisite iepen boarne lisinsje; bondele lamejs / LAME is LGPL-3.0 - sjoch THIRD_PARTY_NOTICES.md.

---

Foar mear details, skermfoljekopyen en folsleine dokumintaasje sjoch de [Folslein ienfâldich Sjineesk READMEName](../../../README.md)

