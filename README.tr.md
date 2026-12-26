[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · **Türkçe** · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md)

# ZAOMAI LAB — Tarayıcı Yüksek Ses Patlatıcı

Tamamen statik, yalnızca tarayıcıda çalışan yüksek sesli müzik üreteci. Bir parça bırakın, şiddet düzeyini seçin ve her şeyi JavaScript DSP ile yerel olarak işleyip dışa aktarın. Sunucu yok, yükleme yok, giriş yok — sadece index.html dosyasını açın.

## Ana Özellikler

- Dört kademeli düzey: Normal / Super / Pro Max / Firecracker Blast, hedef -8,0 ile -3,5 LUFS arası
- Saf örnek düzeyinde JavaScript DSP: EQ, drive, sert kırpma, tanh doygunluğu, bit-crush, sıkıştırma/sınırlama, BS.1770-4 ses şiddeti ve gerçek tepe normalizasyonu
- Girişler: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (en fazla 300 MB / 10 dk)
- 7 dışa aktarma biçimi (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), 4 düzeyli ZIP paketi ve 1600×1200 karşılaştırma PNG'si
- İki yerleşik sentezlenmiş demo parçası, A/B karşılaştırma ve otomatik DSP/dışa aktarma testleri

## Hızlı Başlangıç

Chrome / Edge 120+ içinde `index.html` dosyasını açın veya [canlı demoyu](https://ztolh.github.io/zaomai-studio/) ziyaret edin.
Bir parça bırakın ya da demo seçin, düzey seçin, Start'a basın, A/B karşılaştırın ve istediğiniz biçimde dışa aktarın.
Otomatik testler (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Sistem Gereksinimleri

Modern tarayıcı (Chrome / Edge 120+ önerilir); OGG Opus dışa aktarma için WebCodecs AudioEncoder destekli Chromium gerekir.

## Notlar

- Çıktı çok yüksek sesle master edilmiştir (-8 ile yaklaşık -4 LUFS), normal akış müziğinden çok daha yüksektir: sistem sesini en düşüğe alarak başlayın ve uzun süre kulaklık kullanmaktan kaçının.
- Ses yalnızca geçerli sekmenin belleğinde çözülür ve asla yüklenmez.

## Lisans ve Katkılar

Proje kodu açık bir açık kaynak lisansına sahip değildir; dahil edilen lamejs / LAME LGPL-3.0'dır — bkz. THIRD_PARTY_NOTICES.md.

---

Tüm ayrıntılar, ekran görüntüleri ve teknik notlar için bkz. [Tam Çince Belgeler](README.md)

