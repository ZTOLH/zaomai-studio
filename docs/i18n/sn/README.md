[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Browser Loudness Blaster

A zvachose static, Browser-chete ruzha mumhanzi jenareta. Drop mune njanji, sarudza zvikuru pamwero, uye kupa / ekisipoti zvose munharaunda pamwe JavaScript DSP. No backend, hapana uploads, hapana Login ⁇ chete kuzarura index.html.

## Zvinhu

- Four kuwedzera mumatunhu: Normal / Super / Pro Max / Firecracker Kuputika, kunanga -8.0 kuti -3.5 LUFS
- Pure sample-level JavaScript DSP: EQ, drive, hard clip, tanh saturation, bit-crush, compression/limiting, BS.1770-4 loudness uye true-peak normalization
- Zvokupinda: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max 300 MB / 10 min)
- 7 ekisipoti Formats (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), ndinoiitawo 4-pamwero ZIP remadziro uye 1600 × 1200 enzaniso PNG
- Two yakavakirwa-mu synthesized Demo makwara, A / B kuenzanisa uye zvoga DSP / ekisipoti nemiedzo

## Kutanga Nokukurumidza

Vhura `index.html` mu Chrome / Edge 120+ kana kushanyira [live demo] ((https://ztolh.github.io/zaomai-studio/).
Isa rwiyo kana kuti sarudza demo, sarudza mwero, baya Start, enzanisa A/B uye tumira mu fomati yawakasarudza.
Kuedzwa kwakatangwa (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Zvinodikanwa

Bhurawuza yemazuva ano (Chrome / Edge 120+ inokurudzirwa); OGG Opus kutumira kunoda Chromium neWebCodecs AudioEncoder.

## Mashoko

- Kunzwa kunotungamirirwa kwakasimba (-8 kusvika kune -4 LUFS), kure pamusoro pemimhanzi inowanzoyerera: tanga nehuwandu hwehurongwa pane zvishoma uye usadzivisa nguva refu dzefoni.
- Audio inodzikwa chete mundangariro yetab yazvino uye haisati yatumirwa.

## Zviremera & Credits

Project code haina pachena yakazaruka-tsime rezinesi; bundled lamejs / LAME ndiye LGPL-3.0 ⁇ ona THIRD_PARTY_NOTICES.md.

---

Kuti uwane mamwe mashoko, screenshots uye zvinyorwa zvizere, ona [Full Simplified Chinese README](../../../README.md)

