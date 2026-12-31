[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB — Browser Loudness Blaster

А static, browser-only loud music generator. Drop in a track, choose an intensity level, and render/export all locally with JavaScript DSP. No backend, no upload, no login — just open index.html

## Түнхэнэй

- 4-дахи шатын: Normal / Super / Pro Max / Firecracker Blast, зорилгын -8.0 to -3.5 LUFS
- 1970 онһоо хойшо: « СССР-эй Соёлой габьяата хүдэлмэрилэгшэ» (1964), « Хүндэлэлэй тэмдэг», « Эхэнэй хүндэтэ зүлэгшэнь», «Бүргэдэй хуби заяан», «Түүхэ, соёл болон уран зохёолой түлөө», «Соёмбо орден» (2003) г.м.
- Инпутууд: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (макс. 300 MB / 10 мин)
- 7 экспорт форматууд (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), нэмээд 4-хэвшинтэй ZIP бундель болон 1 600×1 200 харьяа PNG
- Дэлгэрэнгүй

## Шэнэхээн

-ые C `index.html` hrome / Edge 120+ соо нээнэ, эсвэл [live demo] () орож https://ztolh.github.io/zaomai-studio/ о үзэхэ.
Энээнһээ хойшо, хэрвээ та хүсэд һаань, A/B-тэ орожо, ямар нэгэн хэмжээнэй дүримдэ тааража, ариг гамтайгөөр хүдэлхэ хэрэгтэй.
Автоматизированная проверка (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Бүтэгдэл

Модерни браузер (Chrome / Edge 120+ заабарилагдана); OGG Opus экспортлохын тулада Chromium болон WebCodecs AudioEncoder хэрэгтэй.

## Номууд

- Үхибүүнэй 8-14 наһатай болоходо, тэдэнэй бэеын байдал сайжиржа, хододоо һайнаар ябана (мэргэшүүлэй дунда – 60%), харин багашуулай -20 градусһаа дээшэ дулаантай байдаг.
- Аудио дангаар энэтэгэй таб'ын ойд дэкодлэгдэнэ, харин хэзээшье татагдадаггүй.

## Лиценз ба шагналнууд

Проектын код ондоогүй, нээлттэй эхеэр бэшэ; Bundled lamejs / LAME is LGPL-3.0 — see THIRD_PARTY_NOTIFICATIONS.md.

---

Тоон баримтанууд, зурагууд болон бусад дэлгэрэнгы мэдээнүүдые харахада, үзэхэ хэрэгтэй [Түнхэн уянгаталан бэшэһэн хятад README](../../../README.md)

