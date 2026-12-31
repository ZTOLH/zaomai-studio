[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Browser Loudness Blaster

Wanpela purely static, browser-only loud music generator. Drop in a track, pick an intensity level, and render/export everything locally with JavaScript DSP. No backend, no uploads, no login ⁇ opim tasol index.html.

## Ol samting

- Fopela mak i go antap: Normal / Super / Pro Max / Firecracker Blast, aim long -8.0 i go -3.5 LUFS
- JavaScript DSP: EQ, drive, hard clip, tanh saturation, bit-crush, compression/limiting, BS.1770-4 loudness na true-peak normalisation
- Input: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max 300 MB / 10 min)
- 7 ekspot fomet (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), na 4-pela level bilong ZIP buklet na 1600×1200 PNG komparesen
- Tupela bin wokim long synthesized demo track, A/B komparesen na automated DSP/eksport tes

## Kisim Wok hariap

Opim `index.html` long Chrome / Edge 120+ o go lukim [live demo] ((https://ztolh.github.io/zaomai-studio/).
Putim wanpela track o makim wanpela demo, makim wanpela level, klikim Start, skelim A/B na salim i go long format yu bin makim.
Ol masin bilong traim (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Ol samting ol i mas mekim

Ol nupela browser (Chrome/Edge 120+ i gutpela); OGG Opus ekspot i nidim Chromium wantaim WebCodecs AudioEncoder.

## Ol not

- Ol i save putim bikpela nois (-8 i go inap -4 LUFS), na dispela i winim mak bilong ol musik em man i save harim long rot bilong singsing.
- Ol i save raitim tok bilong ol long memori bilong dispela taim tasol na ol i no save putim long kompiuta.

## Tok Pisin na Ol Kredit

Dispela projek kod i no gat wanpela op source lisens; lamejs / LAME em LGPL-3.0 ⁇ lukim THIRD_PARTY_NOTICES.md.

---

Bilong kisim sampela save moa, piksa bilong skrin na olgeta toksave, lukim [Finim olgeta tok bilong Tok Saina i Stap Oltaim](../../../README.md)

