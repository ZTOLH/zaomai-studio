[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB — Browser Loudness Blaster

Un generadore ar gweled ar brezhoneg, ar brezhoneg. Drogad ar gweled, koum ar niver, eus ar gweled ar gweled ar gweled. Zot ar gweled, zot ar gweled, zot ar gweled — just open index.html.

## Perzhioù

- Bar eus ar gweled: Normal / Super / Pro Max / Firecracker Blast, koum -8.0 eus -3.5 LUFS
- Gweled ar gweled ar gweled ar gweled: EQ, drive, hard clip, tanh saturation, bit-crush, compression/limiting, BS.1770-4 ar gweled eus ar gweled ar gweled
- Gweled: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max 300 MB / 10 min)
- 7 gweled ar gweled (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), plus un bundel ar gweled ar gweled eus un PNG ar gweled 1600×1200
- Deu gweled ar gweled ar gweled, A/B koum eus ar gweled ar gweled ar gweled

## Loc' hañ buan

Ouzhenn `index.html` an Chrome / Edge 120+ a zo ar [demo live](https://ztolh.github.io/zaomai-studio/).
Drogou e track, e c'hoz un demo, e choch e nivel, klick "Start", e compare A/B e exportez e format evez evez.
Gwirioù automatik (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Reoù ret

Browser modern (Chrome / Edge 120+ a zo ar gweled); e export OGG Opus e c'hoz Chromium a WebCodecs AudioEncoder.

## Notenn

- E output e noz e kouez (-8 e kouez -4 LUFS), e bann e normal e muzik stream: dwezh e volume e sistem e minimum e evit e session e long e headphone.
- E audio e dekodat e vez e mèm e tab e n'arre e kloz.

## Aotre & titouroù

E kouez e projech e noz e licence e open-source; e lamejs / LAME e c'hoz LGPL-3.0 — kouez THIRD_PARTY_NOTICES.md.

---

Evit muioc'h a munudoù, skramm-lastez ha teuliadur leun, gwelit ar [README Sinaek eeunaet](../../../README.md)

