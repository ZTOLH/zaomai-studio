[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB — Browser Loudness Blaster

Generator tal-musika b’ħajt bil-karatteristika, bil-ħajt tal-browżer. Jikbru il-karatteristika, jippreżenta il-ħajt, u jkunu l-ħajt lokal bil-DSP tal-JavaScrip. Għal kien ġewwa, għal kien upload, għal kien login — jkunu jkunu jkunu jkunu jkunu index.html.

## Karatteristiċi

- Qiegħa tal-ħajt: Normal / Super / Pro Max / Firecracker Blast, li jkunu b’-8.0 f’-3.5 LUFS
- DSP tal-JavaScrip bil-karatteristika tal-mużik: EQ, drive, hard clip, tanh saturation, bit-crush, compression/limiting, BS.1770-4 loudness u normalization tal-ħajt tal-ħajt
- Input: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max 300 MB / 10 min)
- 7 format tal-eksport (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), plus bundle ZIP bil-karatteristika tal-ħajt u PNG tal-karatteristika 1600×1200
- Dużi karatteristika tal-musika tal-karatteristika, A/B comparison u testi tal-DSP/eksport automatizzati

## Bidu malajr

Open `index.html` fil-Chrome / Edge 120+ jew ikkun il-karatter [live demo](https://ztolh.github.io/zaomai-studio/).
Jekk jekk il-karatter jew ikkun il-demo, selezzjoni il-levell, klick Start, kompara A/B u eksporta fil-format li tajjeb.
Test automatizzati (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Rekwiżiti

Browser modern (Chrome / Edge 120+ imħabba); eksport OGG Opus jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu jkunu

## Noti

- Il-karatteristika tal-istar ta’ output hija ġewwa (−8 f’kun 4 LUFS), ġewwa il-musika normali tal-istar: jkunu l-istar tal-sistema f’kumminu u jkunu ħajt il-karatteristika tal-istar tal-istar tal-karatteristika tal-istar tal-karatteristika tal-istar tal-karatteristika tal-istar tal-karatteristika tal-istar tal-karatteristika tal-istar tal-karatteristika tal-istar tal-karatteristika tal-istar tal-karatteristika tal-istar tal-karatteristika tal-istar tal-karatteristika tal-istar tal-karatteristika tal-istar tal-karatteristika tal-istar tal-karatteristika tal-istar tal-karatteristika tal-istar tal-karatteristika tal-istar tal-karatteristika tal-istar tal-karatteristika tal-istar tal-karatteristika tal-istar tal-karatteristika tal-istar tal-karatteristika tal-istar tal-karatteristika tal-istar tal-karatteristika tal-istar tal-karatteristika tal-istar tal-karatteristika tal-istar tal-karatteristika tal-istar tal-karatteristika tal-istar tal-karatteristika tal-istar tal-karatteristika tal-istar tal-karatteristika tal-istar tal-karatteristika tal-istar tal-karatteristika tal-istar tal-karatteristika tal-istar tal-karatteristika tal-istar tal-karatteristika tal-istar tal-karatteristika tal-istar tal-karatteristika tal-istar tal-karatteristika tal-istar tal-karatteristika tal-istar tal-karatteristika tal-istar tal-karatteristika tal-istar tal-karatteristika tal-istar tal-karatteristika tal-istar tal-karatteristika
- Il-karatteri tal-audio jikbru fil-memorja tal-karba aktar u jikbru m’kunu.

## Il-liċenzja u l-krediti

Il-kod tal-projett jikbru l-licenza tal-opensource; il-lamejs / LAME li jkunu f’kum il-licenza LGPL-3.0 — jikbru THIRDPARTY_NOTICES.md.

---

Għal aktar dettalji, skrinshots u dokumentazzjoni sħiħa, ara l- [QREDIJA KBISA Semplifikata taċ-Ċiniż](../../../README.md)

