[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · **Français** · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB — générateur audio haute puissance dans le navigateur

Générateur de musique « explosif » entièrement statique et exécuté dans le navigateur. Déposez un morceau, choisissez un niveau : tout le DSP et l'export se font en local. Sans serveur, sans envoi, sans connexion — ouvrez index.html.

## Fonctionnalités principales

- Quatre niveaux progressifs : Normal / Super / Pro Max / Firecracker, de -8,0 à -3,5 LUFS
- DSP pur en JavaScript au niveau de l'échantillon : EQ, drive, hard clip, saturation tanh, bit-crush, comp/limiteur, mesure BS.1770-4 et normalisation vraie crête
- Entrées : MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max 300 Mo / 10 min)
- 7 formats d'export (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), ZIP des 4 niveaux et PNG comparatif 1600×1200
- Deux morceaux de démo synthétisés, comparaison A/B et tests automatisés

## Démarrage rapide

Ouvrez `index.html` dans Chrome / Edge 120+ ou la [démo en ligne](https://ztolh.github.io/zaomai-studio/).
Déposez un morceau ou choisissez une démo, sélectionnez un niveau, lancez le rendu, comparez A/B puis exportez.
Tests automatisés (Node 18+) :
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Prérequis

Navigateur moderne (Chrome / Edge 120+ conseillé) ; OGG Opus nécessite Chromium avec WebCodecs AudioEncoder.

## Notes

- Le rendu est masterisé très fort (-8 à environ -4 LUFS) : mettez d'abord le volume système au minimum et évitez les longues écoutes au casque.
- L'audio est décodé uniquement en mémoire dans l'onglet et n'est jamais envoyé à un serveur.

## Licence et crédits

Aucune licence open source explicite pour le code du projet ; lamejs / LAME est sous LGPL-3.0, voir THIRD_PARTY_NOTICES.md.

---

Pour tous les détails, captures et notes techniques, voir [Documentation complète en chinois](../../../README.md)
