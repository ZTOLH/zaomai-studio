[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB — ຕົວ​ທ່ອງ​ເວັບ​ຄວາມ​ດັງ Blaster​

ເຄື່ອງສ້າງດົນຕີທີ່ດັງແບບສະຖິດ, ສະເພາະໂປຣແກຣມທ່ອງເວັບເທົ່ານັ້ນ. ວາງລົງໃນເພງ, ເລືອກລະດັບຄວາມເຂັ້ມຂຸ້ນ, ແລະສະແດງ / ສົ່ງອອກທຸກສິ່ງທຸກຢ່າງຢູ່ໃນທ້ອງຖິ່ນດ້ວຍ JavaScript DSP. ບໍ່ມີ backend, ບໍ່ມີການອັບໂຫລດ, ບໍ່ມີການເຂົ້າສູ່ລະບົບ - ພຽງແຕ່ເປີດ index.html.

## ຄຸນລັກສະນະ

- ສີ່ລະດັບທີ່ເພີ່ມຂຶ້ນ: ປົກກະຕິ / Super / Pro Max / Firecracker Blast, ເປົ້າຫມາຍ -8.0 ເຖິງ -3.5 LUFS
- DSP JavaScript ລະດັບຕົວຢ່າງທີ່ບໍລິສຸດ: EQ, ຂັບຂີ່, ຄລິບແຂງ, ຄວາມຊຸ່ມຊື່ນ tanh, bit-crush, compression/limiting, BS.1770-4 loudness ແລະ normalization true-peak
- ການປ້ອນຂໍ້ມູນ: MP3, WAV, FLAC, OGG / OGA, M4A, AAC, Opus, AIFF / AIF, WebM (ສູງສຸດ 300 MB / 10 ນາທີ)
- 7 ຮູບແບບການສົ່ງອອກ (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), ບວກກັບຊຸດ ZIP 4 ລະດັບແລະປຽບທຽບ 1600 × 1200 PNG
- ສອງ built-in synthesized ເສັ້ນ demo, A / B ການປຽບທຽບແລະອັດຕະໂນມັດ DSP / ການທົດສອບການສົ່ງອອກ

## ເລີ່ມຕົ້ນໄວ

ເປີດ `index.html` ໃນ Chrome / Edge 120+ ຫຼືໄປທີ່ [live demo] ((https://ztolh.github.io/zaomai-studio/).
ປ່ອຍເພງເຂົ້າ ຫຼື ເລືອກແບບທົດລອງ, ເລືອກລະດັບ, ຄລິກ Start, ທຽບ A/B ແລະ ສົ່ງອອກໃນຮູບແບບທີ່ທ່ານເລືອກ.
ການທົດສອບອັດຕະໂນມັດ (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## ຄວາມຕ້ອງການ

ຕົວທ່ອງເວັບທີ່ທັນສະ ໄຫມ (ແນະ ນໍາ Chrome / Edge 120+); ການສົ່ງອອກ OGG Opus ຮຽກຮ້ອງໃຫ້ Chromium ກັບ WebCodecs AudioEncoder.

## ບັນທຶກ

- ຜົນຜະລິດຖືກຄວບຄຸມດ້ວຍສຽງດັງ (-8 ເຖິງປະມານ -4 LUFS), ສູງກວ່າດົນຕີ streaming ປົກກະຕິ: ເລີ່ມຕົ້ນດ້ວຍປະລິມານລະບົບທີ່ຕໍ່າສຸດແລະຫລີກລ້ຽງການນັ່ງຫູຟັງຍາວ.
- ສຽງຖືກປົດລະຫັດພຽງແຕ່ຢູ່ໃນຄວາມຊົງ ຈໍາ ຂອງແທັບປະຈຸບັນແລະບໍ່ເຄີຍອັບໂຫລດ.

## ໃບອະນຸຍາດ & ກູ້ຢືມ

ລະຫັດໂຄງການບໍ່ມີໃບອະນຸຍາດແຫຼ່ງເປີດຢ່າງຈະແຈ້ງ; bundled lamejs / LAME ແມ່ນ LGPL-3.0 — ເບິ່ງ THIRD_PARTY_NOTICES.md.

---

ສໍາລັບລາຍລະອຽດເພີ່ມເຕີມ, ຮູບພາບຈໍແລະເອກະສານທີ່ເຕັມໄປດ້ວຍ, ເບິ່ງ [README ຈີນທີ່ງ່າຍດາຍເຕັມ](../../../README.md)

