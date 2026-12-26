[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · **Italiano** · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# ZAOMAI LAB — generatore audio ad alto volume nel browser

Un generatore musicale a volume estremo completamente statico e solo browser. Trascina un brano, scegli un livello: tutto il DSP e l'esportazione avvengono in locale. Nessun backend, upload o login: apri index.html.

## Funzionalità principali

- Quattro livelli crescenti: Normal / Super / Pro Max / Firecracker, con target da -8,0 a -3,5 LUFS
- DSP puro in JavaScript a livello di campione: EQ, drive, hard clip, saturazione tanh, bit-crush, compressore/limitatore, misura BS.1770-4 e normalizzazione true peak
- Input: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max 300 MB / 10 min)
- 7 formati di esportazione (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), ZIP dei 4 livelli e PNG comparativo 1600×1200
- Due brani demo sintetizzati, confronto A/B e test automatici

## Avvio rapido

Apri `index.html` in Chrome / Edge 120+ oppure usa la [demo online](https://ztolh.github.io/zaomai-studio/).
Trascina un brano o scegli una demo, seleziona il livello, avvia, confronta A/B ed esporta.
Test automatici (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Requisiti

Browser moderno (Chrome / Edge 120+ consigliato); OGG Opus richiede Chromium con WebCodecs AudioEncoder.

## Note

- L'output è masterizzato molto forte (-8 circa -4 LUFS): porta prima il volume di sistema al minimo ed evita lunghe sessioni con le cuffie.
- L'audio viene decodificato solo nella memoria della scheda e non viene mai caricato su server.

## Licenza e crediti

Il codice del progetto non dichiara una licenza open source esplicita; lamejs / LAME è LGPL-3.0, vedi THIRD_PARTY_NOTICES.md.

---

Per dettagli completi, screenshot e note tecniche, consultare [Documentazione completa in cinese](README.md)
