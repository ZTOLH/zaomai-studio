[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB — Browser Loudness Blaster

Čisto statički generator glasne glazbe samo za preglednik. Ubacite pjesmu, odaberite razinu intenziteta i renderirajte/izvezite sve lokalno uz JavaScript DSP. Nema pozadine, nema učitavanja, nema prijave — samo otvorite index.html.

## Označenja

- Četiri razine eskalacije: Normal / Super / Pro Max / Firecracker Blast, ciljanje -8,0 do -3,5 LUFS
- JavaScript DSP na razini čistog uzorka: EQ, drajv, čvrsti isječak, tanh zasićenost, bit-crush, kompresija/ograničenje, BS.1770-4 glasnoća i normalizacija istinskog vrha
- Ulazi: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (maks. 300 MB / 10 min)
- 7 izvoznih formata (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), plus ZIP paket od 4 razine i 1600×1200 usporedni PNG
- Dvije ugrađene sintetizirane demo pjesme, A/B usporedba i automatizirani DSP/izvozni testovi

## Brz početak

Otvorite `index.html` u Chrome / Edge 120+ ili posjetite [demo uživo](https://ztolh.github.io/zaomai-studio/).
Ubacite pjesmu ili odaberite demo, odaberite razinu, kliknite Start, usporedite A/B i izvezite u odabrani format.
Automatizirani testovi (čvor 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Zahtjevi

Moderan preglednik (preporučuje se Chrome / Edge 120+); OGG Opus izvoz zahtijeva Chromium s WebCodecs AudioEncoder.

## Unimka

- Izlaz je savladan glasno (-8 do oko -4 LUFS), daleko iznad normalnog strujanja glazbe: počnite s minimalnom glasnoćom sustava i izbjegavajte duge sesije slušalica.
- Audio se dekodira samo u memoriji trenutne kartice i nikada se ne učitava.

## Licencje i krediti

Kod projekta nema eksplicitnu licencu otvorenog koda; paket lamejs / LAME je LGPL-3.0 — pogledajte THIRD_PARTY_NOTICES.md.

---

Za više detalja, snimaka zaslona i potpune dokumentacije pogledajte [Potpuni pojednostavljeni kineski README](../../../README.md)

