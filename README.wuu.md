[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · **吳語** · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# ZAOMAI LAB — 浏览器炸麦音乐生成器

纯静态、只勒浏览器里跑个超响音乐生成器。丢一首曲子进去，选火力档，全部用 JavaScript DSP 勒本地渲染搭导出。呒后台、呒上传、呒登录——开 index.html 就好。

## 主要特點

- 四档递增火力：Normal / Super / Pro Max / Firecracker Blast，目标 -8.0 到 -3.5 LUFS
- 纯样本级 JavaScript DSP：EQ、drive、硬削波、tanh 饱和、bit-crush、压缩／限幅、BS.1770-4 响度搭真峰值归一化
- 输入：MP3、WAV、FLAC、OGG/OGA、M4A、AAC、Opus、AIFF/AIF、WebM（顶多 300 MB / 10 分钟）
- 7 种导出格式（WAV 16/24/32f、MP3、FLAC、OGG Opus、AIFF）、四档 ZIP 包搭 1600×1200 对比图 PNG
- 内置两首合成试听曲、A/B 对比搭自动 DSP／导出测试

## 快點開始

勒 Chrome / Edge 120+ 里开 `index.html`，或者去[在线试听](https://ztolh.github.io/zaomai-studio/)。
丢曲子或者选试听，选档，揿 Start，A/B 对过再选格式导出。
自动测试（Node 18+）：
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## 系統要求

新浏览器（建议 Chrome / Edge 120+）；导出 OGG Opus 要支持 WebCodecs AudioEncoder 个 Chromium。

## 當心點

- 输出母带做得交关响（-8 到约 -4 LUFS），比平常串流音乐响得多：先拿系统音量调到最低，勿要长辰光戴耳机。
- 音频只勒当前标签页内存里解码，永远不会传上去。

## 授權搭致謝

项目代码呒明确开源协议；随包个 lamejs / LAME 是 LGPL-3.0——看 THIRD_PARTY_NOTICES.md。

---

再詳細點、截圖搭技術說明，請看 [完整個中文文檔](README.md)

