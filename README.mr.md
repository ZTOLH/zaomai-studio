[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · **मराठी** · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# ZAOMAI LAB — ब्राउझर लाउडनेस ब्लास्टर

पूर्णतः स्थिर, केवळ-ब्राउझर तीव्र संगीत जनरेटर. ट्रॅक टाका, तीव्रतेचा स्तर निवडा आणि JavaScript DSP ने सर्व स्थानिकपणे रेंडर/निर्यात करा. कोणताही बॅकएंड, अपलोड किंवा लॉगिन नाही — फक्त index.html उघडा.

## मुख्य वैशिष्ट्ये

- चार वाढते स्तर: Normal / Super / Pro Max / Firecracker Blast, लक्ष्य -8.0 ते -3.5 LUFS
- शुद्ध सॅम्पल-स्तर JavaScript DSP: EQ, ड्राइव्ह, हार्ड क्लिप, tanh सेचुरेशन, बिट-क्रश, कंप्रेशन/लिमिटिंग, BS.1770-4 लाउडनेस व ट्रू-पीक नॉर्मलायझेशन
- इनपुट: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (कमाल 300 MB / 10 मिनिटे)
- 7 निर्यात स्वरूपे (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), 4-स्तर ZIP बंडल व 1600×1200 तुलना PNG
- दोन अंतर्निहित सिंथेसाइज्ड डेमो ट्रॅक, A/B तुलना व स्वयंचलित DSP/निर्यात चाचण्या

## झटपट सुरुवात

Chrome / Edge 120+ मध्ये `index.html` उघडा किंवा [लाइव्ह डेमो](https://ztolh.github.io/zaomai-studio/) पहा.
ट्रॅक टाका किंवा डेमो निवडा, स्तर निवडा, Start दाबा, A/B तुलना करा व निवडलेल्या स्वरूपात निर्यात करा.
स्वयंचलित चाचण्या (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## सिस्टम आवश्यकता

आधुनिक ब्राउझर (Chrome / Edge 120+ शिफारस); OGG Opus निर्यातीसाठी WebCodecs AudioEncoder असलेला Chromium आवश्यक.

## टिपा

- आउटपुट खूप तीव्र मास्टर केले आहे (-8 ते सुमारे -4 LUFS), सामान्य स्ट्रीमिंग संगीतापेक्षा बरेच जास्त: सिस्टम व्हॉल्यूम किमान ठेवून सुरू करा व दीर्घ हेडफोन वापर टाळा.
- ऑडिओ फक्त सध्याच्या टॅबच्या मेमोरीत डिकोड होतो आणि कधी अपलोड होत नाही.

## परवाना व श्रेय

प्रकल्प कोडला स्पष्ट ओपन-सोर्स परवाना नाही; समाविष्ट lamejs / LAME LGPL-3.0 आहे — पहा THIRD_PARTY_NOTICES.md.

---

संपूर्ण तपशील, स्क्रीनशॉट आणि तांत्रिक माहितीसाठी पहा [संपूर्ण चीनी दस्तऐवज](README.md)

