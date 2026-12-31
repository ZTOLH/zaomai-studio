[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Browser Loudness Blaster[Soppi • soppi gongikuwaay bi]

Jëfandikukat bu dëgër bu sax rekk, ngir jëfandikoo browser bi rekk. Dajale ab woote, tànn aw wàll, te def/defar lépp ci biir JavaScript DSP bi. amul njàngale, amul yeesal, amul dugg ⁇ ubbil rekk index.html.

## Xët yi ci wàll gi

- ñeenti wàll yu jëm kanam: Normal / Super / Pro Max / Firecracker Blast, di jëmale -8.0 ba -3.5 LUFS
- JavaScript DSP bu am solo: EQ, drive, hard clip, tanh saturation, bit-crush, compression/limiting, BS.1770-4 loudness and true-peak normalization
- Jëf: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max 300 MB / 10 min)
- 7 jëfekaay yu jëm ci wàll (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), boole ko ak benn téere bu ñuy wax ZIP bu am 4 taxawaay ak ab xët bu ñuy wax PNG bu 1600x1200
- Ñaari gis-gisoo yu ñuy wax demo, ak ay ràññee A/B ak ay nattu DSP/export

## Jëfandikukat bu mucc

Jëfandikoo `index.html` ci Chrome / Edge 120+ walla demal ci [démou live] ((https://ztolh.github.io/zaomai-studio/).
Jëfandikoo ab woy walla tànn ab demoo, tànn benn wàll, daldi klikki Start, wéyloo A/B te génne ci sa soppi.
Jëfandikukat:
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Yëfandikukat yi

Browser bu mujj bi (Chrome / Edge 120+ la ñu lay dénk); OGG Opus export dafa soxla Chromium ak WebCodecs AudioEncoder.

## Xët yi ci wàll gi

- Jëfekaay bi dafa am baat yu dëgër (-8 ba ci -4 LUFS), muy lu ëpp soloy woy bu ñu ko dawal: tàmbalee ak volume bi gën a néew te moytu ay waxtaan yu yàgg.
- Bind bi dañu koy defare rekk ci méndarga bu taab bi nekk te duñu ko dugal mukk.

## Lisans ak cox-cox

Jëfandikukat bi amul ab liise bu ubbil; lamejs / LAME mooy LGPL-3.0 ⁇ xool THIRD_PARTY_NOTICES.md.

---

Ci yeneen xët, foto yi ak wàll gi, xool [Kàddu ci Chinéen wu bare](../../../README.md)

