[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Browser Loudness Blaster

ເຄື່ອງຜະລິດເພງທີ່ສຽງດັງແບບຖ່າຍທອດສະອາດ, ພຽງແຕ່ໃຊ້ໂປແກຼມທ່ອງເວັບ. ລົງໃນ track, ເລືອກລະດັບຄວາມແຮງ, ແລະ render / ສົ່ງອອກທຸກຢ່າງຕາມພື້ນທີ່ດ້ວຍ JavaScript DSP. ບໍ່ມີ backend, ບໍ່ມີການອັບໂຫລດ, ບໍ່ມີເຂົ້າສູ່ລະບົບ ⁇ ພຽງແຕ່ເປີດ index.html.

## ຄຸນລັກສະນະ

- ສີ່ລະດັບທີ່ເພີ່ມຂື້ນ: ປົກກະຕິ / Super / Pro Max / Firecracker Blast, ແນໃສ່ -8.0 ຫາ -3.5 LUFS
- DSP JavaScript ລະດັບຕົວຢ່າງທີ່ບໍລິສຸດ: EQ, drive, clip hard, saturation tanh, bit-crush, compression/limiting, BS.1770-4 ຄວາມແຮງແລະ normalization ທີ່ແທ້ຈິງຂອງຈຸດສູງສຸດ
- ການເຂົ້າ: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (ສູງສຸດ 300 MB / 10 ນາທີ)
- 7 ຮູບແບບສົ່ງອອກ (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), ບວກກັບ 4 ລະດັບ ZIP bundle ແລະການປຽບທຽບ PNG 1600 × 1200
- ສອງເສັ້ນທາງ demo synthesized ພາຍໃນ, ການປຽບທຽບ A / B ແລະທົດສອບ DSP / ສົ່ງອອກອັດຕະໂນມັດ

## ເລີ່ມຕົ້ນໄວ

ເປີດ `index.html` ໃນ Chrome / Edge 120+ ຫຼືໄປເບິ່ງ [ສະແດງຊີວິດ](https://ztolh.github.io/zaomai-studio/).
Drop in a track or choose a demo, ເລືອກລະດັບ, ກົດ Start, ທຽບທຽບ A / B ແລະສົ່ງອອກໃນຮູບແບບທີ່ທ່ານເລືອກ.
ການທົດສອບອັດຕະໂນມັດ (Note 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## ຄວາມຕ້ອງການ

ຕົວທ່ອງເວັບທີ່ທັນສະໄຫມ (Chrome / Edge 120+ ແນະ ນໍາ); ການສົ່ງອອກ OGG Opus ຕ້ອງການ Chromium ກັບ WebCodecs AudioEncoder.

## ບັນທຶກ

- ການອອກແມ່ນ mastered ສຽງສູງ (-8 ເຖິງປະມານ -4 LUFS), ຫຼາຍເກີນໄປຂອງສຽງສະຕີມປົກກະຕິ: ເລີ່ມຕົ້ນດ້ວຍຄວາມແຮງຂອງລະບົບຢ່າງ ຫນ້ອຍ ແລະຫລີກລ້ຽງການປະຊຸມຫູຟັງທີ່ຍາວ.
- ສຽງຖືກ decoded ພຽງແຕ່ໃນຄວາມຊົງຈໍາຂອງ tab ປັດຈຸບັນແລະບໍ່ເຄີຍອັບໂຫລດ.

## ໃບອະນຸຍາດ & ກູ້ຢືມ

ໂຄດໂຄງການບໍ່ມີໃບອະນຸຍາດເປີດຕົວຢ່າງຊັດເຈນ; lamejs / LAME ທີ່ຖືກລວມແມ່ນ LGPL-3.0 ⁇ ເບິ່ງ THIRD_PARTY_NOTICES.md

---

ສໍາລັບລາຍລະອຽດເພີ່ມເຕີມ, ຮູບພາບຈໍແລະເອກະສານທີ່ເຕັມໄປດ້ວຍ, ເບິ່ງ [README ຈີນທີ່ງ່າຍດາຍເຕັມ](../../../README.md)

