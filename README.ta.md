[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · **தமிழ்** · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# ZAOMAI LAB — உலாவி சத்த அதிர்வு இயந்திரம்

முழுமையாக நிலையான, உலாவியில் மட்டுமே இயங்கும் மிக உரத்த இசை உருவாக்கி. ஒரு பாடலை விடுங்கள், தீவிர நிலையைத் தேர்ந்து JavaScript DSP மூலம் அனைத்தையும் உள்ளூரிலேயே உருவாக்கி ஏற்றுமதி செய்யுங்கள். பின்புலம் இல்லை, பதிவேற்றம் இல்லை, உள்நுழைவு இல்லை — index.html-ஐத் திறந்தால் போதும்.

## முக்கிய அம்சங்கள்

- நான்கு அதிகரிக்கும் நிலைகள்: Normal / Super / Pro Max / Firecracker Blast, இலக்கு -8.0 முதல் -3.5 LUFS
- தூய மாதிரி-நிலை JavaScript DSP: EQ, drive, hard clip, tanh saturation, bit-crush, compression/limiting, BS.1770-4 சத்த அளவு மற்றும் true-peak சீரமைப்பு
- உள்ளீடுகள்: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (அதிகபட்சம் 300 MB / 10 நிமிடங்கள்)
- 7 ஏற்றுமதி வடிவங்கள் (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), 4-நிலை ZIP தொகுப்பு, 1600×1200 ஒப்பீட்டு PNG
- இரு உள்ளமை செயற்கை மாதிரிப் பாடல்கள், A/B ஒப்பீடு மற்றும் தானியங்கி DSP/ஏற்றுமதி சோதனைகள்

## விரைவுத் தொடக்கம்

Chrome / Edge 120+ இல் `index.html` திறக்கவும் அல்லது [நேரடி மாதிரி](https://ztolh.github.io/zaomai-studio/) காணவும்.
பாடலை விடுங்கள் அல்லது மாதிரியைத் தேர்ந்து நிலையைத் தேர்ந்து Start அழுத்தி, A/B ஒப்பீடு செய்து விரும்பிய வடிவத்தில் ஏற்றுமதி செய்யுங்கள்.
தானியங்கி சோதனைகள் (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## கணினி தேவைகள்

நவீன உலாவி (Chrome / Edge 120+ பரிந்துரை); OGG Opus ஏற்றுமதிக்கு WebCodecs AudioEncoder கொண்ட Chromium தேவை.

## குறிப்புகள்

- வெளியீடு மிக உரத்ததாக மாஸ்டர் செய்யப்பட்டுள்ளது (-8 முதல் சுமார் -4 LUFS), இயல்பான ஸ்ட்ரீமிங் இசையை விட அதிகம்: கணினி ஒலியைக் குறைவாக வைத்துத் தொடங்கி நீண்ட நேரம் காதணிகள் அணிவதைத் தவிர்க்கவும்.
- ஒலி தற்போதைய தாவலின் நினைவகத்தில் மட்டுமே குறியாக்கம் செய்யப்படுகிறது, ஒருபோதும் பதிவேற்றப்படாது.

## உரிமம் & நன்றி

திட்டக் குறியீட்டிற்கு வெளிப்படையான திறந்த மூல உரிமம் இல்லை; சேர்க்கப்பட்ட lamejs / LAME LGPL-3.0 — காண்க THIRD_PARTY_NOTICES.md.

---

முழு விவரங்கள், திரைச் சித்திரங்கள் மற்றும் தொழில்நுட்ப குறிப்புகளுக்கு பார்க்கவும் [முழு சீன ஆவணம்](README.md)

