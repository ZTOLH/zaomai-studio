[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB - Browser Loudness Blaster

Generatorek muzîka bi deng a bi tenê statîk, tenê gerok-ê. Di rêgezê de davêjin, astek tundûtûjiyê hilbijêrin, û her tiştî bi JavaScript DSP-ê re li herêmê pêşkêşî/îxrac bikin. Bê paşverû, bê barkirin, bê têketin - tenê index.html veke.

## Taybetî

- Çar astên zêdebûnê: Normal / Super / Pro Max / Firecracker Blast, armanc -8.0 to -3.5 LUFS
- DSP-ya JavaScript ya asta nimûneyê ya paqij: EQ, drive, hard clip, tanh saturation, bit-crush, compression / limiting, BS.1770-4 loudness and true-peak normalization
- Inputs: MP3, WAV, FLAC, OGG / OGA, M4A, AAC, Opus, AIFF / AIF, WebM (max 300 MB / 10 min)
- 7 formatên derhanînê (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), herweha paketa ZIP a 4 asta û 1600 × 1200 berhevdana PNG
- Du built-in tracks demo synthesized, A / B berhevdana û testên DSP / export automated

## Destpêkirina Zû

`index.html` di Chrome / Edge 120+ de vekin an jî [live demo] ((https://ztolh.github.io/zaomai-studio/) ziyaret bikin.
Drop li track an hilbijêre demo, pick a asta, click Start, berhevdana A / B û derhanîna di format te hilbijartin.
Testên otomatîk (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Pêdiviyên

Browser Modern (Chrome / Edge 120+ pêşniyar); OGG Opus export pêdivî bi Chromium bi WebCodecs AudioEncoder.

## Notên

- Output bi dengê bilind (-8 ji bo li ser -4 LUFS) mastered, gelekî li jor normal streaming music: dest bi volume sîstema di minimum û dûr rûniştinên headphone dirêj.
- Audio bi tenê li bîra tab niha de decoded û qet barkirin.

## License & Credits

Kodê projeyê lîsansek çavkaniya vekirî ya zelal nîne; lamejs / LAME LGPL-3.0 e bibînin THIRD_PARTY_NOTICES.md.

---

Ji bo hûrgilîyên bêhtir, screenshots û belgeyên temam, li ser [README Çînî ya Bi Serûbî](../../../README.md)

