[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB - Browser Loudness Blaster

'n Suiwer statiese, blaaier-net harde musiek generator. Val in 'n snit, kies 'n intensiteitsvlak en lewer/uitvoer alles plaaslik uit met JavaScript DSP. Geen agterkant, geen oplaaie, geen aanmelding nie - maak net index.html oop.

## Kenmerke

- Vier eskalerende vlakke: Normaal / Super / Pro Max / Firecracker Blast, teiken -8.0 tot -3.5 LUFS
- Suiwer steekproefvlak JavaScript DSP: EQ, dryf, harde clip, tanh-versadiging, bit-crush, kompressie/beperking, BS.1770-4 luidheid en ware-piek normalisering
- Insette: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (maks. 300 MB / 10 min)
- 7 uitvoerformate (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), plus 'n 4-vlak zip-bundel en 'n 1600×1200 vergelyking PNG
- Twee ingeboude gesintetiseerde demo-snitte, A/B-vergelyking en outomatiese DSP/uitvoertoetse

## Vinnige begin

Maak `index.html` oop in Chrome / Edge 120+ of besoek die [regstreekse demo](https://ztolh.github.io/zaomai-studio/).
Gooi 'n snit in of kies 'n demonstrasie, kies 'n vlak, klik Start, vergelyk A/B en voer uit in jou gekose formaat.
Outomatiese toetse (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Vereistes

Moderne blaaier (Chrome / Edge 120+ aanbeveel); OGG Opus-uitvoer vereis Chromium met WebCodecs AudioEncoder.

## Notas

- Uitset word hard bemeester (-8 tot ongeveer -4 LUFS), ver bo normale stromende musiek: begin met stelselvolume ten minste en vermy lang koptelefoonsessies.
- Oudio word slegs in die huidige oortjie se geheue gedekodeer en nooit opgelaai nie.

## Lisensie en krediete

Projekkode het geen eksplisiete oopbronlisensie nie; gebundelde lamejs / LAME is LGPL-3.0 — sien THIRD_PARTY_NOTICES.md.

---

Vir meer besonderhede, skermkiekies en volledige dokumentasie, sien die [Volledige vereenvoudigde Chinese LEES](../../../README.md)

