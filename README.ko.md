[简体中文](README.md) · [English](README.en.md) · **한국어** · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# ZAOMAI LAB — 브라우저 음압 생성기

정적 파일만으로 동작하는 순수 브라우저 기반 고음압 음악 생성기입니다. 곡을 넣고 강도를 고르면 브라우저에서 DSP로 처리해 내보냅니다. 백엔드·업로드·로그인이 없으며 index.html을 열면 바로 사용할 수 있습니다.

## 주요 기능

- 4단계 강도: 일반 / 슈퍼 / Pro Max / 폭죽 블라스트, 목표 음압 -8.0 ~ -3.5 LUFS 순차 증가
- 순수 JavaScript 샘플 단위 DSP: EQ, 드라이브, 하드 클리핑, tanh 새추레이션, 비트크러시, 컴프/리미터, BS.1770-4 음압 및 트루 피크 정규화
- MP3/WAV/FLAC/OGG/M4A/AAC/Opus/AIFF/WebM 입력, 파일당 300 MB·10분 상한
- 7가지 내보내기 형식(WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF) + 4단계 ZIP 및 1600×1200 비교 PNG
- 내장 합성 데모곡 2곡, A/B 비교 및 자동 테스트 지원

## 빠른 시작

Chrome / Edge 120+에서 `index.html`을 열거나 [온라인 데모](https://ztolh.github.io/zaomai-studio/)에 접속합니다.
곡을 드래그하거나 데모곡을 선택하고 강도를 고른 뒤 시작, A/B 비교 후 형식을 골라 내보냅니다.
자동 테스트(Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## 시스템 요구 사항

최신 브라우저(Chrome / Edge 120+ 권장); OGG Opus 내보내기는 WebCodecs AudioEncoder를 지원하는 Chromium 계열 필요.

## 참고 사항

- 출력은 마스터링된 고음압(-8 ~ 약 -4 LUFS)이므로 시스템 볼륨을 최소로 맞춘 뒤 서서히 올리고 장시간 이어폰 감상을 피하세요.
- 오디오는 현재 탭 메모리에서만 디코딩되며 서버로 전송되지 않습니다.

## 라이선스 및 출처

프로젝트 코드에는 명시적 오픈 소스 라이선스가 없습니다. 서드파티 lamejs / LAME은 LGPL-3.0 — THIRD_PARTY_NOTICES.md 참고.

---

자세한 내용, 스크린샷 및 기술 설명은 [전체 중국어 문서](README.md)
