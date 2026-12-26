[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · **Deutsch** · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# ZAOMAI LAB — Browser-Lautstärke-Generator

Ein rein statischer, ausschließlich im Browser laufender Generator für extrem laute Musik. Titel hineinziehen, Stufe wählen — DSP und Export laufen komplett lokal. Kein Backend, kein Upload, kein Login: einfach index.html öffnen.

## Hauptfunktionen

- Vier steigende Stufen: Normal / Super / Pro Max / Firecracker, Ziel-Lautstärke -8,0 bis -3,5 LUFS
- Reines JavaScript-DSP auf Sample-Ebene: EQ, Drive, Hard Clip, tanh-Sättigung, Bit-Crush, Kompressor/Limiter, BS.1770-4-Messung und True-Peak-Normalisierung
- Eingaben: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max. 300 MB / 10 Min.)
- 7 Exportformate (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), ZIP aller vier Stufen und 1600×1200-Vergleichs-PNG
- Zwei integrierte synthetische Demo-Titel, A/B-Vergleich und automatisierte Tests

## Schnellstart

Öffne `index.html` in Chrome / Edge 120+ oder nutze die [Online-Demo](https://ztolh.github.io/zaomai-studio/).
Titel hineinziehen oder Demo wählen, Stufe auswählen, starten, A/B vergleichen und exportieren.
Automatisierte Tests (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Systemanforderungen

Moderner Browser (Chrome / Edge 120+ empfohlen); OGG Opus erfordert Chromium mit WebCodecs AudioEncoder.

## Hinweise

- Die Ausgabe ist mit -8 bis ca. -4 LUFS deutlich lauter als normale Streaming-Musik: Systemlautstärke zuerst auf Minimum stellen und langes Hören mit Kopfhörern vermeiden.
- Audio wird nur im Speicher des aktuellen Tabs dekodiert und nie hochgeladen.

## Lizenz und Nachweise

Für den Projektcode ist keine explizite Open-Source-Lizenz angegeben; lamejs / LAME steht unter LGPL-3.0, siehe THIRD_PARTY_NOTICES.md.

---

Alle Details, Screenshots und technische Hinweise finden Sie in [Vollständige chinesische Dokumentation](README.md)
