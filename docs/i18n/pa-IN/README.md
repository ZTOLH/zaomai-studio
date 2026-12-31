[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB — Browser Loudness Blaster

ਪੂਰੀ ਸਟੈਟਿਕ, ਬਰੌਵਰ-ਸਿਰਜਿਤ ਲੋਅ ਮਿਊਜਿਕ ਜਨਰੇਟਰ। ਇੱਕ ਟ੍ਰੈਕ ਡਿਪਲੋਟ ਕਰੋ, ਇੰਟੈਂਸਿਟੀ ਸੱਥੀ ਚੁਨੋ, ਅਤੇ ਸਾਰੇ ਚੀਜ਼ਾਂ ਲੋਕਲ ਵਿੱਚ ਜਾਵੇਗੀ ਜਾਂਦੀ ਹੈ ਜਾਂਦੀ ਹੈ। ਬੈਕਐਂਡ, ਅਪਲੋਡ, ਲੋਗਇਨ — ਸਿਰਫ ਇੰਡੈਕਸ.html ਖੋੋ

## ਵਿਸ਼ੇਸ਼ਤਾਵਾਂ

- ਚਾਰ ਉਤਾਰਦਾ ਸਮੂਹ: ਨਰਮ / ਸੁਪਰ / ਪ੍ਰੋ ਮੇਕਸ / ਫ਼ਾਈਰਕਰੇਕਰ ਬਲਸਟ, -8.0 ਤੋਂ -3.5 LUFS ਲਈ
- ਪੁਰਨ ਸੈਮਪਲ-ਲੇਵਲ ਜਾਵਾਸਕ੍ਰਿਪਟ DSP: EQ, drive, hard clip, tanh saturation, bit-crush, compression/limiting, BS.1770-4 loudness ਅਤੇ true-peak normalization
- ਇਨਪੁਟ: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (ਮਾਖ 300 MB / 10 min)
- 7 ਏਕਾਂਤਿਕ ਫਾਰਮੇਟ (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), ਪਲੱਸ 4-ਸੱਥੀ ZIP ਬੰਦ ਅਤੇ 1600×1200 ਤੁਲਨਾ PNG
- ਦ

## ਜਲਦੀ ਸ਼ੁਰੂ ਕਰੋ

`index.html` ਨੂੰ Chrome / Edge 120+ ਵਿੱਚ ਖੋੋ ਜਾਂ [ਜੀਵਨ ਦੇਮੋ](https://ztolh.github.io/zaomai-studio/) ਵਿੱਚ ਜਾਓ।
ਇੱਕ ਟਰੈਕ ਡਪ ਕਰੋ ਜਾਂ ਇੱਕ ਦੇਮੋ ਚੁਨੋ, ਸੁੰਘਾਤ ਲੈ ਲੈਣ, "ਸਟਾਰਟ" ਪ੍ਰਤੀ ਕਰੋ, A/B ਨੂੰ ਤੁਲਨਾ ਕਰੋ ਅਤੇ ਆਪਣੇ ਚੁਨੇ ਗਏ ਫਰਮੈਟ ਵਿੱਚ ਏਕਾਂਤ ਕਰੋ।
ਸੰਖਿਤ ਟੈਸਟ (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## ਲੋੜਾਂ

ਮੌਜੂਦਾ ਬਰੌਵਰ (Chrome / Edge 12ਹੁਨਾ 120+ ਸਭ ਲਈ ਸਿਫਾਰਸ਼); OGG Opus ਏਕਾਂਤ ਚਰਚਾ ਲਈ Chromium ਵਿੱਚ WebCodecs AudioEncoder ਦੀ ਜ਼ਰੂਰਤ ਹੈ।

## ਨੋਟਸ

- ਆਊਡੀਓ ਮਾਸਟਰ ਕੀਤਾ ਗਿਆ (−8 ਤੋਂ ਲੱਗਪੰਪ ਪ੍ਰਤੀ -4 LUFS) ਜੋ ਸਾਮਾਨ ਸਟਰੀਮ ਮੁਕਤੀਆਂ ਤੋਂ ਬਹੁਤ ਉੱਪਰ ਹੈ: ਸਿਸਟਮ ਵੋਲ੍ਯੂਮ ਨੂੰ ਨਿਊਨਤਮ ਪ੍ਰਤੀ ਕਰੋ ਅਤੇ ਲੰਬੇ ਹੈੱਡਫਾਨ ਸੀਜ਼ਾਂ ਨੂੰ ਬਿਨਾਂ ਕੁਝ ਨਹੀਂ ਕਰੋ।
- ਆਊਡੀਓ ਮਾਤਰਾ ਹੀ ਵਰਤਮਾਨ ਟੈਬ ਦੇ ਮੈਮੋਰੀ ਵਿੱਚ ਅਤੇ ਕਦੇ ਭੇਜਿਆ ਜਾਂਦਾ ਹੈ।

## ਲਾਇਸੈਂਸ ਅਤੇ ਕ੍ਰੈਡਿਟ

ਪ੍ਰੋਜੈਕਟ ਕੋਡ ਵਿੱਚ ਸਪ੍ਰੈਟ ਲਾਇਸੈਂਸ ਨਹੀਂ; ਬੰਦ ਕੀਤਾ ਗਿਆ lamejs / LAME ਲਗਭਗ LGPL-3.0 — ਦੇਖੋ THIRD_PARTY_NOTICES.md।

---

ਵਧੇਰੇ ਜਾਣਕਾਰੀ, ਸਕ੍ਰੀਨਸ਼ਾਟ ਅਤੇ ਪੂਰੀ ਦਸਤਾਵੇਜ਼ ਲਈ, ਦੇਖੋ [ਪੂਰੀ ਸਰਲ ਚੀਨੀ ਰੀਡਮ](../../../README.md)

