[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Browser Loudness Blaster

Static, browser-only loud music generator. drop in a track, pick an intensity level, and render/export everything locally with JavaScript DSP. No backend, no uploads, no login ⁇ just open index.html. (N'ka dɔnkilidaalaw bɛ se ka bɔ yɔrɔ min na, o ye ko u bɛ se k'u yɛrɛ sɔrɔ yɔrɔ min.)

## Fɛɛrɛw

- Yɔrɔ naani minnu bɛ yɛlɛ: Nurubali / Super / Pro Max / Firecracker Blast, ka ɲɛsin -8.0 fo -3.5 LUFS
- Javascript DSP misali-nifεla: EQ, diski, gεlε gεrεnnen, tanh saturation, bit-crush, compression/limiting, BS.1770-4 loudness ani true-peak normalisation
- Sigiyɔrɔ: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (a ka ca ni MB 300 ye / miniti 10)
- Export formats 7 (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), ka fara ZIP bundle 4 kan ani 1600×1200 comparison PNG
- Synthesized demo tracks built-in, A/B comparison and automated DSP/export tests

## Aw bɛ aw ka baara daminɛ joona

`index.html` dayɛlɛli Chrome / Edge 120+ la walima ka taa [live demo] ((https://ztolh.github.io/zaomai-studio/).
Aw bɛ dɔnkiliw bila walima ka dɔ sugandi, aw bɛ hakɛ sugandi, k'a daminɛ, ka A/B suma ni ɲɔgɔn ye ani k'a bɔ a cogoya la.
Jiginni kɛcogo (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Kanw ni kanw

Browser bi tile (Chrome / Edge 120+ ka fo); OGG Opus export mako bɛ Chromium ni WebCodecs AudioEncoder.

## Fɛɛrɛ min bɛ fɔ

- Kunfεn min bε Bɔ, o fanga ka bon (-8 fo -4 LUFS), min ka ca ni dɔnkilidalabato ye: k'a daminɛ ni sisitɛmu mankanba janya ye min ka dɔgɔ ani ka tila ka waati jan ta n'i b'i kunkolo la.
- Audio bɛ dekodiw kɛ sisan tabolo ka hakilijigin kɔnɔ wa a ma deli ka sama.

## Lisiɛnsi ni juruw

Baarakɛda kodon tɛ ni dayɛlɛli yamaruya ye; lamejs / LAME bɛ LGPL-3.0 ⁇ lajɛ THIRD_PARTY_NOTICES.md.

---

Walasa ka kunnafoni wɛrɛw sɔrɔ, screenshots ani sɛbɛn ɲɛ K'a lajɛ [Kɛnɛya kalancogo nɔgɔman](../../../README.md)

