[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB — Ka Hoʻoulu ʻana i ka Pūnaewele

He mea hana mele nui wale nō, kaomi-i-nā-kaomi. E hoʻouka i kahi alanui, koho i kahi kiʻekiʻe o ke kinona a me ka hōʻike / lawe ʻana i nā mea āpau ma ka pūnaewele me JavaScript DSP. No backend, no nā hoʻoiho, no ka komo — e wehe wale i index.html.

## Nā Hiʻohiʻona

- Ekolu mau pae e hoʻonui ana: Normal / Super / Pro Max / Firecracker Blast, e ho'āʻo nei i -8.0 a me -3.5 LUFS
- Pure JavaScript DSP: EQ, kaʻa, ke kāpili ʻana i nā mea paʻakikī, ka saturation tanh, bit-crush, compression / limiting, BS.1770-4 loudness a me ka hoʻomaʻemaʻe pono
- Hoʻopilikino i nā ʻano leo: MP3, WAV, FLAC, OGG / OGA, M4A, AAC, Opus, AIFF / AIF, WebM (ma ka nui o 300 MB / 10 min)
- 7 nā ʻano hoʻouna (WAV 16/24 / 32f, MP3, FLAC, OGG Opus, AIFF), a me kahi pūpū ZIP 4-level a me ka hōʻike PNG o 1.600 × 1200
- ʻO nā kaʻina hōʻike hoʻoulu hou i hoʻohui ʻia, A / B hoʻohālikelike a me DSP automated / nā hoʻokolohua hoʻokuʻu

## Ka hoʻomaka wikiwiki

Hoʻouka i ka `index.html` ma Chrome / Edge 120+ a i ʻole kipa i [live demo] (https://ztolh.github.io/zaomai-studio/).
E hoʻokuʻu i kahi mele a i ʻole e koho i kahi hōʻike, koho i ka pae, kaomi Start, nā mea like A / B a me kāu hoʻouna i kāu ʻano i koho ʻia.
Nā hoʻokolohua automated (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Nā pono

Ka mea huli hou (Chrome / Edge 120+ i hoʻouna ʻia); Pono ka OGG Opus export Chromium me WebCodecs AudioEncoder.

## Nā Mana

- Hoʻokō ʻia ka hōʻike leo (-8 i nā LUFS -4), ma luna o ke mele hoʻolaha kūwaho: e hoʻomaka me ka nui o ka pūnaehana i kahi hapalua a pale aku i nā hālāwai lōʻihi.
- Hoʻokuʻu wale ʻia ka leo i loko o ke komo o ka papa kuhikuhi a ʻaʻole hoʻouka hou ʻia.

## Kaʻana like & Credits

ʻAʻole i loaʻa ka laikini open-source ma ka code o ka papahana; he LGPL-3.0 ka lamejs / LAME bundled — e nānā THIRD_PARTY_NOTICES.md.

---

No nā kiko'ī hou aʻe, screenshots a me ka palapala piha, e nānā i [Full Chinese hoʻohālike README](../../../README.md)

