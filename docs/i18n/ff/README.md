[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Browser Loudness Blaster

Ɗuum ko ɓamtal muusik ngal e woodi ɓamtal, ɗum ɗon waɗata nder browser tan. Fuli laawol, suɓi haala ɓamtal e jaɓɓitugo/haɓɓita koo ɗume to nokku bee JavaScript DSP. Walaa tagdi, wala ɗoftaade, walaa login ⁇ maɓɓiti index.html tan.

## Feddeeji

- Ɗuum je ɗon ɓeyda: Normal / Super / Pro Max / Firecracker Blast, tarjingo -8.0 haa -3.5 LUFS
- DSP JavaScript jaayngal laaɓal sampo: EQ, drive, hard clip, tanh saturation, bit-crush, compression/limiting, BS.1770-4 loudness e true peak normalization
- Wurooji: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max 300 MB / 10 min)
- 7 foormatuuji jaaynde (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), ɓeydi foormatore ZIP e 1600×1200 comparison PNG
- Ɗi ɗiɗo nder ɓesngu demooji, A/B hawtuki e DSP/futuji jaayndeeji

## Fedde fuɗɗam

Fuli `index.html` nder Chrome / Edge 120+ malla boowo [demo live](https://ztolh.github.io/zaomai-studio/).
Hokka nder laawol malla suɓaa demo, suɓaa darnde, kolli Start, sambata A/B e jaɓɓugo nder format nde suɓi.
Fedde e dowla (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Kootol

Browser jamanu (Chrome / Edge 120+ haani); OGG Opus export yiɗi Chromium bee WebCodecs AudioEncoder.

## Nootaaji

- Woni fuɗɗugo ɗon jeyaa bee sembe (-8 haa -4 LUFS), ɓurɗum haandi no yimɓe jiidi: fuɗɗi bee ɗuuɗal masin nder sistem e foonditaade jamɗe mawɗe.
- Audio ɗon ɓesda tan nder memory tab ɗo e walaa ko ɗofta.

## License & Credits

Koode project ina woodi hay lisensirwol open source; lames / LAME haɓɓii ko LGPL-3.0 ⁇ ndaaruki THIRD_PARTY_NOTICES.md.

---

Ngam ɓeydiindi, fotooji e dokimintaaji fuu, ndaaruki [Fulfulde README Chinese Simplified](../../../README.md)

