[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB ⁇ Browser Loudness Blaster

Jednostavno statički, samo za preglednik, generator glasne glazbe. Ubaci pjesmu, izaberi razinu intenziteta i renderiraj/eksportiraj sve lokalno s JavaScript DSP-om.

## Označenja

- Četiri eskalacijske razine: Normal / Super / Pro Max / Firecracker Blast, ciljanje -8.0 do -3.5 LUFS
- Javascript DSP na čistom uzorku: EQ, disk, hard clip, tanh zasićenost, bit-crush, kompresija / ograničavanje, BS.1770-4 glasnost i normalizacija istinskog vrhunca
- Ulaz: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (najviše 300 MB / 10 min.)
- 7 izvoznih formata (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), plus ZIP paket na 4 razine i poređenje 1600 × 1200 PNG
- Dvije ugrađene sintetizirane demo pjesme, A/B usporedba i automatski DSP/export testovi

## Brz početak

Otvorite `index.html` u Chromeu / Edge 120+ ili posjetite [live demo] ((https://ztolh.github.io/zaomai-studio/).
Dodajte pjesmu ili izaberite demo, odaberite razinu, kliknite Start, usporedite A/B i izvozite u odabranom formatu.
Automatska ispitivanja:
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Zahtjevi

Moderni preglednik (preporučuje se Chrome / Edge 120+); izvoz OGG Opusa zahtijeva Chromium s WebCodecs AudioEncoderom.

## Unimka

- Izlaz se masteriše glasno (-8 do otprilike -4 LUFS), daleko iznad normalnog strimovanja glazbe: započnite s minimalnom razinu glasnosti sustava i izbjegavajte duge sesije slušalica.
- Audio se dekodira samo u memoriji trenutne kartice i nikada nije preuzeto.

## Licencje i krediti

Kod projekta nema izričitu licencu otvorenog koda; paket lamejs / LAME je LGPL-3.0 ⁇ vidi THIRD_PARTY_NOTICES.md.

---

Za više detalja, snimaka zaslona i potpune dokumentacije pogledajte [Potpuni pojednostavljeni kineski README](../../../README.md)

