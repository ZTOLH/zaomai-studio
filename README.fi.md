[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · **Suomi** · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# ZAOMAI LAB — Selaimen kovuuden generaattori

Täysin staattinen, vain selaimessa toimiva kovaa musiikkia tuottava generaattori. Pudota kappale sisään, valitse intensiteettitaso ja kaikki renderöinti sekä vienti tapahtuu paikallisesti JavaScript DSP:llä. Ei palvelinta, ei latauksia, ei kirjautumista — avaa vain index.html.

## Pääominaisuudet

- Neljä kasvavaa tasoa: Normal / Super / Pro Max / Ilotulitusräjähdys, tavoite -8,0 … -3,5 LUFS
- Puhdas näytepohjainen JavaScript DSP: EQ, drive, hard clip, tanh-kyllästys, bit-crush, kompressio/limiter, BS.1770-4-kuvuus ja true-peak-normalisointi
- Syöte: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (enint. 300 MB / 10 min)
- 7 vientimuotoa (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), lisäksi 4 tason ZIP-paketti ja 1600×1200-vertailu-PNG
- Kaksi sisäänrakennettua synteettistä demokappaletta, A/B-vertailu sekä automaattiset DSP-/vientitestit

## Pikakäynnistys

Avaa `index.html` Chromessa / Edgessä 120+ tai käy [live-esittelyssä](https://ztolh.github.io/zaomai-studio/).
Pudota kappale sisään tai valitse demo, valitse taso, klikkaa Start, vertaa A/B ja vie halvassa muodossa.
Automaattiset testit (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Järjestelmävaatimukset

Nykyaikainen selain (Chrome / Edge 120+ suositellaan); OGG Opus -vienti vaatii Chromiumin, jossa on WebCodecs AudioEncoder.

## Huomautukset

- Tulos on kovasti masteroitu (-8 noin -4 LUFS), paljon kovempi kuin tavallinen suoratoistomusiikki: aloita järjestelmän äänenvoimakkuus minimissä ja vältä pitkää kuulokkeiden käyttöä.
- Ääni dekoodataan vain nykyisen välilehden muistissa eikä sitä koskaan lähetetä.

## Lisenssi ja kiitokset

Projektikodilla ei ole nimenomaista avoimen lähdekoodin lisenssiä; mukana oleva lamejs / LAME on LGPL-3.0 — katso THIRD_PARTY_NOTICES.md.

---

Kaikki yksityiskohdat, kuvakaappaukset ja tekniset muistiinpanot löytyvät tiedostosta [Täydellinen kiinankielinen dokumentaatio](README.md)

