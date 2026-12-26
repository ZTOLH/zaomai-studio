[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Blaster tal-ħoss tal-browser

Generatur tal-mużika b'ħoss qawwi purament statiku, biss għall-browser. Tniżżel track, tagħżel livell ta 'intensità, u tarranġa / esportat kollox lokalment ma JavaScript DSP. L-ebda backend, l-ebda uploads, ebda login ⁇ biss miftuħa index.html.

## Karatteristiċi

- Erba' livelli li jissaħħu: Normal / Super / Pro Max / Firecracker Blast, immirati lejn -8.0 sa -3.5 LUFS
- DSP JavaScript pur ta' livell ta' kampjun: EQ, disk, clip iebes, saturazzjoni tanh, bit-crush, kompressjoni/limitazzjoni, BS.1770-4 ħeffa għolja u normalizzazzjoni vera tal-quċċata
- Input: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max 300 MB / 10 min)
- 7 formati tal-esportazzjoni (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), flimkien ma' pakkett ta' 4 livelli ZIP u PNG ta' paragun 1600×1200
- Żewġ traċċi demo sintetizzati inkorporati, paragun A/B u testijiet awtomatiċi DSP/esportazzjoni

## Bidu malajr

Iftaħ `index.html` f'Chrome / Edge 120+ jew żur il- [demo live](https://ztolh.github.io/zaomai-studio/).
Żomm f'track jew tagħżel demo, jagħżlu livell, ikklikkja Start, qarrba A / B u esporta fil-format magħżul tiegħek.
Testi awtomatiċi (Nodu 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Rekwiżiti

Browser modern (Chrome / Edge 120+ rakkomandat); OGG Opus esportazzjoni teħtieġ Chromium ma 'WebCodecs AudioEncoder.

## Noti

- Il-ħruġ huwa mistħarrf b'ħoss qawwi (-8 sa madwar -4 LUFS), ħafna ogħla mill-mużika normali li titfirr: tibda bil-volum tas-sistema bl-inqas u tevita sessjonijiet twal ta 'smigħ.
- L- awdjo huwa dekodifikat biss fil- memorja tal- tab attwali u qatt ma tniżżel.

## Il-liċenzja u l-krediti

Il-kodiċi tal-proġett m'għandux liċenzja espliċita ta ' sors miftuħ; lamejs / LAME magħquda hija LGPL-3.0 ⁇ ara THIRD_PARTY_NOTICES.md.

---

Għal aktar dettalji, skrinshots u dokumentazzjoni sħiħa, ara l- [QREDIJA KBISA Semplifikata taċ-Ċiniż](../../../README.md)

