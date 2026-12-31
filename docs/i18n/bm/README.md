[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB — Navigatɛri ka kanba bɔlan

A bɛ dɔnkilidala dɔ dilan min bɛ kuma ni kan ye, a bɛ donni kɛ ka taa yɔrɔ la, ka a ka fanga hakɛ sugandi, ani ka fɛn bɛɛ bɔ / ka o ci yan n'a ye ni JavaScript DSP ye.

## Fɛɛrɛw

- Yɔrɔ naani minnu bɛ yɛlɛ: Nurubali / Super / Pro Max / Firecracker Blast, ka ɲɛsin -8.0 fo -3.5 LUFS
- JavaScript DSP misali-niwolo: EQ, diski, girinman, tanh saturation, bit-crush, compression/limiting, BS.1770-4 loudness ani true-peak normalisation
- Kunnafoni: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (a ka ca ni MB 300 ye / miniti 10)
- 7 minɛn bɔli cogoya (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), ka fara ZIP kun 4 kan ani 1600×1200 ɲɔgon na
- Synthesized demo tracks, A/B comparison and automated DSP/export tests

## Aw bɛ aw ka baara daminɛ joona

`index.html` dayɛlɛ Chrome / Edge 120+ la walima ka taa [live demo] ((https://ztolh.github.io/zaomai-studio/).
Aw bɛ dɔnkiliw bila walima ka dɔ sugandi, aw bɛ hakɛ dɔ sugandi ka sɔrɔ ka daminɛ, ka A/B suma ani ka bɔ a la ni aw ka fɔmatiki ye.
Teste automatisée (nœud 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Kanw ni kanw

Browser bi tile (Chrome / Edge 120+ ka fo); OGG Opus export mako bɛ Chromium ni WebCodecs AudioEncoder.

## Fɛɛrɛ min bɛ fɔ

- Fanga bɛ ka kɛ mankanba ye (-8 fo -4 LUFS), min ka ca ni dɔnkilidaala sira kan: i bɛ daminɛ ni sisitɛmu daɲɛ hakɛ min ye a la ani i kana mɛn fonin na.
- Audio bɛ dekodiw kɛ sisan tabolo ka hakilijigin kɔnɔ ani a ma deli ka sama.

## Lisiɛnsi ni juruw

Porozɛ kode tɛ ni dakun dafalen lase jɛlen ye; bundled lamejs / LAME ye LGPL-3.0 ye — aw ye THIRD_PARTY_NOTICES.md lajɛ.

---

Walasa ka kunnafoni wɛrɛw sɔrɔ, screenshots ani sɛbɛn ɲɛ K'a lajɛ [Kɛnɛya kalancogo nɔgɔman](../../../README.md)

