[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · **Português** · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# ZAOMAI LAB — gerador de áudio potente no navegador

Um gerador de música de volume extremo totalmente estático e exclusivo do navegador. Arraste uma faixa, escolha um nível e todo o DSP e a exportação acontecem localmente. Sem backend, upload ou login — basta abrir index.html.

## Recursos principais

- Quatro níveis crescentes: Normal / Super / Pro Max / Firecracker, com alvos de -8,0 a -3,5 LUFS
- DSP puro em JavaScript por amostra: EQ, drive, hard clip, saturação tanh, bit-crush, compressão/limitador, medição BS.1770-4 e normalização por pico verdadeiro
- Entradas: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (máx. 300 MB / 10 min)
- 7 formatos de exportação (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), ZIP com os 4 níveis e PNG comparativo 1600×1200
- Duas faixas de demonstração sintetizadas, comparação A/B e testes automatizados

## Início rápido

Abra `index.html` no Chrome / Edge 120+ ou acesse a [demonstração online](https://ztolh.github.io/zaomai-studio/).
Arraste uma faixa ou escolha uma demo, selecione o nível, clique em iniciar, compare A/B e exporte.
Testes automatizados (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Requisitos

Navegador moderno (Chrome / Edge 120+ recomendado); OGG Opus exige Chromium com WebCodecs AudioEncoder.

## Observações

- A saída é masterizada bem alta (-8 a cerca de -4 LUFS): comece com o volume do sistema no mínimo e evite sessões longas de fone de ouvido.
- O áudio é decodificado apenas na memória da aba e nunca é enviado a servidores.

## Licença e créditos

O código do projeto não especifica licença open source; lamejs / LAME é LGPL-3.0, veja THIRD_PARTY_NOTICES.md.

---

Para detalhes completos, capturas de tela e notas técnicas, consulte [Documentação completa em chinês](README.md)
