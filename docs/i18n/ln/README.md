[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Browser Loudness Blaster

Ezali kaka na ba générateurs ya musique oyo ezali na bozindo te, kasi ezali na navigateur. Kotia na nzela moko, pona niveau ya makasi mpe kosala / kobimisa biloko nyonso na esika moko na JavaScript DSP.

## Bizaleli

- Makambo minei oyo ezali kobakisama: Normal / Super / Pro Max / Firecracker Blast, oyo ezali kokebisa na -8,0 tii -3,5 LUFS
- DSP ya JavaScript ya bosolo ya ndakisa: EQ, drive, hard clip, tanh saturation, bit-crush, compression/limiting, BS.1770-4 loudness and true peak normalization
- Ba entrées: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max 300 MB / 10 min)
- 7 ba formats ya export (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), plus un paquet ZIP de 4 niveaux et une PNG comparative 1600×1200
- Bandakisa mibale ya ba demo oyo basangisi, bokokanisi ya A/B mpe makomi ya DSP/Export

## Kobanda mbangu

Fungola `index.html` na Chrome / Edge 120+ to kende na [demo live](https://ztolh.github.io/zaomai-studio/).
Tinda nzela moko to poná demo, poná niveau, tyá na Start, talá A/B mpe bimá yango na formati oyo oponi.
Komeka na automate (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Masɛngami

Browser ya sika (Chrome / Edge 120+ ezali na ntina); OGG Opus export esɛngaka Chromium na WebCodecs AudioEncoder.

## Ba notes

- Bazali kosala makasi mpo na kobimisa miziki na mongongo makasi (-8 tii -4 LUFS), oyo eleki mingi miziki ya ndenge nyonso: banda na molɔngɔ ya bato oyo bazali kobɛta yango mpe tiká koyoka yango ntango molai.
- Bazwi-nsango yango ezali kokomama kaka na kati ya bɔɔngɔ ya tab oyo ezali lelo mpe ekotindama te.

## Licence & Credits

Code ya projet ezali na licence ya open source te; lamejs / LAME oyo ebimi na libanda ezali LGPL-3.0 ⁇ tala THIRD_PARTY_NOTICES.md.

---

Mpo na koyeba makambo mosusu, ba screenshots mpe mikanda nyonso, talá [LITEYA ya ordinatɛrɛ mobimba na monɔkɔ ya Chinois](../../../README.md)

