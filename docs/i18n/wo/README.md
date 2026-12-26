[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Browser Loudness Blaster

Jëfandikukat bu bare, lu bare ci mbindukaay bi. Daal ci benn track, tànn njëkk bu dëgër, di def / génne lépp ci biir réew mi ak JavaScript DSP.

## Xët yi ci wàll gi

- ñeent taxawaay yu gën a dëgër: Normal / Super / Pro Max / Firecracker Blast, di tàmbalee ci -8.0 ba -3.5 LUFS
- DSP JavaScript ci taxawu samp gi: EQ, drive, hard clip, tanh saturatation, bit-crush, compression/limiting, BS.1770-4 loudness ak true peak normalization
- Input: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max 300 MB / 10 min)
- 7 formatu export (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), di boole ak benn ZIP-buukaay bu 4 taxawaayu ak benn PNG bu faral 1600 × 1200
- Ñaari demot yu ñu bind ci biir, taxawal A/B ak test yi DSP / export yu automate

## Jëfandikukat bu mucc

Fëgg `index.html` ci Chrome / Edge 120+ walla gis [demo live](https://ztolh.github.io/zaomai-studio/).
Daal benn track walla tànn ay demo, tànn benn level, tàmbalee, tekki A/B ak export ci format bi nga tànn.
Tes yi am solo (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Yëfandikukat yi

Browser bu am tey (Chrome / Edge 120+ moo ñu rafet); OGG Opus export dafa soxla Chromium ak WebCodecs AudioEncoder.

## Xët yi ci wàll gi

- Jëfandikukat bi dafa am lu bare (-8 ci -4 LUFS), ba gën a màggal musiq yu ñuy xeex: tàmbalee ak kàllaamu sistema bu nekk, te bañ a jël ay waxtu-waxtu.
- Audio bi ñu dekodee rekk ci xët yi nekk ci tab gi, te duñu ko feebar.

## Lisans ak cox-cox

Xët wi amul lisansi open source; lamejs / LAME yi nekk LGPL-3.0 ⁇ seet THIRD_PARTY_NOTICES.md

---

Ci yeneen xët, foto yi ak wàll gi, xool [Kàddu ci Chinéen wu bare](../../../README.md)

