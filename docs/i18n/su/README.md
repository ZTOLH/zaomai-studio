[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB - Browser Loudness Blaster

A murni statik, browser-hijina generator musik nyaring. Lebetkeun lagu, pilih tingkat inténsitas, sareng render / ékspor sadayana sacara lokal nganggo JavaScript DSP. Taya backend, euweuh unggah, euweuh login - ngan muka index.html.

## Fitur-fitur

- Opat tingkat escalating: Normal / Super / Pro Max / Firecracker Blast, nargétkeun -8.0 ka -3.5 LUFS
- DSP JavaScript tingkat sampel murni: EQ, drive, hard clip, tanh saturation, bit-crush, compression/limiting, BS.1770-4 loudness and true-peak normalization
- Input: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (maksimal 300 MB / 10 mnt)
- 7 format ékspor (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), ditambah hiji bundel ZIP 4 tingkat jeung 1600 × 1200 ngabandingkeun PNG
- Dua lagu demo disintésis diwangun-di, A / B ngabandingkeun jeung DSP otomatis / tés ékspor

## Mimiti Gancang

Buka `index.html` di Chrome / Tepi 120+ atawa nganjang ka [live demo] ((https://ztolh.github.io/zaomai-studio/).
Lebetkeun lagu atawa pilih demo, pilih tingkat, klik Start, bandingkeun A/B jeung ékspor dina format nu dipilih.
Tés otomatis (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Syarat

Browser modéren (Chrome / Edge 120+ disarankeun); ékspor OGG Opus merlukeun Chromium kalawan WebCodecs AudioEncoder.

## Catetan

- Kaluaran mastered pisan (-8 nepi ka kira-kira -4 LUFS), jauh di luhur musik streaming normal: mimitian ku volume sistem dina minimum jeung nyingkahan sesi headphone panjang.
- Audio ngan dikodekeun dina mémori tab ayeuna jeung teu pernah diunggah.

## Lisénsi & Kredit

Kodeu proyék henteu ngagaduhan lisénsi sumber terbuka anu eksplisit; lamejs dibuntel / LAME nyaeta LGPL-3.0 - tingali THIRD_PARTY_NOTICES.md.

---

Pikeun leuwih jéntré, screenshots jeung dokuméntasi lengkep, tingali [Bacaan Basa Cina Nu Dibasajankeun](../../../README.md)

