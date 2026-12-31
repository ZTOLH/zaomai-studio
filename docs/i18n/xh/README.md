[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Isikhangeli Loudness Blaster

Umvelisi womculo onomsindo ongasebenziyo, osetyenziswa ngumkhangeli-ndlela kuphela. Faka ingoma, ukhethe inqanaba lobunzulu, kwaye wenze/ukhuphe yonke into ngokwasekhaya ngeJavaScript DSP. Akukho backend, akukho ukulayisha, akukho kungena ⁇ vula nje i-index.html.

## Iimpawu

- Amanqanaba amane anyukayo: Eqhelekileyo / Super / Pro Max / Ukuqhuma kweFirecracker, ekujoliswe kuyo -8.0 ukuya kwi-3.5 LUFS
- Inqanaba lesampulu elicocekileyo leJavaScript DSP: EQ, drive, hard clip, tanh saturation, bit-crush, compression/limiting, BS.1770-4 loudness and true-peak normalization
- Ukungenisa: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (ubuninzi be-300 MB / 10 min)
- Iifomathi ezisi-7 zokuthumela ngaphandle (i-WAV 16/24/32f, i-MP3, i-FLAC, i-OGG Opus, i-AIFF), kunye neqela le-4-level ye-ZIP kunye ne-1600 × 1200 yokuthelekisa i-PNG
- Iingoma ezimbini ezihlanganisiweyo ezenziwe nge-demo, ukuthelekiswa kwe-A / B kunye novavanyo oluzenzekelayo lwe-DSP / lokuthumela ngaphandle

## Qalisa Ngokukhawuleza

Vula i-`index.html` kwi-Chrome / Edge 120+ okanye undwendwele [idemo ephilayo] ((https://ztolh.github.io/zaomai-studio/).
Faka ingoma okanye ukhethe idemo, khetha inqanaba, cofa u-Qala, uthelekise iA/B uze uthumele ifomathi oyikhethileyo.
Uvavanyo oluzenzekelayo (iNode 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Iimfuno

Isikhangeli sangoku (i-Chrome / i-Edge 120+ iyacetyiswa); I-OGG Opus yokuthumela ngaphandle ifuna iChromium eneWebCodecs AudioEncoder.

## Amanqaku

- Imveliso ilawulwa ngokuvakalayo (-8 ukuya malunga ne-4 LUFS), ngaphezulu komculo oqhelekileyo wokuhambisa: qala ngomthamo wenkqubo ubuncinci kwaye uphephe iiseshoni ze-headphone ezinde.
- I-audio ihlaziywa kuphela kwimemori yethebhu yangoku kwaye ayifakwanga.

## Iilayisensi & iikhredithi

Ikhowudi yeprojekthi ayinayo ilayisensi yomthombo ovulekileyo; i-lamejs / i-LAME edibeneyo yi-LGPL-3.0 ⁇ jonga THIRD_PARTY_NOTICES.md.

---

Ukuze ufumane iinkcukacha ezingakumbi, imifanekiso yesikrini kunye namaxwebhu apheleleyo, bona [INDLELA Yokufunda IsiTshayina EYONKE](../../../README.md)

