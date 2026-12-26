[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · **Português** · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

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

Para detalhes completos, capturas de tela e notas técnicas, consulte [Documentação completa em chinês](../../../README.md)
