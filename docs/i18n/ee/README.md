[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Browser Loudness Blaster

Enye static, browser-only loud music generator. Ɖo mɔ̃ aɖe ɖe eme, tia eƒe kɔkɔme ƒe toƒe, eye na/export nusianu le teƒea kple JavaScript DSP. Eʋe me mele o, uploads mele o, login mele o ⁇ ʋu index.html ko.

## Nɔnɔmeawo

- Ʋu ene siwo le dzidzim ɖe edzi: Ðɔɖɔɖo / Dziŋɔwo / Pro Max / Dzodzo ƒe Kpẽ, si nye -8.0 va ɖo -3.5 LUFS
- Pure sample-level JavaScript DSP: EQ, drive, hard clip, tanh saturation, bit-crush, compression/limiting, BS.1770-4 loudness and true-peak normalization
- Mɔ̃ siwo woɖona: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (xe 300 MB / 10 min)
- 7 export formats (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), kple 4 level ZIP bundle kple 1600×1200 comparison PNG
- Two built-in synthesized demo tracks, A/B comparison and automated DSP/export tests

## Dze egɔme kaba

Ʋu `index.html` le Chrome / Edge 120+ alo yi [live demo] dzi.
Ɖo ha aɖe alo tia demo, tia toƒe aɖe, zi Start dzi, tsɔ A/B sɔ kple wo nɔewo eye nàtsɔ wò format si nètia la aŋlɔe.
Numetoto ƒe mɔ̃ (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Ele be woawɔ nu

Egbegbe browser (Chrome / Edge 120+ recommended); OGG Opus export bia Chromium kple WebCodecs AudioEncoder.

## Ŋɔŋlɔwo

- Wowɔa gbea ƒe ɖiɖime nyuie (-8 va ɖo -4 LUFS), si kɔ boo wu haƒoƒo siwo woƒona le mɔ̃ dzi: dze egɔme kple haƒoƒoa ƒe kɔkɔme si mede o eye nàƒo asa na toƒoha siwo me woƒona nu didi.
- Wodzea gbeɖiɖiwo gɔme le tab si li fifia ƒe susu me ko eye womedaa wo ɖe edzi gbeɖe o.

## Mɔɖeɖe & Gaɖenɔnɔ

Numetoto ƒe mɔ̃a me le ʋuʋu o; lamejs / LAME si wotsɔ kpe ɖe eŋu la nye LGPL-3.0 ⁇ kpɔ THIRD_PARTY_NOTICES.md.

---

Ne èdi numeɖeɖe bubuwo, screenshots kple agbalẽ bliboa la, kpɔ [Kpeɖodzi si me nyawo le bɔbɔe wu](../../../README.md)

