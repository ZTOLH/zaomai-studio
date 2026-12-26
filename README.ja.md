[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · **日本語** · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# ZAOMAI LAB — ブラウザ音圧ブースター

静的ファイルのみで動く純粋なブラウザ音楽ジェネレーターです。曲をドロップして火力を選ぶと、ブラウザ内で DSP 処理と書き出しが完了します。バックエンド・アップロード・ログインなしで index.html を開くだけ。

## 主な機能

- 4段階の火力: ノーマル / スーパー / Pro Max / 花火ブラスト、目標ラウドネス -8.0〜-3.5 LUFS で段階的に増加
- 純粋 JavaScript サンプル単位 DSP: EQ、ドライブ、ハードクリップ、tanh サチュレーション、ビットクラッシュ、コンプ/リミッタ、BS.1770-4 測定とトゥルーピーク正規化
- MP3/WAV/FLAC/OGG/M4A/AAC/Opus/AIFF/WebM 入力、1ファイル 300 MB・10分まで
- 7種の書き出し形式(WAV 16/24/32f、MP3、FLAC、OGG Opus、AIFF)に加え4段階 ZIP と 1600×1200 比較 PNG
- 内蔵シンセデモ曲2曲、A/B 比較、自動テスト対応

## クイックスタート

Chrome / Edge 120+ で `index.html` を開くか[オンラインデモ](https://ztolh.github.io/zaomai-studio/)を利用します。
曲をドロップまたはデモを選び、火力を選んで開始、A/B 比較後に形式を指定して書き出します。
自動テスト(Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## 動作環境

モダンブラウザ(Chrome / Edge 120+ 推奨); OGG Opus 書き出しは WebCodecs AudioEncoder 対応 Chromium 系が必要。

## 注意事項

- 出力は完成品ラウドネス(-8〜約 -4 LUFS)で通常の配信音楽より大幅に大きいため、まずシステム音量を最小にしてから上げ、長時間のイヤホン試聴は避けてください。
- 音声は現在のタブのメモリ内でのみデコードされ、サーバーへ送信されません。

## ライセンス・クレジット

プロジェクトコードに明示のオープンソースライセンスはありません。同梱の lamejs / LAME は LGPL-3.0 — THIRD_PARTY_NOTICES.md 参照。

---

詳細・スクリーンショット・技術情報は [完全な中国語ドキュメント](README.md)
