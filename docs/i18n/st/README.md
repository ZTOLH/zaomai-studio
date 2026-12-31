[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Sesebelisoa sa Loudness Blaster

Mohlahisi oa 'mino o lerata, o hlahisang molumo o phahameng. Kenya pina, khetha boemo ba matla,' me u fane / romelle ntho e ngoe le e ngoe sebakeng sa heno ka JavaScript DSP. Ha ho na backend, ha ho li-upload, ha ho kena ⁇ bula feela index.html.

## Likarolo

- Maemo a mane a ntseng a eketseha: Normal / Super / Pro Max / Firecracker Blast, e shebileng -8.0 ho isa ho -3.5 LUFS
- Pure sampole-boemo ba JavaScript DSP: EQ, drive, thata sekoto se, tanh ho tlala, batla-sothehileng, compression / fokotsa, BS.1770-4 loudness le 'nete-tlhōrō tlwaetsa
- Litsebiso tsa ho kena: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max 300 MB / 10 min)
- 7 Export rulaganya (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), le 4-maemo a ZIP sehlopha le 1600 × 1200 papiso PNG
- Tse peli tse hahiloeng ka har'a lipina tsa demo, A / B papiso le liteko tsa DSP / export

## Qala ka Potlako

Bula `index.html` ho Chrome / Edge 120+ kapa etela [demo e phelang] (https://ztolh.github.io/zaomai-studio/).
Kenya pina kapa khetha demo, khetha boemo, tobetsa Qala, bapisa A/B 'me u romele ka mokhoa oo u o khethileng.
Liteko tse iketsang (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Litlhoko

Sebatli sa sejoale-joale (Chrome / Edge 120+ e khothalletsoa); OGG Opus Export e hloka Chromium le WebCodecs AudioEncoder.

## Litokomane

- Ho hlahisoa ha molumo ho etsoa ka lentsoe le phahameng (-8 ho isa ho hoo e ka bang -4 LUFS), haholo ho feta 'mino o tloaelehileng oa phallela: qala ka molumo oa sistimi bonyane' me u qobe linako tse telele tsa li-headphone.
- Mohala o ngotsoe ka khoutu feela mohopolong oa tab ea hona joale 'me ha ho mohla o kenngoang.

## Laesense & Likoloto

Khoutu ea morero ha e na lengolo la tumello le bulehileng; lamejs / LAME e kopantsoe ke LGPL-3.0 ⁇ bona THIRD_PARTY_NOTICES.md.

---

Bakeng sa lintlha tse eketsehileng, litšoantšo tsa skrini le litokomane tse feletseng, sheba [README e Feletseng ea Sechaena se Bonolo](../../../README.md)

