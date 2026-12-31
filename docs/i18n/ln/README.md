[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Browser Loudness Blaster

Générateur ya miziki ya makasi oyo ezali kaka statique, na navigateur. Kende na nzembo moko, pona niveau ya intensité, pe sala/tinda biloko nionso localement na JavaScript DSP.

## Bizaleli

- Biteni minei ya kobakisama: Normal / Super / Pro Max / Firecracker Blast, koluka -8.0 kino -3.5 LUFS
- DSP ya JavaScript na niveau ya sample: EQ, disque, hard clip, tanh saturation, bit-crush, compression/limiting, BS.1770-4 loudness mpe true-peak normalisation
- Ba entrées: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max 300 MB / 10 min)
- 7 ba formats ya export (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), plus un bundle ZIP à 4 niveaux mpe une comparaison 1600×1200 PNG
- Banzela mibale ya kolakisa (demo tracks) oyo esalemi na kati, bokokanisi A/B mpe baekzame ya DSP/export

## Kobanda mbangu

Fungola `index.html` na Chrome / Edge 120+ to kende na [live demo] ((https://ztolh.github.io/zaomai-studio/).
Kende na nzembo moko to poná demo, poná nivo, finá Start, kokokanisa A/B mpe bimisa yango na lolenge oyo oponi.
Komeka na ndenge ya automatique (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Masɛngami

Browser ya mikolo oyo (Chrome / Edge 120+ esengi); OGG Opus export esengaka Chromium na WebCodecs AudioEncoder.

## Ba notes

- Mosala na yango ezali makasi (-8 kino -4 LUFS), koleka miziki ya malamu: kobanda na volume ya système na minimum mpe koboya ba session ya molai na ba casque.
- Mongongo ekomami kaka na kati ya mémoire ya tab oyo ezali mpe ekotindama te.

## Licence & Credits

Kode ya projet ezali na licence ya source libre te; lamejs / LAME eza LGPL-3.0 ⁇ tala THIRD_PARTY_NOTICES.md.

---

Mpo na koyeba makambo mosusu, ba screenshots mpe mikanda nyonso, talá [LITEYA ya ordinatɛrɛ mobimba na monɔkɔ ya Chinois](../../../README.md)

