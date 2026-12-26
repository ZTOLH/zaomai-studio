[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Bláàsì ìsọfúnni

A purely static, nikan aṣawakiri-daada orin generator. Fẹ sinu kan orin, yan a didara ipele, ati render / gbe ohun gbogbo ni agbegbe pẹlu JavaScript DSP. No backend, ko si awọn uploads, ko si wọle ⁇ nìkan ṣii index.html.

## Àwọn Àmì

- Àwọn ìlàlóye mẹ́rin: Àṣà Oòduà / Super / Pro Max / Firecracker Blast, tó ń darí sí -8.0 sí -3.5 LUFS
- DSP JavaScript ti o ni ipele apẹẹrẹ mimọ: EQ, awakọ, clip lile, saturation tanh, bit-crush, fifẹ / idiwọn, BS.1770-4 giga ati deedee gidi-peak
- Àwọn ìsọfúnni: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (àbilọ́ 300 MB / 10 min)
- 7 awọn ọna kika okeere (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), pẹlu apoti ZIP ipele 4 ati PNG afiwe 1600 × 1200
- Awọn orin demo ti a ṣepọ meji, afiwe A / B ati awọn idanwo DSP / okeere adaṣe

## Ẹsẹ̀kẹsẹ̀ Yí Iṣẹ́ Dání

Ṣii `index.html` ni Chrome / Edge 120+ tabi ṣabẹwo si [demo laaye](https://ztolh.github.io/zaomai-studio/).
Fẹsẹ sinu kan orin tabi yan a demo, yan ipele kan, tẹ Bẹrẹ, ṣe afiwe A / B ati gbe jade ni awọn ti o yàn kika.
Àwọn ìdánwò àkànṣe (nódù 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Àwọn Ohun Tí A Nílò

Àwáwí òde òní (Chrome / Edge 120+ ni a ṣe iṣeduro); OGG Opus gbigbe jade nilo Chromium pẹlu WebCodecs AudioEncoder.

## Àwọn àlàyé

- A máa ń ṣe ìsọfúnni tó lágbára (àárín -8 sí nǹkan bí -4 LUFS), èyí tó ga ju orin tí wọ́n ń sọ lọ lọ: ẹ máa fi ìsọfúnra tó kéré jù sílẹ̀, kí o sì yẹra fún àwọn ìpàdé tó gùn tó wà lórí etí.
- A kì í ṣe kọ́ ọ́ sí ohùn tó ń jáde, a kì í sì í gbé e sórí.

## Ètò àti Àǹfààní

Koodu iṣẹ naa ko ni iwe-aṣẹ orisun ṣiṣi ti o han gbangba; awọn lamejs / LAME ti a ṣepọ jẹ LGPL-3.0 ⁇ wo THIRD_PARTY_NOTICES.md.

---

Fún ìsọfúnni síwájú sí i, àwọn àwòrán àpapọ̀ àti ìwé tó kún fún ẹ̀rí, wo [ÀWỌN Ẹ̀SÍ TÓ WÒ DÁKÙTÚ Lórí èdè Ṣáínà](../../../README.md)

