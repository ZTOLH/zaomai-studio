[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Browser Loudness Blaster དྲ་ཚིགས་ཀྱི་སྐད་ཤུགས་འཕར་མ་

ཚད་འཛིན་བྱེད་མ་ཐུབ་པའི་གླུ་དབྱངས་ཀྱི་བཟོ་སྐྲུན་འཕྲུལ་ཆས་ཤིག་ཡིན། སྒྲ་དབྱངས་ཀྱི་གོ་རིམ་འདེམས་དང་། ཤུགས་ཚད་འདེམས་དང་། JavaScript DSP ཅན་གྱིས་གནས་ཡུལ་ནང་གང་ཡོད་པར་འགྲེམ་སྤེལ་/ཕྱིར་ཚོང་བྱེད་ཐུབ། རྒྱབ་རྟེན་མེད་པ། སྣོན་ལེན་མེད་པ། འཛུལ་ཞུགས་མེད་པ། index.html ཁ་ཕྱེས་ན་ལེགས།

## ཁྱད་ཆོས་

- ཚད་གཞི་བཞི་ཡར་འཕེན་པ། Normal / Super / Pro Max / Firecracker Blast, དམིགས་གཏད་ -8.0 to -3.5 LUFS
- དཔེ་ཚད་གཙང་མ་ཡོད་པའི་ JavaScript DSP: EQ, drive, hard clip, tanh saturation, bit-crush, compression/limiting, BS.1770-4 loudness and true-peak normalization
- ནང་འཇུག་བྱེད་ལམ་: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (དུས་ཡུན་སྐར་མ་ ༡༠ སྟེང་ ༣༠༠ MB)
- ཕྱིར་བསྐྱོད་རྣམ་པ་བདུན་ (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF) བསྡོམས་ ZIP ཐབས་ཤེས་བཞི་དང་ 1600×1200 སྣ་ཚོགས།
- སྦྲེལ་ཡོད་པའི་གློག་བརྙན་གཉིས་དང་། A/B བལྟ་བཤལ་དང་ DSP/Export ཐབས་བྱུས་ལག་བསྟར་བྱས་པ།

## མྱུར་དུ་འགོ་འཛུགས་

Chrome/Edge 120+ ནང་ `index.html` སྒོ་འབྱེད་བྱེད་ ཡང་ན་ [live demo] ((https://ztolh.github.io/zaomai-studio/) བལྟ་བ།
སྒྲ་དབྱངས་ཤིག་འདེམས་དང་། ཡང་ན་དཔེ་སྒྲོམ་ཞིག་འདེམས་དང་། ཚད་གཞི་འདེམས་དང་། ཐོག་མར་གདམ་ཁ་བྱོས། A/B འདྲ་འགྲིག་བྱས་རྗེས་ཁྱོད་ཀྱིས་འདེམས་པའི་རྣམ་པ་ནང་ཕྱིར་ཐོན་བྱེད་རྒྱུ།
རང་བཞིན་བརྟག་ཐབས། (Node 18+)
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## དགོས་མཁོ་

དེང་རབས་ཀྱི་དྲ་ཚིགས་ (Chrome/Edge 120+ recommended); OGG Opus ཕྱིར་ཐོན་བྱེད་སྐབས་ Chromium དང་ WebCodecs AudioEncoder དགོས་མཁོ་ཡོད།

## གྲོས་ཆོད།

- ཤུགས་ཚད་མཐོ་ཤོས་ནི་ -༨ དང་ -༤ བར་ཡིན། སྒྲ་རྒྱུན་ལས་མང་བ་འདུག སྒྲ་ཚད་ཉུང་མཐར་གཏོང་ནས་འགོ་བརྩམས་ཏེ་མགོ་ཀློག་རིང་པོ་མི་གཏོང་དགོས།
- སྒྲ་ནི་ད་ལྟའི་ཨེབ་རྟ་ཀྱི་དྲན་པའི་ནང་ཁོ་ནར་ཁ་བསྒྱུར་བྱེད་པ་དང་དེ་ཡར་བསྐྱོད་ནམ་ཡང་མི་བྱེད།

## ལག་ཁྱེར་དང་ཁེ་དོན།

ལས་འགུལ་གྱི་ཨང་ཡིག་ལ་ཁ་ཕྱེ་མཉེན་ཆས་ཀྱི་ལག་ཁྱེར་མེད་པ། lamejs/LAME འདི་ LGPL-3.0 ⁇ ལྟོས་ THIRD_PARTY_NOTICES.md

---

རྒྱས་བཤད་དང་བརྙན་འཕྲིན། ཡིག་ཆ་ཆ་ཚང་། [རྒྱ་ཡིག་གི་ལྷག་འཕྲོས་ཆ་ཚང་](../../../README.md)

