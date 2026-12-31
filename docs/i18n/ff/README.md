[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Browser Loudness Blaster

Wattinolji je ɗon ɗo'o, be browser tan. Wurtina laawol, suɓa darnde sembe, e wurtina/waɗina kala ko ɗon ha wakkere man bee JavaScript DSP. Wala backend, wala uploads, wala login ⁇ maɓɓita index.html.

## Feddeeji

- Ladde nayi je ɗon ɓesda: Normal / Super / Pro Max / Firecracker Blast, be laɓɓinol -8.0 yaaki -3.5 LUFS
- Javascript DSP laabi misaalu: EQ, drive, hard clip, tanh saturation, bit-crush, compression/limiting, BS.1770-4 loudness e true-peak normalization
- Naftirol: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max 300 MB / 10 min)
- 7 formatji jaahangal (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), be ZIP bundle je darnde 4 be 1600×1200 PNG
- Dudeji demooji je nder-hiisiri, A/B hawtirki be lartol DSP/waawugo

## Fedde fuɗɗam

Maɓɓite `index.html` ha Chrome / Edge 120+ mala yahu ha [live demo](https://ztolh.github.io/zaomai-studio/).
Wurtinugo songol mala suɓa demo, suɓa darnde, hoosa Start, foondira A/B be export ha nder format je a suɓi.
Jaɓɓorgo Dabareji (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Kootol

Browser je jamanu (Chrome / Edge 120+ ɗon foondi); OGG Opus export yiɗi Chromium be WebCodecs AudioEncoder.

## Nootaaji

- Wartol ɗon mari sembe masin (-8 yaaki -4 LUFS), je ɓurdi saɗirɗum jaangirdeji: fuɗɗam be volume sistem ha les masin nden acca juutugo ha nder headphone.
- Audio ɗon deccodi tan ha nder jaahargal tabol jonta nden walaa ko wurtinama.

## License & Credits

Kude taskaram ndu wala jahol feere je ɗon maɓɓiti; lamejs / LAME je hauti be LGPL-3.0 ⁇ laara THIRD_PARTY_NOTICES.md.

---

Ngam ɓeydiindi, fotooji e dokimintaaji fuu, ndaaruki [Fulfulde README Chinese Simplified](../../../README.md)

