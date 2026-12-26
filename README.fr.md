[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · **Français** · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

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

Pour tous les détails, captures et notes techniques, voir [Documentation complète en chinois](README.md)
