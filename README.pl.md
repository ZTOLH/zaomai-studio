[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · **Polski** · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# ZAOMAI LAB — Generator głośnej muzyki w przeglądarce

W pełni statyczny generator głośnej muzyki działający wyłącznie w przeglądarce. Upuść utwór, wybierz poziom intensywności, a cały rendering i eksport odbywa się lokalnie przez DSP w JavaScript. Bezserwerowy, bez przesyłania plików, bez logowania — wystarczy otworzyć index.html.

## Główne funkcje

- Cztery narastające poziomy: Normal / Super / Pro Max / Wybuch Petardy, celowane od -8,0 do -3,5 LUFS
- Czyste DSP na poziomie próbek w JavaScript: EQ, drive, hard clip, nasycenie tanh, bit-crush, kompresja/limiting, głośność BS.1770-4 i normalizacja true-peak
- Wejście: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (maks. 300 MB / 10 min)
- 7 formatów eksportu (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), plus pakiet ZIP z 4 poziomami i obraz porównawczy PNG 1600×1200
- Dwa wbudowane syntezowane utwory demonstracyjne, porównanie A/B oraz automatyczne testy DSP/eksportu

## Szybki start

Otwórz `index.html` w Chrome / Edge 120+ lub odwiedź [wersję online](https://ztolh.github.io/zaomai-studio/).
Upuść utwór lub wybierz demo, wybierz poziom, kliknij Start, porównaj A/B i wyeksportuj w wybranym formacie.
Testy automatyczne (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Wymagania systemowe

Nowoczesna przeglądarka (zalecane Chrome / Edge 120+); eksport OGG Opus wymaga Chromium z WebCodecs AudioEncoder.

## Uwagi

- Wyjście jest głośno zmasterowane (-8 do ok. -4 LUFS), znacznie głośniejsze niż zwykła muzyka streamingowa: zacznij od minimalnej głośności systemowej i unikaj długiej pracy na słuchawkach.
- Audio jest dekodowane wyłącznie w pamięci bieżącej karty i nigdy nie jest wysyłane.

## Licencja i autorstwo

Kod projektu nie ma jawnej licencji open source; dołączony lamejs / LAME jest LGPL-3.0 — zob. THIRD_PARTY_NOTICES.md.

---

Szczegóły, zrzuty ekranu i uwagi techniczne znajdziesz w [Pełna dokumentacja po chińsku](README.md)

