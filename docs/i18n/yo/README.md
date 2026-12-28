[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Olùṣàmúlò Òkè Àlàfo

A purely static, browser-only loud music generator. Drop in a track, pick an intensity level, and render/export everything locally with JavaScript DSP. No backend, no uploads, no login ⁇ just open index.html. ì í ë ¤ì 'ë¦¬ë° ì ì ì 1⁄4ë¡ ê ̧°ê¬ì ì ì ì ì í ì ¬í ©ë ë ¤.

## Àwọn Àmì

- Ìpele mẹ́rin tí ó ń gòkè lọ: Àṣà / Super / Pro Max / Firecracker Blast, tí ó ń darí -8.0 sí -3.5 LUFS
- DSP JavaScript ti ipele apẹẹrẹ mimọ: EQ, drive, hard clip, tanh saturation, bit-crush, compression/limiting, BS.1770-4 loudness and true-peak normalization
- Awọn ohun ti o wọle: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (o pọju 300 MB / 10 min)
- Awọn ọna kika gbigbe 7 (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), pẹlu apo-iboju ZIP ipele mẹrin ati afiwe 1600 × 1200 PNG
- Meji ti a ṣe sinu awọn orin demo ti a ṣepọ, afiwe A / B ati awọn idanwo DSP / okeere adaṣe

## Ẹsẹ̀kẹsẹ̀ Yí Iṣẹ́ Dání

Ṣii `index.html` ni Chrome / Edge 120+ tabi lọ si [ìdánwò alãye] ((https://ztolh.github.io/zaomai-studio/).
Fi orin kan silẹ tabi yan awoṣe, yan ipele kan, tẹ Bẹrẹ, ṣe afiwe A / B ati gbe jade ni ọna kika ti o yan.
Awọn idanwo adaṣe (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Àwọn Ohun Tí A Nílò

Àwòrán alágbèéká òde òní (Chrome / Edge 120+ recommended); OGG Opus export requires Chromium with WebCodecs AudioEncoder.

## Àwọn àlàyé

- Ijade ti wa ni mastered ariwo (-8 to nipa -4 LUFS), jina loke deede ṣiṣan orin: bẹrẹ pẹlu eto iwọn didun ni kere ati yago fun awọn akoko agbekọri gigun.
- A ṣe àdàkọ ohùn nikan ni iranti ti taabu lọwọlọwọ ati pe a ko fi sii.

## Ètò àti Àǹfààní

Koodu iṣẹ akanṣe ko ni iwe-aṣẹ orisun ṣiṣi ti o han gbangba; lamejs / LAME ti a ṣepọ jẹ LGPL-3.0 ⁇ wo THIRD_PARTY_NOTICES.md.

---

Fún ìsọfúnni síwájú sí i, àwọn àwòrán àpapọ̀ àti ìwé tó kún fún ẹ̀rí, wo [ÀWỌN Ẹ̀SÍ TÓ WÒ DÁKÙTÚ Lórí èdè Ṣáínà](../../../README.md)

