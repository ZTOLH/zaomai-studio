[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB — Ggo-ndza Zzit-ke

Browser gge 100% static 「zaomai」 ngagge bbu-tso. Nga-ggo lox, ndo-zyx zzyx, local DSP gge bbu, ap-lox; backend ap-ho, upload ap-ho, login ap-ho, index.html nyip box zo.

## Sse-zhybbu

- Nyip ndo-zyx: Normal / Super / Pro Max / Firecracker, loudness -8.0 gge -3.5 LUFS
- Pure JavaScript sample-level DSP: EQ, drive, hard clip, tanh saturation, bit crush, compressor/limiter, BS.1770-4 ndo gge peak normalization
- MP3/WAV/FLAC/OGG/M4A/AAC/Opus/AIFF/WebM, 300 MB gge 10 minit zza
- Nyip export (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), nyip ndo-zyx ZIP, 1600×1200 PNG
- Real-time nga-ggo nyip, A/B ndo-tso gge aplyt format tso

## Hxep-zzit ap-zyx

`index.html` zo (Chrome / Edge 120+) ba [online mox-zo](https://ztolh.github.io/zaomai-studio/).
Nga-ggo lox ba example zzyx, ndo-zyx zo, 「开始炸麦」 zo, A/B hxep, ap-lox.
Tso-zyx (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Ap-dzu sse

Browser ndo (Chrome / Edge 120+); OGG Opus Chromium + WebCodecs AudioEncoder dzu.

## Zzit-mo

- Ap-lox nga-ggo ggo-ndza: -8 gge -4 LUFS, hxep nyip system volume la, nyip mox ap-ho.
- Audio tab memory gge zza, ap-ke.

## Bbu-la gge ndo

Code gge bbu-la ap-ho; lamejs / LAME LGPL-3.0, THIRD_PARTY_NOTICES.md hxep.

---

Bahu zzit-mo, ap-zo lox gge zzit-hmo, hxep: [Nuosu-ndza Zzit-hmo README](../../../README.md)

