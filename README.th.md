[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · **ไทย** · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# ZAOMAI LAB — เครื่องระเบิดเสียงดังในเบราว์เซอร์

เครื่องสร้างเพลงเสียงดังแบบ static ทั้งหมด ทำงานในเบราว์เซอร์เท่านั้น วางเพลง เลือกระดับความแรง แล้วเรนเดอร์/ส่งออกทั้งหมดในเครื่องด้วย JavaScript DSP ไม่มีแบ็กเอนด์ ไม่มีอัปโหลด ไม่มีล็อกอิน — แค่เปิด index.html

## ฟีเจอร์หลัก

- สี่ระดับเพิ่มขึ้น: Normal / Super / Pro Max / Firecracker Blast เป้าหมาย -8.0 ถึง -3.5 LUFS
- DSP JavaScript ระดับ sample ล้วน: EQ, drive, hard clip, tanh saturation, bit-crush, compression/limiting, ปรับระดับเสียง BS.1770-4 และ true-peak
- อินพุต: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (สูงสุด 300 MB / 10 นาที)
- ส่งออก 7 รูปแบบ (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), แพ็ก ZIP 4 ระดับ และ PNG เปรียบเทียบ 1600×1200
- เพลงเดโมสังเคราะห์ในตัว 2 เพลง เปรียบเทียบ A/B และทดสอบ DSP/ส่งออกอัตโนมัติ

## เริ่มต้นอย่างรวดเร็ว

เปิด `index.html` ใน Chrome / Edge 120+ หรือไปที่ [เดโมสด](https://ztolh.github.io/zaomai-studio/)
วางเพลงหรือเลือกเดโม เลือกระดับ กด Start เปรียบเทียบ A/B และส่งออกตามรูปแบบที่ต้องการ
ทดสอบอัตโนมัติ (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## ความต้องการของระบบ

เบราว์เซอร์สมัยใหม่ (แนะนำ Chrome / Edge 120+); การส่งออก OGG Opus ต้องการ Chromium ที่รองรับ WebCodecs AudioEncoder

## ข้อควรระวัง

- ผลลัพธ์มาสเตอร์เสียงดังมาก (-8 ถึงประมาณ -4 LUFS) สูงกว่าเพลงสตรีมมิ่งทั่วไปมาก เริ่มที่เสียงระบบระดับต่ำสุดและหลีกเลี่ยงการใส่หูฟังนาน ๆ
- เสียงถอดรหัสในหน่วยความจำของแท็บปัจจุบันเท่านั้น และไม่ถูกอัปโหลดเลย

## ใบอนุญาตและเครดิต

โค้ดโปรเจกต์ไม่มีใบอนุญาต open-source ชัดเจน lamejs / LAME ที่รวมมาอยู่ภายใต้ LGPL-3.0 — ดู THIRD_PARTY_NOTICES.md

---

ดูรายละเอียด ภาพหน้าจอ และหมายเหตุทางเทคนิคได้ที่ [เอกสารภาษาจีนฉบับเต็ม](README.md)

