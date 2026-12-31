[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Browser Loudness Blaster

Ġeneratur tal-mużika qawwija purament statiku, għall-brawżer biss. Daħħal track, agħżel livell ta 'intensità, u renderja / esporta kollox lokalment b'DSP JavaScript. L-ebda backend, l-ebda uploads, l- ebda login ⁇ sempliċement ftuħ index.html.

## Karatteristiċi

- Erba 'livelli li jiżdiedu: Normal / Super / Pro Max / Firecracker Blast, jimmiraw għal -8.0 sa -3.5 LUFS
- DSP JavaScript pur ta' livell ta' kampjun: EQ, drive, hard clip, saturazzjoni tanh, bit-crush, kompressjoni/limitazzjoni, loudness BS.1770-4 u normalizzazzjoni tal-quċċata vera
- Inputs: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (massimu 300 MB / 10 min)
- 7 formati ta' esportazzjoni (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), flimkien ma' pakkett ZIP b'4 livelli u tqabbil tal-PNG ta' 1600 × 1200
- Żewġ binarji ta' dimostrazzjoni sintetizzati inkorporati, paragun A/B u testijiet awtomatiċi DSP/esportazzjoni

## Bidu malajr

Iftaħ `index.html` f'Chrome / Edge 120+ jew żur il- [demo live] ((https://ztolh.github.io/zaomai-studio/).
Iddisponi f'track jew agħżel demo, agħżel livell, ikklikkja Start, iqabbel A / B u esporta fil-format magħżul tiegħek.
Testijiet awtomatizzati (Nodu 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Rekwiżiti

Browser modern (Chrome / Edge 120+ rakkomandat); L-esportazzjoni ta 'OGG Opus teħtieġ Chromium b'WebCodecs AudioEncoder.

## Noti

- L-output huwa mmasterjat b'ħoss qawwi (-8 sa madwar -4 LUFS), ferm ogħla mill-mużika streaming normali: ibda bil-volum tas-sistema fil-minimu u evita sessjonijiet twal tal-headphone.
- L-awdjo huwa dekodjat biss fil-memorja tat-tab kurrenti u qatt ma jitgħabba.

## Il-liċenzja u l-krediti

Il-kodiċi tal-proġett m'għandux liċenzja espliċita b'sors miftuħ; lamejs / LAME magħqudin huwa LGPL-3.0 ⁇ ara THIRD_PARTY_NOTICES.md.

---

Għal aktar dettalji, skrinshots u dokumentazzjoni sħiħa, ara l- [QREDIJA KBISA Semplifikata taċ-Ċiniż](../../../README.md)

