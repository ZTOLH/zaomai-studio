[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# 炸麥實驗室 · ZAOMAI LAB

純靜態、純瀏覽器的炸麥音樂生成器。把歌拖進去，選一檔火力，本地完成 DSP 處理並匯出成品；沒有後端、沒有上傳、沒有登入，雙擊 index.html 即可使用。

## 核心功能

- 四檔火力：普通炸麥版 / 超級炸麥版 / Pro Max 炸麥版 / 極致純響鞭炮炸麥版，目標響度 -8.0 至 -3.5 LUFS 嚴格遞進
- 純 JavaScript 取樣級 DSP：EQ、drive、硬削波、tanh 飽和、位深碎化、壓縮限幅、BS.1770-4 響度測量與真峰值歸一化
- 支援 MP3/WAV/FLAC/OGG/M4A/AAC/Opus/AIFF/WebM 輸入，單檔案上限 300 MB、時長上限 10 分鐘
- 7 種匯出格式（WAV 16/24/32f、MP3、FLAC、OGG Opus、AIFF），可打包四檔 ZIP 與 1600×1200 對比圖 PNG
- 內建兩首實時合成示例曲，支援 A/B 對比與 7 種格式自動測試

## 快速開始

雙擊 `index.html`（推薦 Chrome / Edge 120+），或訪問[線上演示](https://ztolh.github.io/zaomai-studio/)。
拖入一首歌或選內建示例曲，點一檔火力，按「开始炸麦」渲染，A/B 對比後選擇格式匯出。
自動化測試（需 Node 18+）：
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## 系統需求

現代瀏覽器（Chrome / Edge 120+ 最佳）；OGG Opus 匯出需支援 WebCodecs AudioEncoder 的 Chromium 系瀏覽器。

## 注意事項

- 輸出為成品響度（-8 至約 -4 LUFS），遠高於普通流媒體音樂：先把系統音量調到最低再逐步加大，勿長時間戴耳機試聽。
- 音訊只在當前標籤頁記憶體中解碼，不上傳到任何伺服器。

## 授權與致謝

本專案程式碼未指定開源許可證；第三方元件 lamejs / LAME 遵循 LGPL-3.0，詳見 THIRD_PARTY_NOTICES.md。

---

更多細節、螢幕截圖與完整說明請見 [完整簡體中文文件](../../../README.md)

