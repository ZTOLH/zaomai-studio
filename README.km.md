[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · **ភាសាខ្មែរ** · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# ZAOMAI LAB — ម៉ាស៊ីនបង្កើតសំឡេងខ្លាំងក្នុងកម្មវិធីរុករក

ម៉ាស៊ីនបង្កើតតន្ត្រីខ្លាំងៗឋិតិវន្តសុទ្ធ ដែលដំណើរការតែក្នុងកម្មវិធីរុករកប៉ុណ្ណោះ។ ទម្លាក់បទចម្រៀងចូល ជ្រើសកម្រិតខ្លាំង ហើយការបង្កើតនិងនាំចេញទាំងអស់ធ្វើឡើងក្នុងម៉ាស៊ីនដោយ JavaScript DSP។ គ្មានម៉ាស៊ីនមេ គ្មានការផ្ទុកឡើង គ្មានការចូលគណនី — គ្រាន់តែបើក index.html។

## មុខងារសំខាន់ៗ

- កម្រិតកើនឡើងបួន: Normal / Super / Pro Max / ការផ្ទុះកាំជ្រួច គោលដៅ -8,0 ដល់ -3,5 LUFS
- DSP សុទ្ធកម្រិតគំរូក្នុង JavaScript: EQ, drive, hard clip, tanh saturation, bit-crush, compression/limiter, កម្រិតសំឡេង BS.1770-4 និង true-peak normalization
- ទិន្នន័យចូល: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (អតិបរមា 300 MB / 10 នាទី)
- ទម្រង់នាំចេញ ៧ យ៉ាង (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF) ព្រមទាំង ZIP ៤ កម្រិត និងរូបប្រៀបធៀប PNG 1600×1200
- បទសាកល្បងសំយោគពីរដែលបានបង្កប់ ការប្រៀបធៀប A/B និងការសាកល្បង DSP/នាំចេញដោយស្វ័យប្រវត្តិ

## ចាប់ផ្តើមរហ័ស

បើក `index.html` ក្នុង Chrome / Edge 120+ ឬចូលមើល [ការបង្ហាញផ្ទាល់](https://ztolh.github.io/zaomai-studio/)។
ទម្លាក់បទចូល ឬជ្រើសបទសាកល្បង ជ្រើសកម្រិត ចុច Start ប្រៀបធៀប A/B ហើយនាំចេញតាមទម្រង់ដែលចង់បាន។
ការសាកល្បងដោយស្វ័យប្រវត្តិ (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## តម្រូវការប្រព័ន្ធ

កម្មវិធីរុករកទំនើប (ណែនាំ Chrome / Edge 120+)។ ការនាំចេញ OGG Opus ត្រូវការ Chromium ដែលមាន WebCodecs AudioEncoder។

## កំណត់ចំណាំ

- លទ្ធផលត្រូវបានកែច្នៃឱ្យខ្លាំងណាស់ (-8 ដល់ប្រហែល -4 LUFS) ខ្លាំងជាងតន្ត្រីស្ទ្រីមធម្មតាច្រើន៖ សូមចាប់ផ្ដើមដោយកម្រិតសំឡេងប្រព័ន្ធទាបបំផុត ហើយចៀសវាងពាក់កាសយូរពេក។
- សំឡេងត្រូវបានឌិកូដតែក្នុងអង្គចងចាំរបស់ផ្ទាំងបច្ចុប្បន្នប៉ុណ្ណោះ មិនដែលផ្ទុកឡើងទេ។

## អាជ្ញាប័ណ្ណ និងការទទួលស្គាល់

កូដគម្រោងគ្មានអាជ្ញាប័ណ្ណប្រភពបើកចំហច្បាស់លាស់ទេ។ lamejs / LAME ដែលបានបញ្ចូលជា LGPL-3.0 — មើល THIRD_PARTY_NOTICES.md។

---

សម្រាប់ព័ត៌មានលម្អិត រូបភាពអេក្រង់ និងកំណត់ចំណាំបច្ចេកទេស សូមមើល [ឯកសារភាសាចិនពេញលេញ](README.md)

