[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Browser Loudness Blaster

Moqapi oa 'mino o phahameng o nang le sebatli feela. Kenya pina, khetha boemo ba matla,' me u fane ka / romelle ntho e ngoe le e ngoe sebakeng sa heno ka JavaScript DSP. Ha ho na backend, ha ho li-uploads, ha ho kena ⁇ bula index.html feela

## Likarolo

- Likarolo tse 'nè tsa ho nyoloha: Normal / Super / Pro Max / Firecracker Blast, e shebaneng le -8.0 ho ea ho -3.5 LUFS
- DSP e hloekileng ea JavaScript ea sampole: EQ, drive, hard clip, tanh saturation, bit-crush, compression/limiting, BS.1770-4 loudness le true peak normalization
- Lits'ebetso: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (ho fihlela 300 MB / 10 min)
- Mekhoa e 7 ea ho rekisa kantle ho naha (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), hammoho le sephutheloana sa li-ZIP tsa maemo a 4 le papiso ea PNG ea 1600 × 1200
- Litsela tse peli tsa ho etsa lipontšo tse entsoeng ka maiketsetso, papiso ea A / B le liteko tse ikemetseng tsa DSP / kantle ho naha

## Qala ka Potlako

Bula `index.html` ka Chrome / Edge 120+ kapa etela [live demo](https://ztolh.github.io/zaomai-studio/).
Kenya pina kapa khetha demo, khetha boemo, tobetsa Qala, bapisa A / B le ho romela ka sebopeho u se khethileng.
Liteko tse iketsang (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Litlhoko

Sebatli sa sejoale-joale (Chrome / Edge 120+ e khothalletsoa); OGG Opus ho romella kantle ho naha ho hloka Chromium ka WebCodecs AudioEncoder.

## Litokomane

- Phatlalatso e laoloa ka lentsoe le phahameng (-8 ho ea ho -4 LUFS), e leng se fetang haholo 'mino o tloaelehileng oa phallela: qala ka molumo o tlaase oa tsamaiso' me u qobe linako tse telele tsa li-headphone.
- Audio e senoloa feela ka har'a mohopolo oa tab ea hona joale 'me ha ho mohla e jarang.

## Laesense & Likoloto

Khoutu ea morero ha e na laesense e hlakileng ea mohloli o bulehileng; lamejs / LAME e kopaneng ke LGPL-3.0 ⁇ bona THIRD_PARTY_NOTICES.md.

---

Bakeng sa lintlha tse eketsehileng, litšoantšo tsa skrini le litokomane tse feletseng, sheba [README e Feletseng ea Sechaena se Bonolo](../../../README.md)

