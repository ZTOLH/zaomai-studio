[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB — Browser Loudness Blaster

'n Volledig statiese, browser-alleen geluide generator. Steek 'n track in, kies 'n intensiteitvlak en verwerk/eksport alles lokaal met JavaScript DSP. Geen agens nie, geen oplaai nie, geen inlogging nie — net oop index.html.

## Kenmerke

- Vier oplopende vlakke: Normaal / Super / Pro Max / Firecracker Blast, wat -8.0 tot -3.5 LUFS doel uitmaak
- Puresample-niveau JavaScript DSP: EQ, drive, hard clip, tanh saturasie, bit-crush, kompressie/limitering, BS.1770-4 geluidsnivuaal en waarde-peak normalisering
- Ingang: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max 300 MB / 10 min)
- 7 eksportformate (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), plus 'n 4-niveauprofiel ZIP en 'n vergelykings-PNG van 1600×1200
- Twee ingeboude gesinteseerde demo-tracks, A/B vergelyking en geautomatiseerde DSP/eksporttests

## Vinnige begin

Oop `index.html` in Chrome / Edge 120+ of bezoek die [leefdemo](https://ztolh.github.io/zaomai-studio/).
Steek 'n spoor in of kies 'n demo, kies 'n vlak, klik op Start, vergelyk A/B en eksport in jou gekose vorm.
Geautomatiseerde toetse (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Vereistes

Moderne browser (Chrome / Edge 120+ aanbevolen); OGG Opus eksport vereis Chromium met WebCodecs AudioEncoder.

## Notas

- Uitvoer is versterk in 'n hoge volume (-8 tot ongeveer -4 LUFS), baie boven normale streaming musiek: begin met die stelselvolume op minimum en verminder lange hoofdtelefoon sessies.
- Audio word alleen in die huidige tab se geheue gedekodeer en word nooit opgevoer.

## Lisensie en krediete

Projektkode het geen eksplisiete openbrongeheue licensie; ingepakke lamejs / LAME is LGPL-3.0 — sien THIRD_PARTY_NOTICES.md.

---

Vir meer besonderhede, skermkiekies en volledige dokumentasie, sien die [Volledige vereenvoudigde Chinese LEES](../../../README.md)

