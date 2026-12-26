[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · **ગુજરાતી** · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# ZAOMAI LAB — બ્રાઉઝર લાઉડનેસ બ્લાસ્ટર

સંપૂર્ણપણે સ્થિર, ફક્ત બ્રાઉઝરમાં ચાલતું ખૂબ મોટા અવાજનું સંગીત જનરેટર. ટ્રેક નાખો, તીવ્રતાનું સ્તર પસંદ કરો અને JavaScript DSP થી બધું સ્થાનિક રીતે રેન્ડર/એક્સપોર્ટ કરો. કોઈ બેકએન્ડ, અપલોડ કે લોગિન નથી — ફક્ત index.html ખોલો.

## મુખ્ય સુવિધાઓ

- ચાર વધતા સ્તર: Normal / Super / Pro Max / Firecracker Blast, લક્ષ્ય -8.0 થી -3.5 LUFS
- શુદ્ધ સેમ્પલ-સ્તર JavaScript DSP: EQ, ડ્રાઇવ, હાર્ડ ક્લિપ, tanh સેચરેશન, બિટ-ક્રશ, કમ્પ્રેશન/લિમિટિંગ, BS.1770-4 લાઉડનેસ અને ટ્રુ-પીક નોર્મલાઇઝેશન
- ઇનપુટ: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (મહત્તમ 300 MB / 10 મિનિટ)
- 7 એક્સપોર્ટ ફોર્મેટ (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), 4-સ્તર ZIP બંડલ અને 1600×1200 સરખામણી PNG
- બે અંતર્નિર્મિત સિન્થેસાઇઝ્ડ ડેમો ટ્રેક, A/B સરખામણી અને ઓટોમેટિક DSP/એક્સપોર્ટ ટેસ્ટ

## ઝડપી શરૂઆત

Chrome / Edge 120+ માં `index.html` ખોલો અથવા [લાઇવ ડેમો](https://ztolh.github.io/zaomai-studio/) જુઓ.
ટ્રેક નાખો કે ડેમો પસંદ કરો, સ્તર પસંદ કરો, Start દબાવો, A/B સરખામણી કરો અને પસંદના ફોર્મેટમાં એક્સપોર્ટ કરો.
ઓટોમેટિક ટેસ્ટ (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## સિસ્ટમ આવશ્યકતાઓ

આધુનિક બ્રાઉઝર (Chrome / Edge 120+ ભલામણ); OGG Opus એક્સપોર્ટ માટે WebCodecs AudioEncoder ધરાવતું Chromium જરૂરી.

## નોંધો

- આઉટપુટ ખૂબ મોટા અવાજે માસ્ટર થયેલું છે (-8 થી આશરે -4 LUFS), સામાન્ય સ્ટ્રીમિંગ સંગીત કરતાં ઘણું વધારે: સિસ્ટમ વોલ્યુમ ન્યૂનતમ રાખી શરૂ કરો અને લાંબો સમય હેડફોન ન પહેરો.
- ઓડિયો ફક્ત વર્તમાન ટેબની મેમરીમાં ડિકોડ થાય છે અને ક્યારેય અપલોડ થતો નથી.

## લાઇસન્સ અને ક્રેડિટ

પ્રોજેક્ટ કોડ પાસે સ્પષ્ટ ઓપન-સોર્સ લાઇસન્સ નથી; સાથે આવેલ lamejs / LAME LGPL-3.0 છે — જુઓ THIRD_PARTY_NOTICES.md.

---

સંપૂર્ણ વિગતો, સ્ક્રીનશોટ અને તકનીકી ટિપ્પણીઓ માટે જુઓ [સંપૂર્ણ ચીની દસ્તાવેજીકરણ](README.md)

