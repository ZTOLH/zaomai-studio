[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB — Browser Loudness Blaster

Un generador purament estàtic, exclusivament per navegador de música fonada. Posa un tracte, tria un nivell d'intensitat i genera/exporta tot localment amb DSP en JavaScript. No hi ha backend, no hi ha pujades, no hi ha login — només obrir index.html.

## Característiques

- Quatre nivells d'escalada: Normal / Super / Pro Max / Firecracker Blast, orientats a -8.0 fins a -3.5 LUFS
- DSP en nivell de mostre pur en JavaScript: EQ, drive, clip forçat, saturació tanh, bit-crush, compressió/limitació, normalització de volum BS.1770-4 i de pic real
- Entrades: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (màxim 300 MB / 10 min)
- 7 formats d'exportació (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), més un paquet ZIP de 4 nivells i una imatge PNG de comparació de 1600×1200
- Dos tracts sintetitzats interns, comparació A/B i proves automàtiques de DSP/exportació

## Un començament ràpid

Obre `index.html` a Chrome o Edge 120+ o visita la [demo en directe](https://ztolh.github.io/zaomai-studio/).
Fes servir un track o tria una demo, selecciona un nivell, clau Start, compara A/B i exporta en el format que vulguis.
Proves automàtiques (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Requisits

Navegador modern (Chrome o Edge 120+ recomanat); l'export en OGG Opus requereix Chromium amb WebCodecs AudioEncoder.

## Notes

- L'output està mestre amb volum alt (-8 fins a uns -4 LUFS), molt superior al música normal de flux: comença amb el volum del sistema en mínim i evita sessions llargues amb headphones.
- L'audio es descompon només a la memòria de la pàgina actual i mai s'envia.

## Licència i crèdits

El codi del projecte no té llicència d'open source explícita; el bundled lamejs / LAME és LGPL-3.0 — veu-se al THIRD_PARTY_NOTICES.md.

---

Per més detalls, captures d'escrí i documentació completa, consulteu el [Completa lectura simplificada xinesa](../../../README.md)

