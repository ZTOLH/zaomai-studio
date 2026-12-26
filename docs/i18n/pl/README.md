[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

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

Szczegóły, zrzuty ekranu i uwagi techniczne znajdziesz w [Pełna dokumentacja po chińsku](../../../README.md)

