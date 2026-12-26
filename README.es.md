[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · **Español** · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# ZAOMAI LAB — generador de audio potente en navegador

Generador de música de máximo volumen totalmente estático y exclusivo del navegador. Arrastra una canción, elige un nivel y todo el DSP y la exportación ocurren en local. Sin backend, sin subidas, sin inicio de sesión: abre index.html.

## Funciones principales

- Cuatro niveles crecientes: Normal / Super / Pro Max / Firecracker, con targets de -8,0 a -3,5 LUFS
- DSP puro en JavaScript a nivel de muestra: EQ, drive, hard clip, saturación tanh, bit-crush, compresión/limitación, medición BS.1770-4 y normalización a true peak
- Entradas: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (máx. 300 MB / 10 min)
- 7 formatos de exportación (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), ZIP de los 4 niveles y PNG comparativo de 1600×1200
- Dos pistas de demostración sintetizadas, comparación A/B y pruebas automáticas

## Inicio rápido

Abre `index.html` en Chrome / Edge 120+ o visita la [demo en línea](https://ztolh.github.io/zaomai-studio/).
Arrastra una pista o elige una demo, selecciona el nivel, pulsa Iniciar, compara A/B y exporta.
Pruebas automáticas (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Requisitos

Navegador moderno (Chrome / Edge 120+ recomendado); OGG Opus requiere Chromium con WebCodecs AudioEncoder.

## Notas

- La salida está masterizada a un volumen muy alto (-8 a unos -4 LUFS): baja el volumen del sistema al mínimo antes de escuchar y evita sesiones largas con auriculares.
- El audio solo se decodifica en la memoria de la pestaña y nunca se sube a ningún servidor.

## Licencia y créditos

El código del proyecto no especifica licencia open source; lamejs / LAME es LGPL-3.0, ver THIRD_PARTY_NOTICES.md.

---

Para detalles completos, capturas y notas técnicas, consulte [Documentación completa en chino](README.md)
