[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Browser Loudness Blaster

A bi hêsanî statîk, tenê browser-generator music deng. Drop a track, hilbijêre asta tundî, û render / export her tiştê li cihê bi JavaScript DSP. No backend, no uploads, no login ⁇ tenê index.html vekirî.

## Taybetî

- Çar asta bilindbûnê: Normal / Super / Pro Max / Firecracker Blast, armanc -8.0 ji -3.5 LUFS
- Pure sample-level JavaScript DSP: EQ, drive, hard clip, tanh saturation, bit-crush, compression/limiting, BS.1770-4 loudness û normalîzeya rastîn-peak
- Enpûş: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max 300 MB / 10 min)
- 7 formatên derve (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), li gel 4 pileya ZIP-ê ya asta 4 û a 1600×1200 ji nisbît PNG
- Du li nav çêkirin demo track, A / B têkildarî û DSP / tesîrên otomatîk export

## Destpêkirina Zû

`index.html` li Chrome / Edge 120+ vekirî an jî serdana [demonyaya zindî](https://ztolh.github.io/zaomai-studio/).
Drop a track an hilbijêre demo, level hilbijêre, click Start, A / B lihevdexistin û di formatê ku hûn hilbijartine export.
Testên otomatîk (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Pêdiviyên

Browser modern (Chrome / Edge 120+ pêşniyarkirin); OGG Opus export pêwîst Chromium bi WebCodecs AudioEncoder.

## Notên

- Derxistina bi dengê bilind (-8 heta nêzîkî -4 LUFS) tê desthilatdar kirin, gelekî li jor muzîka streaming normal e: bi volume sîstema herî kêm destpê bikin û rûniştên headphone dirêj dûr bikevin.
- Audio tenê di bîra tab niha de tê dekodkirin û tu carî neyê barkirin.

## License & Credits

Kodê projeyê nîne lîsanseke vekirî ya çavkaniya vekirî; lamejs / LAME bihevhatî LGPL-3.0 ye ⁇ dibînin THIRD_PARTY_NOTICES.md.

---

Ji bo hûrgilîyên bêhtir, screenshots û belgeyên temam, li ser [README Çînî ya Bi Serûbî](../../../README.md)

