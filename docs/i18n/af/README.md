[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Browser hardheid Blaster

'N suiwer statiese, net-blaaier harde musiek generator. Drop in 'n spore, kies 'n intensiteit vlak en render / uitvoer alles plaaslik met JavaScript DSP. Geen agtergrond, geen uploades, geen login ⁇ net oop index.html.

## Kenmerke

- Vier verhoogde vlakke: Normale / Super / Pro Max / Vuurbrand Blast, teiken -8.0 tot -3.5 LUFS
- Pure JavaScript-DSP vir monstervlak: EQ, ry, harde clip, tanh satrasie, bit-smelter, kompressie/beperking, BS.1770-4 hardheid en ware piek normalisering
- Invoer: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (maksimum 300 MB / 10 min)
- 7 uitvoer formate (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), plus 'n 4-vlak ZIP-pakket en 'n 1600×1200 vergelyking PNG
- Twee ingeboude sintetiese demo-sporings, A/B vergelyking en outomatiese DSP/uitvoer toetse

## Vinnige begin

Maak `index.html` oop in Chrome / Edge 120+ of besoek die [live demo](https://ztolh.github.io/zaomai-studio/).
Drop in 'n baan of kies 'n demo, kies 'n vlak, klik Start, vergelyk A / B en uitvoer in die formaat wat jy gekies het.
Outomatiese toetse (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Vereistes

Moderne blaaier (Chrome / Edge 120+ aanbeveel); OGG Opus uitvoer vereis Chromium met WebCodecs AudioEncoder.

## Notas

- Die uitset word hardop (-8 tot ongeveer -4 LUFS) beheer, ver bo die normale streaming musiek: begin met 'n minimum stelselvolume en vermy lang koptelefoon sessies.
- Klank word slegs in die geheue van die huidige oortjie gedecodeer en nooit opgelaai nie.

## Lisensie en krediete

Projekkode het geen eksplisiete open source lisensie; gebundelde lamejs / LAME is LGPL-3.0 ⁇ sien THIRD_PARTY_NOTICES.md.

---

Vir meer besonderhede, skermkiekies en volledige dokumentasie, sien die [Volledige vereenvoudigde Chinese LEES](../../../README.md)

