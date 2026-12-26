[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB - Browser Loudness Blaster

Ur c'hrouer sonerezh statik, furcher hepken. Lakaat a ra ur roudenn, dibab ul live ledander ha treiñ/ezporzhiañ pep tra dre ar vro gant JavaScript DSP. N'eus ket ezkeriadur ebet, n'eus enkargañ ebet, ne vez ket ereet — digorit index.html hepken.

## Perzhioù

- Pevar live a-us: Reoliek / Super / Pro Max / Trec'hfeur, da zibab etre -8.0 ha -3.5 LUFS
- DSP JavaScript live-standilhon pur: EQ, drive, clip hard, tanh saturation, bit-crush, compression/limiting, BS.1770-4 loudness ha true-peak normalization
- Enkasoù: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (300 Mo uhelañ / 10 mun)
- 7 mentrezh ezporzhiañ (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), ha gant ur c'harned ZIP a 4 live hag un dasparzhadur PNG 1 600 × 1200
- Daou loabr diskouezadur sintet enframmet, par da A/B ha testenioù DSP/ezporzh emgefreek

## Loc' hañ buan

Digeriñ `index.html` e Chrome / Edge 120+ pe mont da welet an [live demo](https://ztolh.github.io/zaomai-studio/).
Lakaat ur roudenn pe dibab un diskouezadeg, diuzañ ul live, klikañ war Degemer, parkañ A/B hag ezporzhiañ er mentrezh a ziuzet.
& Testoù emgefreek (Klom 18+) & # 160;:
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Reoù ret

Furcher modern (Chrome / Edge 120+ aes da gaout); ezporzh OGG Opus a c'houlenn Chromium gant WebCodecs AudioEncoder.

## Notenn

- An ezkas a zo masteret gant ur son uhel (-8 betek -4 LUFS), muioc'h eget ar c'heflusker sonerezh reizhiad: degemerit gant an nerzh dre zigresk hag evitit dalc'hoù hir eus ho kavezon.
- Dikodet eo an audio e-barzh memor ar vevennig red hepken ha n'eo ket bet ezkarget.

## Aotre & titouroù

Ur pennad La Fontaine zo ivez, gant an anv-badez latin La Fontaines. (fr) Lec'hienn ofisiel ar gumun

---

Evit muioc'h a munudoù, skramm-lastez ha teuliadur leun, gwelit ar [README Sinaek eeunaet](../../../README.md)

