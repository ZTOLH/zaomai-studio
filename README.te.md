[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · **తెలుగు** · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# ZAOMAI LAB — బ్రౌజర్ లౌడ్‍నెస్ బ్లాస్టర్

పూర్తిగా స్టాటిక్, కేవలం బ్రౌజర్‍లోనే నడిచే బృహత్తర సంగీత జనరేటర్. ట్రాక్ వేయండి, తీవ్రత స్థాయి ఎంచుకోండి, JavaScript DSP తో అన్నింటినీ స్థానికంగా రెండర్/ఎక్స్‍పోర్ట్ చేయండి. బ్యాకెండ్, అప్‍లోడ్, లాగిన్ లేవు — index.html తెరవండి చాలు.

## ముఖ్య లక్షణాలు

- నాలుగు పెరుగు స్థాయిలు: Normal / Super / Pro Max / Firecracker Blast, లక్ష్యం -8.0 నుండి -3.5 LUFS
- స్వచ్ఛమైన స్యాంపుల్-స్థాయి JavaScript DSP: EQ, డ్రైవ్, హార్డ్ క్లిప్, tanh శాచురేషన్, బిట్-క్రష్, కంప్రెషన్/లిమిటింగ్, BS.1770-4 లౌడ్‍నెస్, ట్రూ-పీక్ నార్మలైజేషన్
- ఇన్‍పుట్లు: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (గరిష్టంగా 300 MB / 10 నిమిషాలు)
- 7 ఎక్స్‍పోర్ట్ ఫార్మాట్లు (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), 4-స్థాయి ZIP బండిల్, 1600×1200 పోలిక PNG
- రెండు అంతర్నిర్మిత సింథసైజ్డ్ డెమో ట్రాక్లు, A/B పోలిక, ఆటోమేటెడ్ DSP/ఎక్స్‍పోర్ట్ పరీక్షలు

## త్వరిత ప్రారంభం

Chrome / Edge 120+ లో `index.html` తెరవండి లేదా [లైవ్ డెమో](https://ztolh.github.io/zaomai-studio/) సందర్శించండి.
ట్రాక్ వేయండి లేదా డెమో ఎంచుకోండి, స్థాయి ఎంచుకోండి, Start నొక్కండి, A/B పోలిక చేసి కావాల్సిన ఫార్మాట్‍లో ఎక్స్‍పోర్ట్ చేయండి.
ఆటోమేటెడ్ పరీక్షలు (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## సిస్టమ్ అవసరాలు

ఆధునిక బ్రౌజర్ (Chrome / Edge 120+ సిఫార్సు); OGG Opus ఎక్స్‍పోర్ట్‍కు WebCodecs AudioEncoder ఉన్న Chromium అవసరం.

## గమనికలు

- అవుట్‍పుట్ చాలా బిగ్గరగా మాస్టర్ చేయబడింది (-8 నుండి సుమారు -4 LUFS), సాధారణ స్ట్రీమింగ్ సంగీతం కంటే చాలా ఎక్కువ: సిస్టమ్ వాల్యూమ్ కనిష్టంగా ఉంచి మొదలుపెట్టండి, ఎక్కువసేపు హెడ్‍ఫోన్లు వాడకండి.
- ఆడియో కేవలం ప్రస్తుత ట్యాబ్ మెమరీలో డీకోడ్ అవుతుంది, ఎప్పుడూ అప్‍లోడ్ కాదు.

## లైసెన్స్ & కృతజ్ఞతలు

ప్రాజెక్ట్ కోడ్‍కు స్పష్టమైన ఓపెన్-సోర్స్ లైసెన్స్ లేదు; కలిపిన lamejs / LAME LGPL-3.0 — చూడండి THIRD_PARTY_NOTICES.md.

---

పూర్తి వివరాలు, స్క్రీన్‌షాట్లు మరియు సాంకేతిక గమనికల కోసం చూడండి [పూర్తి చైనీస్ డాక్యుమెంటేషన్](README.md)

