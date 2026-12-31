[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Browser Loudness Blaster

Jëfandikukat bu dëgër bu sax, bu ñu koy jëfandikoo ci web bi rekk. Dafa am ab woy, tànn aw wàll, te def/ballal lépp ci anam bu nekk ak JavaScript DSP. amul benn njàpp, amul benn dawaan, amul benn dugg ⁇ ubbil rekk index.html.

## Xët yi ci wàll gi

- ñeenti wàll yuy yokku: Normal / Super / Pro Max / Firecracker Blast, di jëmale -8.0 ba -3.5 LUFS
- DSP bu JavaScript bu soloo samp: EQ, drive, hard clip, tanh saturation, bit-crush, compression/limiting, BS.1770-4 loudness ak normalisation true-peak
- Jëf: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max 300 MB / 10 min)
- 7 format yuy jëmale (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), boole ko ak benn bund bu am 4 taxawaay yu ñuy wax ZIP ak benn PNG bu ñu mën a jàmmal 1600x1200
- Ñaari xëtu yuy jëfandikoo, di ko jàmmal ak a jéemlu ci ay ay-ay

## Jëfandikukat bu mucc

Jëfandikoo `index.html` ci Chrome / Edge 120+ walla demal ci [démou live] ((https://ztolh.github.io/zaomai-studio/).
Jëfandikoo ab woy walla tànn ab xët bu ñu koy jëfandikoo, tànn benn wàll, daldi klikki Start, jàmbali A/B te génne ci sa soppi.
Jëfandikukat:
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Yëfandikukat yi

Browser bu mujj (Chrome / Edge 120+ la ñu dénk); OGG Opus export dafa soxla Chromium ak WebCodecs AudioEncoder.

## Xët yi ci wàll gi

- Jëf bi dafa dëgër (-8 ba ci -4 LUFS), lu ëpp soloy woy bu ñu ko dawal: tàmbalee ak volume bi gën a néew te moytu ay jamono yu yàgg ci fonk yi.
- Audio bi dañu koy def ci mémbarug taab bu mu nekk rekk te duñ ko fay yebal mukk.

## Lisans ak cox-cox

Sëriñ bi amul benn liise bu ñu ko may ci mbind mi; lamejs / LAME yi mu boole mooy LGPL-3.0 ⁇ xool THIRD_PARTY_NOTICES.md.

---

Ci yeneen xët, foto yi ak wàll gi, xool [Kàddu ci Chinéen wu bare](../../../README.md)

