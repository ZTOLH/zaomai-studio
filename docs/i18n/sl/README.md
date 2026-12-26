[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Blaster za glasnost brskalnika

Čisto statični, glasen glasbeni generator samo v brskalniku. Vnesite sled, izberite raven intenzitete in vse lokalno prenesejte / izvozite z JavaScript DSP. Brez backenda, brez naložbe, brez prijave ⁇ odprite index.html.

## Značilnosti

- Štirje stopnje: Normal / Super / Pro Max / Firecracker Blast, ciljanje -8.0 do -3.5 LUFS
- DSP za JavaScript na ravni vzorca: EQ, pogon, trdi klip, nasičenost tanh, bit-crush, stiskanje/mejitev, glasnost BS.1770-4 in normalizacija vrha
- Vstopki: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (maksimalno 300 MB / 10 min)
- 7 izvoznih oblik (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), plus paket z naslovom na 4 ravneh in PNG primerjavo 1600×1200
- Dve vgrajeni sintetični demo sledi, primerjanje A/B in avtomatizirani testovi DSP/izvoz

## Hitro začetek

Odpri `index.html` v Chrome / Edge 120+ ali obišči [live demo](https://ztolh.github.io/zaomai-studio/).
Vnesite sled ali izberite demo, izberete raven, kliknite Začetek, primerjate A/B in izvozite v izbrani obliki.
Avtomatski preskusi (node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Zahteve

Sodobni brskalnik (preporočljivo Chrome / Edge 120+); izvoz OGG Opus zahteva Chromium z WebCodecs AudioEncoderjem.

## Opombe

- Izhod je obvladovan glasno (-8 do približno -4 LUFS), kar je daleč nad normalno streimsko glasbo: začnite z najmanjšo sistemsko glasnostjo in se izogibate dolgim zaslišanjem slušalk.
- Avdio se dekodira samo v pomnilniku trenutne zabeleži in nikoli ne nadgrajuje.

## Licenca in krediti

Projektni kod nima izrecne licence odprtega vira; združeni lamejs / LAME je LGPL-3.0 ⁇ glej THIRD_PARTY_NOTICES.md.

---

Za več podrobnosti, zaslone in celotno dokumentacijo glejte [Celotna preprosta kitajska README](../../../README.md)

