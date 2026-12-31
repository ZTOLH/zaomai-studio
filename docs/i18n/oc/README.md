[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB — Blaster de votz del navigador

Un generator de musica fòrta purament estatic, solament pel navigador. Picatz una pista, causissètz un nivèl d'intensitat, e rendutz/exportatz tot localament amb JavaScript DSP. Pas de fons, pas de mandats, pas de connexion — dobrissètz pas que index.html.

## Caracteristicas

- Quatre nivèls en escalada: Normal / Super / Pro Max / Petarda Blast, ciblant -8,0 a -3,5 LUFS
- JavaScript DSP de nivèl de mòstra pur: EQ, disc, clip dur, saturacion tanh, bit-crush, compression/limitacion, votz BS.1770-4 e normalizacion de pic vertadièr
- Entradas: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max 300 Mo / 10 min)
- 7 formats d'exportacion (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), mai un paquet ZIP de 4 nivèls e un PNG de comparason 1600×1200
- Doas pistas de demo sintetizadas incorporadas, comparason A/B e tèsts DSP/exportacion automatizats

## Començament rapid

Dobritz `index.html` dins Chrome / Edge 120+ o visitatz la [demo en dirècte](https://ztolh.github.io/zaomai-studio/).
Picatz una pista o causissètz una demo, causissètz un nivèl, clicatz sus Començar, comparatz A/B e exportatz dins lo format causit.
Pròvas automatizadas (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Requèstas

Navigador modèrne (Chrome / Edge 120+ recomandat); L'exportacion OGG Opus demanda Chromium amb WebCodecs AudioEncoder.

## Notas

- La sortida es mestrejada fòrt (-8 a aperaquí -4 LUFS), fòrça al dessús de la musica en flux normala: començatz amb lo volum del sistèma al minimum e evitatz de sesilhas d'auriòlas longas.
- L'àudio es decodat sonque dins la memòria de l'onglet actual e jamai enviat.

## Licéncia e credits

Lo còde del projècte a pas cap de licéncia de còde dobèrt explicita; bundled lamejs / LAME es LGPL-3.0 — veire THIRD_PARTY_NOTICES.md.

---

Per mai de detalhs, caps d'escrans e documentacion complèta, véder lo [Completa README chinesa simplificada](../../../README.md)

