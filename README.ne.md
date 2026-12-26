[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · **नेपाली** · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# ZAOMAI LAB — ब्राउजर लाउडनेस जेनेरेटर

केवल ब्राउजरमा चल्ने पूर्ण रूपमा स्थिर लाउड म्युजिक जेनेरेटर। ट्र्याक राख्नुहोस्, तीव्रता स्तर छान्नुहोस्, र सबै रेन्डर/निर्यात JavaScript DSP ले स्थानीय रूपमा गर्छ। कुनै ब्याकएन्ड, अपलोड वा लगइन छैन — index.html खोल्नुहोस् मात्र।

## मुख्य विशेषताहरू

- चार बढ्दो स्तर: Normal / Super / Pro Max / पटाका विस्फोट, लक्ष्य -8,0 देखि -3,5 LUFS
- JavaScript मा नमूना-स्तर शुद्ध DSP: EQ, drive, hard clip, tanh संतृप्ति, bit-crush, कम्प्रेसन/limiter, BS.1770-4 loudness र true-peak normalization
- इनपुट: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (अधिकतम 300 MB / 10 मिनेट)
- 7 निर्यात ढाँचा (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), साथै 4-स्तर ZIP बन्डल र 1600×1200 तुलना PNG
- दुई निर्मित सिन्थेसाइज्ड डेमो ट्र्याक, A/B तुलना र स्वचालित DSP/निर्यात परीक्षण

## छिटो सुरुवात

Chrome / Edge 120+ मा `index.html` खोल्नुहोस् वा [लाइभ डेमो](https://ztolh.github.io/zaomai-studio/) हेर्नुहोस्।
ट्र्याक राख्नुहोस् वा डेमो छान्नुहोस्, स्तर छान्नुहोस्, Start क्लिक गर्नुहोस्, A/B तुलना गरी मनपर्ने ढाँचामा निर्यात गर्नुहोस्।
स्वचालित परीक्षण (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## प्रणाली आवश्यकताहरू

आधुनिक ब्राउजर (Chrome / Edge 120+ सिफारिस); OGG Opus निर्यातका लागि WebCodecs AudioEncoder भएको Chromium चाहिन्छ।

## नोटहरू

- आउटपुट धेरै चर्को मास्टर गरिएको छ (-8 देखि करिब -4 LUFS), सामान्य स्ट्रिमिङ संगीतभन्दा धेरै चर्को: प्रणालीको आवाज न्यूनतमबाट सुरु गर्नुहोस् र लामो समय हेडफोन नलगाउनुहोस्।
- अडियो केवल हालको ट्याबको मेमोरीमा डिकोड हुन्छ र कहिल्यै अपलोड हुँदैन।

## इजाजतपत्र र श्रेय

परियोजना कोडमा स्पष्ट ओपन-सोर्स इजाजतपत्र छैन; समावेश lamejs / LAME LGPL-3.0 हो — THIRD_PARTY_NOTICES.md हेर्नुहोस्।

---

पूर्ण विवरण, स्क्रिनसट र प्राविधिक नोटहरूका लागि हेर्नुहोस् [पूर्ण चिनियाँ कागजात](README.md)

