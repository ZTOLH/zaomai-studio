[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Nchọgharị olu Blaster

Ọ bụ a purely static, nchọgharị-naanị olu ike music generator. dobe a track, họrọ a ike larịị, na-enye / mbupụ ihe niile n'ógbè na JavaScript DSP. No backend, ọ dịghị uploads, ọ dịghị nbanye ⁇ nanị mepee index.html.

## Ihe Ndị Dị Mkpa

- N'elu anọ escalating ọkwa: Normal / Super / Pro Max / Firecracker Ọgbụgba, aiming -8.0 ka -3.5 LUFS
- DSP JavaScript dị ọcha nke ọkwa nlele: EQ, draịva, clip siri ike, saturation tanh, bit-crush, mkpakọ / njedebe, BS.1770-4 olu na ezigbo oke normalization
- Ntinye: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max 300 MB / 10 min)
- 7 mbupụ formats (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), plus a 4-larịị ZIP ngwugwu na a 1600×1200 tụnyere PNG
- Abụọ wuru na-synthesized demo tracks, A / B tụnyere na akpaka DSP / mbupụ ule

## Malite Ngwa ngwa

Mepee `index.html` na Chrome / Edge 120+ ma ọ bụ gaa na [ndụ ngosi](https://ztolh.github.io/zaomai-studio/).
Tinye egwu ma ọ bụ họrọ ngosi, họrọ ọkwa, pịa Malite, tụnyere A / B na mbupụ na usoro ị họọrọ.
Nnyocha akpaghị aka (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Ihe Ndị A Chọrọ

Ihe nchọgharị nke oge a (Chrome / Edge 120 + na-atụ aro); OGG Opus mbupụ chọrọ Chromium na WebCodecs AudioEncoder.

## Ihe odide

- A na-achịkwa mmepụta dị elu (-8 ruo ihe dịka -4 LUFS), nke karịrị ụda egwu nkịtị: malite na usoro olu dịkarịa ala ma zere oge ogologo oge.
- A na-ekpochapụ ọdịyo naanị na ebe nchekwa taabụ dị ugbu a ma anaghị ebugote ya.

## Akwụkwọ ikike & Ebe E Si Nweta

Usoro koodu enweghị ikike mepere emepe; ngwugwu lamejs / LAME bụ LGPL-3.0 ⁇ lee THIRD_PARTY_NOTICES.md.

---

Maka nkọwa ndị ọzọ, nseta ihuenyo na akwụkwọ zuru ezu, lee [Ịgụ Ihe Ndị Dịịrị Ọgụgụ Chinese](../../../README.md)

