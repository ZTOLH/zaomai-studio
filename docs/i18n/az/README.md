[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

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

Bütün detallar, ekran görüntüləri və texniki qeydlər üçün baxın [Tam Çin sənədləri](../../../README.md)

