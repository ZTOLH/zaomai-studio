[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB — Browser Loudness Blaster

Ġeneratur tal-mużika għolja purament statiku, biss għall-brawżer. Waqqa 'binarju, agħżel livell ta' intensità, u rrendi/esporta kollox lokalment b'JavaScript DSP. L-ebda backend, l-ebda uploads, l-ebda login — iftaħ biss index.html.

## Karatteristiċi

- Erba' livelli li qed jiżdiedu: Normali / Super / Pro Max / Firecracker Blast, immirati minn -8.0 sa -3.5 LUFS
- DSP ta' JavaScript pur fil-livell tal-kampjun: EQ, drive, klipp iebes, saturazzjoni tanh, bit-tgħaffiġ, kompressjoni/limitazzjoni, loudness BS.1770-4 u normalizzazzjoni true-peak
- Inputs: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (massimu 300 MB / 10 min)
- 7 formati ta' esportazzjoni (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), flimkien ma' pakkett ZIP ta' 4 livelli u PNG paragun ta' 1600×1200
- Żewġ binarji demo sintetizzati integrati, paragun A/B u testijiet awtomatizzati DSP/esportazzjoni

## Bidu malajr

Iftaħ `index.html` fi Chrome / Edge 120+ jew żur id-[demo live](https://ztolh.github.io/zaomai-studio/).
Waqqa 'binarju jew agħżel demo, agħżel livell, ikklikkja Ibda, qabbel A/B u esporta fil-format magħżul tiegħek.
Testijiet awtomatizzati (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Rekwiżiti

Brawżer modern (Chrome / Edge 120+ rakkomandat); L-esportazzjoni OGG Opus teħtieġ Chromium ma WebCodecs AudioEncoder.

## Noti

- L-output huwa mhaddma qawwi (-8 sa madwar -4 LUFS), ferm 'il fuq normali tal-mużika streaming: ibda bil-volum tas-sistema fil-minimu u evita sessjonijiet twal tal-headphones.
- L-awdjo huwa dekodifikat biss fil-memorja tat-tab kurrenti u qatt ma jittella'.

## Il-liċenzja u l-krediti

Il-kodiċi tal-proġett m'għandu l-ebda liċenzja espliċita ta' sors miftuħ; lamejs bundled / LAME huwa LGPL-3.0 — ara THIRD_PARTY_NOTICES.md.

---

Għal aktar dettalji, skrinshots u dokumentazzjoni sħiħa, ara l- [QREDIJA KBISA Semplifikata taċ-Ċiniż](../../../README.md)

