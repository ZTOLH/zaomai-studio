[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Browser Loudness Blaster

A generator music oo si dabacsan, browser-ka kaliya. hoos u dhaji track ah, dooro heerka xoogga, iyo wax walba soo bandhigaan / dhoofinta meel la JavaScript DSP. No backend, uploads, login ⁇ kaliya fur index.html.

## Muuqaalada

- Afar heer oo sii kordhaya: Caadi / Super / Pro Max / Firecracker Blast, bartilmaameedka -8.0 ilaa -3.5 LUFS
- DSP JavaScript-ka heerka muunadda saafi ah: EQ, drive, clip adag, saturation tanh, bit-crush, compression/limitation, BS.1770-4 loudness iyo true peak normalization
- Wax soo saarka: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max 300 MB / 10 min)
- 7 qaababka dhoofinta (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), oo lagu daray 4 heer oo ah xirmo ZIP iyo PNG isbarbardhig 1600 × 1200
- Laba bandhigyo demo ah oo la isku daray, isbarbardhiga A / B iyo tijaabooyinka DSP / dhoofinta otomaatiga ah

## Bilowga degdegga ah

Fur `index.html` ee Chrome / Edge 120+ ama booqo [demo live](https://ztolh.github.io/zaomai-studio/).
Soo dejiso track ama dooro demo, dooran heerka, guji Start, isbarbardhig A / B iyo dhoofinta qaabka aad dooratay.
Tijaabada otomaatiga ah (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Shuruudaha

Browser casri ah (Chrome / Edge 120+ ayaa lagula talinayaa); OGG Opus dhoofinta waxay u baahan tahay Chromium oo leh WebCodecs AudioEncoder.

## Xogta

- Wax soo saarka waxaa lagu xakameynayaa codka sare (-8 ilaa qiyaastii -4 LUFS), oo aad uga sarreeya muusikada qulqulka caadiga ah: bilow mugga nidaamka ugu yaraan iyo ka fogaanshaha fadhiyada dhegta dheer.
- Codka waxaa lagu kala qaadaa kaliya xusuusta tab-ka hadda jira mana la soo dejin.

## Liisanka & Lacagta

Koodhka mashruuca ma laha liisan furan oo cad; lamejs / LAME waa LGPL-3.0 ⁇ arag THIRD_PARTY_NOTICES.md.

---

Wixii faahfaahin dheeraad ah, sawirada shaashadda iyo dukumiintiyada buuxa ka eeg [QAADDIIQKA Shiinaha oo Fududahay](../../../README.md)

