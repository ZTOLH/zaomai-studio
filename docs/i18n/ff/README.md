[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB — Ɓoorno-ɗaa wutte ɓuuɓɗo

Ko mbaydi mbaylaandi tan, ko feerorde tan, ko mbaydi mbaylaandi. Jippin e nder doggol, cuɓo-ɗaa tolno tiiɗndam, e renndinde/yaltinde kala ko woni e nokku e JavaScript DSP. Alaa backend, alaa jolngo, alaa naatgol — uddit tan index.html.

## Feddeeji

- Ladde nayi je ɗon ɓesda: Normal / Super / Pro Max / Firecracker Blast, be laɓɓinol -8.0 yaaki -3.5 LUFS
- Javascript DSP je sappinol-ɗerewol: EQ, drive, hard clip, tanh saturation, bit-crush, compression/limiting, BS.1770-4 loudness e true-peak normalization
- Naɓoɗe: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max 300 MB / 10 min)
- 7 formatji je ɓe wurtinata (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), be ZIP ha nder 4 e' fotde be 1600×1200 PNG
- Duudde nder-haɓɓirde dabareji demo, A/B hawtirde be lartol DSP/waawugo

## Fedde fuɗɗam

Maɓɓit `index.html` ha Chrome / Edge 120+ mala yahu ha [live demo] ((https://ztolh.github.io/zaomai-studio/).
Wurtinol song ko suɓugo demo, suɓugo level, do'a Start, foondira A/B be export ha nder format je suɓi.
Lartolji je ɗon naftirta (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Kootol

Browserji jamanu (Chrome / Edge 120+ ɗon mari naffuda); OGG Opus export yiɗi Chromium be WebCodecs AudioEncoder.

## Nootaaji

- Wattam je ɗon mari sembe (-8 yaaki -4 LUFS), ɓuri ɓurna jaawalji gimi: fuɗɗam be volume gal suudu ha les masin e acca jaɓɓolji belɗi.
- Audio ɗon deekodi tan ha nder ko ɓoornata tabol je jooni e wala wurtinugo.

## License & Credits

Kod eɓɓoore ndee alaa yamiroore udditiinde laaɓtunde; lamejs / LAME ko LGPL-3.0 — ƴeew TEŊKERE_TATABOL.md.

---

Ngam ɓeydiindi, fotooji e dokimintaaji fuu, ndaaruki [Fulfulde README Chinese Simplified](../../../README.md)

