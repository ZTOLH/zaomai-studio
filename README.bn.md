[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · **বাংলা** · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# ZAOMAI LAB — ব্রাউজার লাউডনেস ব্লাস্টার

সম্পূর্ণ স্থির, কেবল-ব্রাউজার জোরে সংগীত জেনারেটর। ট্র্যাক ড্রপ করুন, তীব্রতার স্তর বেছে নিন এবং JavaScript DSP দিয়ে সব কিছু স্থানীয়ভাবে রেন্ডার/এক্সপোর্ট করুন। কোনো ব্যাকএন্ড, আপলোড বা লগইন নেই—শুধু index.html খুলুন।

## মূল বৈশিষ্ট্য

- চারটি ক্রমবর্ধমান স্তর: Normal / Super / Pro Max / Firecracker Blast, লক্ষ্য -8.0 থেকে -3.5 LUFS
- বিশুদ্ধ স্যাম্পল-স্তর JavaScript DSP: EQ, ড্রাইভ, হার্ড ক্লিপ, tanh স্যাচুরেশন, বিট-ক্রাশ, কম্প্রেশন/লিমিটিং, BS.1770-4 লাউডনেস ও ট্রু-পিক নর্মালাইজেশন
- ইনপুট: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (সর্বোচ্চ 300 MB / 10 মিনিট)
- 7 এক্সপোর্ট ফরম্যাট (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), 4-স্তর ZIP বান্ডল และ 1600×1200 তুলনামূলক PNG
- দুটি অন্তর্নির্মিত সিন্থেসাইজড ডেমো ট্র্যাক, A/B তুলনা এবং স্বয়ংক্রিয় DSP/এক্সপোর্ট পরীক্ষা

## দ্রুত শুরু

Chrome / Edge 120+ এ `index.html` খুলুন অথবা [লাইভ ডেমো](https://ztolh.github.io/zaomai-studio/) দেখুন।
ট্র্যাক ড্রপ করুন বা ডেমো বেছে নিন, স্তর নির্বাচন করুন, Start চাপুন, A/B তুলনা করেন এবং পছন্দের ফরম্যাটে এক্সপোর্ট করুন।
স্বয়ংক্রিয় পরীক্ষা (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## সিস্টেম প্রয়োজনীয়তা

আধুনিক ব্রাউজার (Chrome / Edge 120+ সুপারিশকৃত); OGG Opus এক্সপোর্টের জন্য WebCodecs AudioEncoder-সহ Chromium প্রয়োজন।

## নোট

- আউটপুট খুব জোরে মাস্টার করা (-8 থেকে প্রায় -4 LUFS), সাধারণ স্ট্রিমিং সংগীতের চেয়ে অনেক বেশি: সিস্টেম ভলিউম সর্বনিম্ন রেখে শুরু করুন এবং দীর্ঘক্ষণ হেডফোন ব্যবহার এড়ান।
- অডিও কেবল বর্তমান ট্যাবের মেমরিতে ডিকোড হয় এবং কখনো আপলোড হয় না।

## লাইসেন্স ও কৃতিত্ব

প্রকল্প কোডের কোনো স্পষ্ট ওপেন-সোর্স লাইসেন্স নেই; অন্তর্ভুক্ত lamejs / LAME LGPL-3.0 — দেখুন THIRD_PARTY_NOTICES.md।

---

বিস্তারিত, স্ক্রিনশট ও প্রযুক্তিগত তথ্যের জন্য দেখুন [সম্পূর্ণ চীনা ডকুমেন্টেশন](README.md)

