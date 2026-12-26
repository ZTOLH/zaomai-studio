[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · **فارسی (ایران)** · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# ZAOMAI LAB — پخش‌کننده بلندی صدا در مرورگر

مولد موسیقی بسیار بلند کاملاً ایستا و مختص مرورگر. یک آهنگ رها کنید، سطح شدت را انتخاب نمایید و همه چیز را محلی با DSP جاوااسکریپت رندر/خروجی بگیرید. بدون سرور، بارگذاری یا ورود — فقط index.html را باز کنید.

## ویژگی‌های اصلی

- چهار سطح فزاینده: Normal / Super / Pro Max / Firecracker Blast، هدف -8.0 تا -3.5 LUFS
- DSP خالص جاوااسکریپت در سطح نمونه: EQ، drive، کلیپ سخت، اشباع tanh، bit-crush، فشرده‌سازی/محدودسازی، نرمال‌سازی بلندی BS.1770-4 و اوج حقیقی
- ورودی‌ها: MP3، WAV، FLAC، OGG/OGA، M4A، AAC، Opus، AIFF/AIF، WebM (حداکثر 300 MB / 10 دقیقه)
- 7 قالب خروجی (WAV 16/24/32f، MP3، FLAC، OGG Opus، AIFF)، بسته ZIP چهارسطحی و تصویر مقایسه 1600×1200
- دو آهنگ نمایشی سنتزی داخلی، مقایسه A/B و آزمون‌های خودکار DSP/خروجی

## شروع سریع

`index.html` را در Chrome / Edge 120+ باز کنید یا [نمایش زنده](https://ztolh.github.io/zaomai-studio/) را ببینید.
آهنگی رها کنید یا نمونه انتخاب نمایید، سطح را برگزینید، Start را زده A/B مقایسه و با قالب دلخواه خروجی بگیرید.
آزمون‌های خودکار (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## نیازمندی‌های سیستم

مرورگر مدرن (Chrome / Edge 120+ توصیه می‌شود)؛ خروجی OGG Opus به Chromium با WebCodecs AudioEncoder نیاز دارد.

## نکات

- خروجی با بلندی بسیار بالا مستر شده (-8 تا حدود -4 LUFS)، خیلی بالاتر از موسیقی استریم معمولی: با کمترین صوت سیستم شروع کنید و از استفاده طولانی هدفون پرهیز نمایید.
- صدا تنها در حافظه برگه جاری رمزگشایی می‌شود و هرگز بارگذاری نمی‌گردد.

## مجوز و مشارکت‌کنندگان

کد پروژه مجوز متن‌باز صریحی ندارد؛ lamejs / LAME همراه LGPL-3.0 است — رجوع کنید به THIRD_PARTY_NOTICES.md.

---

برای جزئیات کامل، تصاویر و نکات فنی به [مستندات کامل چینی](README.md)

