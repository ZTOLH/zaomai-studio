[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB — Browseluidheidsgenerator

Een volledig statische, browser-only generator voor luide muziek. Sleep een nummer binnen, kies een intensiteitsniveau en render/exporteer alles lokaal met JavaScript-DSP. Geen backend, geen uploads, geen login — open gewoon index.html.

## Belangrijkste functies

- Vier oplopende niveaus: Normaal / Super / Pro Max / Vuurwerkknaller, gericht op -8,0 tot -3,5 LUFS
- Puur sample-niveau JavaScript-DSP: EQ, drive, hard clipping, tanh-verzadiging, bit-crush, compressie/limiting, BS.1770-4-luidheid en true-peak-normalisatie
- Invoer: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max. 300 MB / 10 min)
- 7 exportformaten (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), plus een ZIP-pakket met 4 niveaus en een 1600×1200-vergelijkings-PNG
- Twee ingebouwde gesynthetiseerde demotracks, A/B-vergelijking en geautomatiseerde DSP-/exporttests

## Snel aan de slag

Open `index.html` in Chrome / Edge 120+ of ga naar de [live demo](https://ztolh.github.io/zaomai-studio/).
Sleep een nummer binnen of kies een demo, kies een niveau, klik op Start, vergelijk A/B en exporteer in het gewenste formaat.
Geautomatiseerde tests (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Systeemvereisten

Moderne browser (Chrome / Edge 120+ aanbevolen); voor OGG Opus-export is Chromium met WebCodecs AudioEncoder vereist.

## Opmerkingen

- De uitvoer is luid gemasterd (-8 tot ongeveer -4 LUFS), veel luider dan normale streamingmuziek: begin met het systeemvolume op minimaal en vermijd langdurig koptelefoongebruik.
- Audio wordt alleen in het geheugen van het huidige tabblad gedecodeerd en nooit geüpload.

## Licentie & bronvermelding

Projectcode heeft geen expliciete opensourcelicentie; de meegeleverde lamejs / LAME is LGPL-3.0 — zie THIRD_PARTY_NOTICES.md.

---

Alle details, schermafbeeldingen en technische notities vindt u in [Volledige Chinese documentatie](../../../README.md)

