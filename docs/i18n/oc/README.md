[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Blaster de bruch del navigador

Un generador de musica purament estatic, sonque per un navigator. Baish dins una pista, escotar un nivèl d'intensitat e rendrar/exportar tot localament amb JavaScript DSP. Pas de backend, pas de subjèctes, pas de login ⁇ just obri index.html.

## Caracteristicas

- Quatre nivèls d'escalada: Normal / Super / Pro Max / Firecracker Blast, ciblant -8,0 a -3,5 LUFS
- DSP JavaScript pur de nivèl d'espròva: EQ, disqu, clip dur, saturacion tanh, bit-crush, compression/limitacion, BS.1770-4 sonoritat e normalizacion verai pic
- Enregistrament: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max 300 MB / 10 min)
- 7 formats d'exportacion (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), mai un paquet ZIP de 4 nivèls e una comparason PNG 1600×1200
- Doas pistas de demonstracion sintetizadas integradas, comparacion A/B e tests DSP/exportacion automatizats

## Començament rapid

Ouvre `index.html` en Chrome / Edge 120+ o visita la [demo en viu](https://ztolh.github.io/zaomai-studio/).
Introducir una pista o elegir una demo, seleccionar un nivèl, clicar en Iniciar, comparar A/B e exportar dins lo format que causís.
Ensenhaments automatizats (nòde 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Requèstas

Lo navigador modèrne (Chrome / Edge 120+ recomandat); l'exportacion OGG Opus demanda Chromium amb WebCodecs AudioEncoder.

## Notas

- La sortida es dominada en fòrt (-8 a gaireben -4 LUFS), fòrça superior a la musica de difusion normala: començar amb lo volum del sistèma al minim e evitar las longas sessions d'auriculars.
- L'audio es decodificat solament dins la memòria de l'objècte actual e mai cargat.

## Licéncia e credits

Lo còdi del projècte a pas de licéncia explícita open-source; lamejs / LAME en bundled es LGPL-3.0 ⁇ veire THIRD_PARTY_NOTICES.md.

---

Per mai de detalhs, caps d'escrans e documentacion complèta, véder lo [Completa README chinesa simplificada](../../../README.md)

