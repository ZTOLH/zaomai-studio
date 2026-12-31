[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Browser Loudness Blaster (Lautetat del navigador)

Un generator de musica sonor purament estatic, per navigador. Causir una pista, causir un nivèl d'intensitat, e renderizar/exporter tot localament amb JavaScript DSP. Pas de backend, pas de cargaments, pas de connexion ⁇ just open index.html.

## Caracteristicas

- Quatre nivèls de pujada: Normal / Super / Pro Max / Explosion de petard, ciblant -8.0 a -3.5 LUFS
- DSP de JavaScript pur: EQ, disc, hard clip, tanh saturation, bit-crush, compression/limitation, BS.1770-4 sonoritat e normalizacion del pic vertadièr
- Las intradas: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max 300 MB / 10 min)
- 7 formats d'exportacion (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), mai un paquet ZIP de 4 nivèls e una comparason 1600×1200 PNG
- Doas pistas de demonstracion sintetizadas, comparason A/B e tèst automatizat DSP/exportacion

## Començament rapid

Dobrir `index.html` dins Chrome / Edge 120+ o visitar la [demo en viu]
Puèi, podètz ajustar una pista o causir una mòstra, causir un nivèl, clicatz sus Començar, comparar A/B e exportar dins lo format que volètz.
Testes automatizat (nòde 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Requèstas

Modèrne navigador (Chrome / Edge 120+ recomandat); OGG Opus export demanda Chromium amb WebCodecs AudioEncoder.

## Notas

- La sortida es mestrejada fòrt (-8 a -4 LUFS), plan al dessús de la musica normala: començar amb lo volum del sistèma al minim e evitar de longas sesilhas d'auriculars.
- L'audio es decodat solament dins la memòria de l'onglet actual e jamai cargat.

## Licéncia e credits

Lo còde del projècte a pas de licéncia de font dobèrta; lamejs / LAME es LGPL-3.0 ⁇ veire THIRD_PARTY_NOTICES.md.

---

Per mai de detalhs, caps d'escrans e documentacion complèta, véder lo [Completa README chinesa simplificada](../../../README.md)

