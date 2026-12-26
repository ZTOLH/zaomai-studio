[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · **हिन्दी** · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# ZAOMAI LAB — ब्राउज़र लाउडनेस ब्लास्टर

पूर्णतः स्थिर, केवल-ब्राउज़र लाउड संगीत जनरेटर। ट्रैक ड्रॉप करें, तीव्रता स्तर चुनें और JavaScript DSP से सब कुछ स्थानीय रूप से रेंडर/निर्यात करें। कोई बैकएंड, अपलोड या लॉगिन नहीं — बस index.html खोलें।

## मुख्य विशेषताएँ

- चार बढ़ते स्तर: Normal / Super / Pro Max / Firecracker Blast, लक्ष्य -8.0 से -3.5 LUFS
- शुद्ध सैंपल-स्तर JavaScript DSP: EQ, ड्राइव, हार्ड क्लिप, tanh सैचुरेशन, बिट-क्रश, कंप्रेशन/लिमिटिंग, BS.1770-4 लाउडनेस और ट्रू-पीक नॉर्मलाइज़ेशन
- इनपुट: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (अधिकतम 300 MB / 10 मिनट)
- 7 निर्यात प्रारूप (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), 4-स्तर ZIP बंडल और 1600×1200 तुलना PNG
- दो अंतर्निहित सिंथेसाइज़्ड डेमो ट्रैक, A/B तुलना और स्वचालित DSP/निर्यात परीक्षण

## त्वरित आरंभ

Chrome / Edge 120+ में `index.html` खोलें या [लाइव डेमो](https://ztolh.github.io/zaomai-studio/) देखें।
ट्रैक ड्रॉप करें या डेमो चुनें, स्तर चुनें, Start दबाएँ, A/B तुलना करें और अपने पसंदीदा प्रारूप में निर्यात करें।
स्वचालित परीक्षण (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## सिस्टम आवश्यकताएँ

आधुनिक ब्राउज़र (Chrome / Edge 120+ अनुशंसित); OGG Opus निर्यात के लिए WebCodecs AudioEncoder वाला Chromium आवश्यक।

## नोट्स

- आउटपुट बहुत ऊँचा मास्टर किया गया है (-8 से लगभग -4 LUFS), सामान्य स्ट्रीमिंग संगीत से कहीं अधिक: सिस्टम वॉल्यूम न्यूनतम रखकर शुरू करें और लंबे समय तक हेडफ़ोन न लगाएँ।
- ऑडियो केवल वर्तमान टैब की मेमोरी में डिकोड होता है और कभी अपलोड नहीं होता।

## लाइसेंस और श्रेय

प्रोजेक्ट कोड के लिए स्पष्ट ओपन-सोर्स लाइसेंस नहीं है; शामिल lamejs / LAME LGPL-3.0 है — देखें THIRD_PARTY_NOTICES.md।

---

पूर्ण विवरण, स्क्रीनशॉट और तकनीकी जानकारी के लिए देखें [पूर्ण चीनी दस्तावेज़](README.md)

