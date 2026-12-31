[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB — Lub Web Browser Loudness Blaster

Ib tug dawb huv static, browser-only suab paj nruag generator. Drop hauv ib lub track, xaiv ib qhov siab ntawm intensity, thiab render / export txhua yam nyob rau hauv zos nrog JavaScript DSP. Tsis backend, tsis uploading, tsis login — tsuas qhib index.html.

## Cov yam ntxwv

- Peb theem nce: Normal / Super / Pro Max / Firecracker Blast, tsom rau -8.0 txog -3.5 LUFS
- Pure sample-level JavaScript DSP: EQ, tsav, hard clip, tanh saturation, bit-crush, compression / limiting, BS.1770-4 loudness thiab true-peak normalization
- Nws muaj peev xwm ua si ntau hom ntawv tawm tswv yim xws li MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (ntawm 300 MB / 10 min)
- 7 export formats (WAV 16/24 / 32f, MP3, FLAC, OGG Opus, AIFF), ntxiv rau ib tug 4-txoj kev ZIP bundle thiab a 1.600 × 1200 sib piv PNG
- Ob built-in synthesized demo tracks, A / B sib piv thiab automated DSP / export kev kuaj

## Ntxiv mus

Nrhiav `index.html` hauv Chrome / Edge 120+ los yog mus saib [live demo] (https://ztolh.github.io/zaomai-studio/).
Drop hauv ib lub suab los yog xaiv ib tug demo, pick a level, nias Start, piv A / B thiab export nyob rau hauv koj xaiv hom ntawv.
Kev kuaj ua haujlwm (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Cov kev xav tau

Cov neeg siv lub vev xaib tam sim no (Chrome / Edge 120+ pom zoo); OGG Opus xa tawm xav tau Chromium nrog WebCodecs AudioEncoder.

## Nqe

- Output yog mastered loj (-8 txog -4 LUFS), nyob deb ntawm qhov zoo li qub streaming suab paj nruag: pib nrog lub system volume rau tsawg kawg thiab tiv thaiv ntev headphone sessions.
- Cov suab yog decoded tsuas nyob rau hauv lub nco ntawm tam sim no tab thiab tsis tau uploaded.

## Daim ntawv tso cai & Credits

Project code muaj tsis muaj explicit open-source license; bundled lamejs / LAME yog LGPL-3.0 — saib THIRD_PARTY_NOTICES.md.

---

Rau ntau yam ntxiv, screenshots thiab tag nrho cov ntaub ntawv, saib [Full Simplified Chinese README](../../../README.md)

