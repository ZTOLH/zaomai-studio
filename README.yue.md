[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · **粵語** · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# ZAOMAI LAB — 瀏覽器炸麥產生器

純靜態、淨係喺瀏覽器跑嘅超響音樂產生器。掉入一首歌、揀火力級別，全部用 JavaScript DSP 喺本機渲染同匯出。無後端、無上載、無登入——開 index.html 就玩得。

## 主要特色

- 四檔遞增火力：Normal / Super / Pro Max / Firecracker Blast，目標 -8.0 至 -3.5 LUFS
- 純樣本級 JavaScript DSP：EQ、drive、硬削波、tanh 飽和、bit-crush、壓縮／限幅、BS.1770-4 響度同真峰值歸一化
- 輸入：MP3、WAV、FLAC、OGG/OGA、M4A、AAC、Opus、AIFF/AIF、WebM（最大 300 MB / 10 分鐘）
- 7 種匯出格式（WAV 16/24/32f、MP3、FLAC、OGG Opus、AIFF），四檔 ZIP 包同 1600×1200 對比圖 PNG
- 內置兩首合成示範曲、A/B 對比同自動 DSP／匯出測試

## 快速開始

喺 Chrome / Edge 120+ 開 `index.html`，或者去 [線上示範](https://ztolh.github.io/zaomai-studio/)。
掉入歌曲或揀示範、揀火力、撳 Start、對比 A/B，再揀格式匯出。
自動測試（Node 18+）：
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## 系統要求

現代瀏覽器（建議 Chrome / Edge 120+）；匯出 OGG Opus 需要支援 WebCodecs AudioEncoder 嘅 Chromium。

## 注意事項

- 輸出母帶極響（-8 至約 -4 LUFS），遠高過一般串流音樂：先將系統音量調到最低，唔好長時間戴耳機。
- 音訊只喺当前 tab 記憶體解碼，絕不上載。

## 授權同致謝

專案程式碼無明確開源授權；隨包 lamejs / LAME 係 LGPL-3.0——見 THIRD_PARTY_NOTICES.md。

---

更多詳情、截圖同技術說明，請睇 [完整中文文件](README.md)

