[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Browser Loudness Blaster (Qalabka wax lagu dhejiyo ee Browser-ka)

Qalabka wax soo saarka muusikada ee codka sare leh. Ku rid waddo, dooro heerka xoojinta, oo ku dheji / dhoofi wax walba si maxalli ah JavaScript DSP. No backend, no uploads, no login ⁇ kaliya fur index.html

## Muuqaalada

- Afar heer oo sii kordhaya: Caadi / Super / Pro Max / Firecracker Blast, bartilmaameed -8.0 ilaa -3.5 LUFS
- Javascript DSP heerka tusaalaha ah: EQ, drive, hard clip, tanh saturation, bit-crush, compression/limiting, BS.1770-4 dhawaaqa sare iyo caadiyeynta ugu sarreysa
- Waxyaabaha la soo geliyo: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (ugu badnaan 300 MB / 10 daqiiqo)
- 7 qaabab dhoofinta (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), oo lagu daray xirmo ZIP ah oo 4 heer leh iyo isbarbardhigga 1600 × 1200 PNG
- Laba waddo oo demo ah oo la dhisay, isbarbardhigga A / B iyo tijaabooyinka DSP / dhoofinta otomaatiga ah

## Bilowga degdegga ah

Fur `index.html` ee Chrome / Edge 120+ ama booqo [demo nool] ((https://ztolh.github.io/zaomai-studio/).
Ku rid track ama dooro demo ah, dooran heerka, riix Start, isbarbardhig A / B iyo dhoofinta qaab aad dooratay.
Tijaabooyin otomaatig ah (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Shuruudaha

Browser casri ah (Chrome / Edge 120+ ayaa lagula talinayaa); dhoofinta OGG Opus waxay u baahan tahay Chromium oo leh WebCodecs AudioEncoder.

## Xogta

- Soo-saarku waa mid aad u sarreeya (-8 ilaa qiyaastii -4 LUFS), oo aad uga sarreeya muusikada caadiga ah ee qulqulaya: ku bilow mugga nidaamka ugu yar kana fogow fadhiyada dhegeysiga dheer.
- Codka waxaa lagu dejiyaa oo kaliya xusuusta tab-ka ee hada la isticmaalayo marna lama soo dhigin.

## Liisanka & Lacagta

Koodhka mashruuca ma laha rukhsad furan oo cad; lamejs / LAME waa LGPL-3.0 ⁇ eeg THIRD_PARTY_NOTICES.md.

---

Wixii faahfaahin dheeraad ah, sawirada shaashadda iyo dukumiintiyada buuxa ka eeg [QAADDIIQKA Shiinaha oo Fududahay](../../../README.md)

