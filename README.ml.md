[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · **മലയാളം** · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# ZAOMAI LAB — ബ്രൗസർ ലൗഡ്നസ് ജനറേറ്റർ

ബ്രൗസറിൽ മാത്രം പ്രവർത്തിക്കുന്ന, പൂർണ്ണമായും സ്റ്റാറ്റിക് ആയ ഉച്ചത്തിലുള്ള സംഗീത ജനറേറ്റർ. ഒരു ട്രാക്ക് ഇടുക, തീവ്രതാ നില തിരഞ്ഞെടുക്കുക, എല്ലാ റെൻഡറിംഗും എക്സ്പോർട്ടും JavaScript DSP ഉപയോഗിച്ച് പ്രാദേശികമായി നടക്കുന്നു. ബാക്ക്എൻഡ് ഇല്ല, അപ്‌ലോഡ് ഇല്ല, ലോഗിൻ ഇല്ല — index.html തുറക്കുക മാത്രം.

## പ്രധാന സവിശേഷതകൾ

- ക്രമേണ വർദ്ധിക്കുന്ന നാലു നിലകൾ: Normal / Super / Pro Max / പടക്കം പൊട്ടൽ, ലക്ഷ്യം -8,0 മുതൽ -3,5 LUFS
- JavaScript-ൽ സാമ്പിൾ തലത്തിലുള്ള ശുദ്ധ DSP: EQ, drive, hard clip, tanh saturation, bit-crush, compression/limiter, BS.1770-4 loudness, true-peak normalization
- ഇൻപുട്ട്: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (പരമാവധി 300 MB / 10 മിനിറ്റ്)
- 7 എക്സ്പോർട്ട് ഫോർമാറ്റുകൾ (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), കൂടാതെ 4 നില ZIP ബണ്ടിൽ, 1600×1200 താരതമ്യ PNG
- രണ്ട് അന്തർനിർമ്മിത സിന്തസൈസ്ഡ് ഡെമോ ട്രാക്കുകൾ, A/B താരതമ്യം, യാന്ത്രിക DSP/എക്സ്പോർട്ട് പരിശോധനകൾ

## വേഗത്തിലുള്ള തുടക്കം

Chrome / Edge 120+-ൽ `index.html` തുറക്കുക അല്ലെങ്കിൽ [തത്സമയ ഡെമോ](https://ztolh.github.io/zaomai-studio/) സന്ദർശിക്കുക.
ഒരു ട്രാക്ക് ഇടുകയോ ഡെമോ തിരഞ്ഞെടുക്കുകയോ ചെയ്ത് നില തിരഞ്ഞെടുത്ത് Start ക്ലിക്ക് ചെയ്യുക, A/B താരതമ്യം ചെയ്ത് ആഗ്രഹിച്ച ഫോർമാറ്റിൽ എക്സ്പോർട്ട് ചെയ്യുക.
യാന്ത്രിക പരിശോധനകൾ (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## സിസ്റ്റം ആവശ്യകതകൾ

ആധുനിക ബ്രൗസർ (Chrome / Edge 120+ ശുപാർശ); OGG Opus എക്സ്പോർട്ടിന് WebCodecs AudioEncoder ഉള്ള Chromium ആവശ്യം.

## കുറിപ്പുകൾ

- ഔട്ട്പുട്ട് ഏറെ ഉച്ചത്തിൽ മാസ്റ്റർ ചെയ്തിരിക്കുന്നു (-8 മുതൽ ഏകദേശം -4 LUFS), സാധാരണ സ്ട്രീമിംഗ് സംഗീതത്തേക്കാൾ വളരെ ഉച്ചം: സിസ്റ്റം വോളിയം ഏറ്റവും കുറച്ച് തുടങ്ങുകയും ദീർഘനേരം ഹെഡ്ഫോൺ ധരിക്കാതിരിക്കുകയും ചെയ്യുക.
- ഓഡിയോ നിലവിലെ ടാബിന്റെ മെമ്മറിയിൽ മാത്രം ഡീകോഡ് ചെയ്യപ്പെടുകയും ഒരിക്കലും അപ്‌ലോഡ് ചെയ്യപ്പെടുകയും ഇല്ല.

## ലൈസൻസും അംഗീകാരവും

പ്രോജക്റ്റ് കോഡിന് വ്യക്തമായ ഓപ്പൺ സോഴ്സ് ലൈസൻസ് ഇല്ല; ഉൾപ്പെടുത്തിയ lamejs / LAME LGPL-3.0 ആണ് — THIRD_PARTY_NOTICES.md കാണുക.

---

പൂർണ്ണ വിവരങ്ങൾ, സ്ക്രീൻഷോട്ടുകൾ, സാങ്കേതിക കുറിപ്പുകൾ എന്നിവയ്ക്കായി കാണുക [പൂർണ്ണ ചൈനീസ് ഡോക്യുമെന്റേഷൻ](README.md)

