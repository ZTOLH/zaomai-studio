[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Browser Loudness Blaster

Wanpela glasen generator i stap nating, na em i save yusim browser tasol. Kam insait long wanpela song, makim wanpela strong bilong en, na redim/eksport olgeta samting long ples wantaim JavaScript DSP. I no gat backend, i no gat uploads, i no bin login ⁇ opim index.html tasol.

## Ol samting

- 4-pela lo i wok long kamap strong: Normal / Super / Pro Max / Firecracker Blast, aim bilong -8.0 i go inap -3.5 LUFS
- DSP bilong JavaScript long hap bilong sampla: EQ, drive, hard clip, tanh saturation, bit-crush, compression/limiting, BS.1770-4 loudness na true peak normalization
- Input: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (maus 300 MB / 10 min)
- 7 eksport format (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), na 4-pela level ZIP bundle na 1600×1200 comparison PNG
- Tupela displa displa disla i stap insait long en, A/B comparison na automated DSP/export tests

## Kisim Wok hariap

Open `index.html` long Chrome / Edge 120+ o go lukim [live demo](https://ztolh.github.io/zaomai-studio/).
Painim wanpela tok o makim wanpela demo, makim wanpela level, klik Start, skelim A/B na salim i go long narapela format.
Ol masin bilong traim (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Ol samting ol i mas mekim

Modern browser (Chrome / Edge 120+ i gutpela); OGG Opus eksport i mas kisim Chromium wantaim WebCodecs AudioEncoder.

## Ol not

- Ol i save mekim gut long maus bilong ol (-8 - 4 LUFS), na dispela i winim tru olgeta narapela musik: kirap long liklik taim tasol na abrusim longpela hap bilong putim yau long haus sel.
- Ol i save rausim tok bilong en long hap bilong memori bilong dispela hap na ol i no inap putim em.

## Tok Pisin na Ol Kredit

Program i no gat wanpela laisens bilong opens-source; bung lamejs / LAME em LGPL-3.0 ⁇ lukim THIRD_PARTY_NOTICES.md.

---

Bilong kisim sampela save moa, piksa bilong skrin na olgeta toksave, lukim [Finim olgeta tok bilong Tok Saina i Stap Oltaim](../../../README.md)

