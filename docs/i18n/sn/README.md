[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Browser Loudness Blaster

A purely static, Browser chete ruzha mumhanzi jenareta. Kudonhedza munhangemutange, sarudzai simba pamwero, uye render / Export zvose munzvimbo ne JavaScript DSP. No backend, hapana uploads, hapana Login ⁇ chete kuvhura index.html.

## Zvinhu

- Nhanho ina dzekuwedzera: Normal / Super / Pro Max / Firecracker Blast, yakanangana ne -8.0 kusvika ku -3.5 LUFS
- Pure sampuli-level JavaScript DSP: EQ, dhiraivha, hard clip, tanh saturation, bit-crush, compression/limiting, BS.1770-4 loudness uye true peak normalization
- Input: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max 300 MB / 10 min)
- 7 ekisipoti zvinogona (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), ndinoiitawo 4-pamwero ZIP Bhandi uye 1600×1200 kuenzanisa PNG
- Mataki maviri akabatanidzwa-mukati ekufananidza, kuenzanisa A / B uye otomatiki DSP / ekutengesa kunze kwekuyedza

## Kutanga Nokukurumidza

Vhura `index.html` muChrome / Edge 120+ kana kushanyira [live demo](https://ztolh.github.io/zaomai-studio/).
Dhonza mumutsetse kana kusarudza demo, sarudza danho, tinya Start, enzanisa A / B uye kutumira kunze muhurongwa hwaunosarudza.
Kuedza kunoitwa zvoga (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Zvinodikanwa

Browser yemazuva ano (Chrome / Edge 120+ inokurudzirwa); OGG Opus kutumira kunoda Chromium neWebCodecs AudioEncoder.

## Mashoko

- Kubudiswa kunodzidziswa zvinonzwika (-8 kusvika ku -4 LUFS), zviri pamusoro pezvinoitika zvekufambisa mimhanzi: tanga nehurongwa hwehuwandu hwehuwandu uye usapedza nguva yakareba yemahedhifoni.
- Audio inongowanikwa chete mupfungwa yebhokisi riripo uye haisati yamboiswa.

## Zviremera & Credits

Project code haina pachena rakavhurika-source rezinesi; bundled lamejs / LAME ndiye LGPL-3.0 ⁇ ona THIRD_PARTY_NOTICES.md.

---

Kuti uwane mamwe mashoko, screenshots uye zvinyorwa zvizere, ona [Full Simplified Chinese README](../../../README.md)

