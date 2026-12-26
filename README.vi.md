[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · **Tiếng Việt** · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# ZAOMAI LAB — Máy phóng âm lượng trên trình duyệt

Trình tạo nhạc cực lớn tĩnh hoàn toàn, chỉ chạy trên trình duyệt. Thả một bản nhạc, chọn mức cường độ và kết xuất/xuất mọi thứ cục bộ bằng DSP JavaScript. Không máy chủ, không tải lên, không đăng nhập — chỉ cần mở index.html.

## Tính năng chính

- Bốn mức tăng dần: Normal / Super / Pro Max / Firecracker Blast, mục tiêu -8,0 đến -3,5 LUFS
- DSP JavaScript thuần ở cấp mẫu: EQ, drive, cắt cứng, bão hòa tanh, bit-crush, nén/giới hạn, chuẩn hóa độ to BS.1770-4 và đỉnh thực
- Đầu vào: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (tối đa 300 MB / 10 phút)
- 7 định dạng xuất (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), gói ZIP 4 mức và ảnh PNG so sánh 1600×1200
- Hai bản demo tổng hợp sẵn, so sánh A/B và kiểm thử DSP/xuất tự động

## Bắt đầu nhanh

Mở `index.html` trong Chrome / Edge 120+ hoặc truy cập [bản dùng thử](https://ztolh.github.io/zaomai-studio/).
Thả bản nhạc hoặc chọn demo, chọn mức, nhấn Start, so sánh A/B và xuất theo định dạng bạn muốn.
Kiểm thử tự động (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Yêu cầu hệ thống

Trình duyệt hiện đại (khuyên dùng Chrome / Edge 120+); xuất OGG Opus cần Chromium hỗ trợ WebCodecs AudioEncoder.

## Lưu ý

- Đầu ra được master rất to (-8 đến khoảng -4 LUFS), cao hơn nhiều nhạc phát trực tuyến thông thường: bắt đầu với âm lượng hệ thống ở mức thấp nhất và tránh đeo tai nghe lâu.
- Âm thanh chỉ giải mã trong bộ nhớ của tab hiện tại và không bao giờ được tải lên.

## Giấy phép & Ghi công

Mã dự án không có giấy phép mã nguồn mở rõ ràng; lamejs / LAME đi kèm theo LGPL-3.0 — xem THIRD_PARTY_NOTICES.md.

---

Để xem chi tiết, ảnh chụp màn hình và ghi chú kỹ thuật, hãy xem [Tài liệu đầy đủ bằng tiếng Trung](README.md)

