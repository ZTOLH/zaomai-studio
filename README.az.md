[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · **Azərbaycan** · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# ZAOMAI LAB — Brauzer Səs Gücləndiricisi

Yalnız brauzerdə işləyən, tamamilə statik yüksək səsli musiqi generatoru. Bir trek atın, intensivlik səviyyəsi seçin, bütün render və ixrac JavaScript DSP ilə yerli olaraq həyata keçirilir. Server yox, yükləmə yox, giriş yox — sadəcə index.html-i açın.

## Əsas Xüsusiyyətlər

- Dörd artan səviyyə: Normal / Super / Pro Max / Fişəng partlayışı, hədəf -8,0-dan -3,5 LUFS-a
- JavaScript-də nümunə səviyyəsində təmiz DSP: EQ, drive, hard clip, tanh doyma, bit-crush, sıxılma/limiter, BS.1770-4 səs səviyyəsi və true-peak normallaşdırması
- Giriş: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (maks. 300 MB / 10 dəq)
- 7 ixrac formatı (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), üstəgəl 4 səviyyəli ZIP paketi və 1600×1200 müqayisə PNG
- İki daxili sintetik demo trek, A/B müqayisəsi və avtomatik DSP/ixrac testləri

## Sürətli Başlanğıc

Chrome / Edge 120+-da `index.html` faylını açın və ya [canlı demonstrasiyaya](https://ztolh.github.io/zaomai-studio/) baxın.
Trek atın və ya demo seçin, səviyyə seçin, Start klikləyin, A/B müqayisə edin və istədiyiniz formatda ixrac edin.
Avtomatik testlər (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Sistem Tələbləri

Müasir brauzer (Chrome / Edge 120+ tövsiyə olunur); OGG Opus ixracı üçün WebCodecs AudioEncoder olan Chromium lazımdır.

## Qeydlər

- Çıxış çox yüksək səslə masterlənib (-8-dən təxminən -4 LUFS-a), adi axın musiqisindən xeyli yüksəkdir: sistem səsini minimumdan başladın və uzun müddət qulaqlıq istifadə etməyin.
- Səs yalnız cari vərəqin yaddaşında dekodlaşdırılır və heç vaxt yüklənmir.

## Lisenziya və Kreditlər

Layihə kodunda açıq lisenziya yoxdur; daxil edilmiş lamejs / LAME LGPL-3.0-dır — THIRD_PARTY_NOTICES.md-ə baxın.

---

Bütün detallar, ekran görüntüləri və texniki qeydlər üçün baxın [Tam Çin sənədləri](README.md)

