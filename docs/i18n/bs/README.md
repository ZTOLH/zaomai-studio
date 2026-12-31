[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB — Browser Loudness Blaster

Čisto statičan generator glasne muzike samo za pretraživač. Ubacite numeru, odaberite nivo intenziteta i renderujte/izvezite sve lokalno pomoću JavaScript DSP-a. Bez pozadine, bez uploada, bez prijave — samo otvorite index.html.

## Karakteristike

- Četiri eskalirajuća nivoa: Normal / Super / Pro Max / Firecracker Blast, ciljanje -8,0 do -3,5 LUFS
- JavaScript DSP na nivou uzorka: EQ, pogon, hard clip, tanh saturation, bit-crush, kompresija/ograničavanje, BS.1770-4 glasnoća i normalizacija pravog vrha
- Ulazi: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (maks. 300 MB / 10 min)
- 7 formata za izvoz (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), plus ZIP paket na 4 nivoa i uporedni PNG 1600×1200
- Dvije ugrađene sintetizirane demo staze, A/B poređenje i automatizirani DSP/eksport testovi

## Brz početak

Otvorite `index.html` u Chromeu / Edge 120+ ili posjetite [demo uživo](https://ztolh.github.io/zaomai-studio/).
Ubacite numeru ili odaberite demo, odaberite nivo, kliknite na Start, uporedite A/B i izvezite u odabranom formatu.
Automatski testovi (čvor 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Zahtjevi

Moderan pretraživač (preporučuje se Chrome / Edge 120+); OGG Opus izvoz zahtijeva Chromium sa WebCodecs AudioEncoder.

## Uznake

- Izlaz je savladan glasno (-8 do oko -4 LUFS), daleko iznad normalnog strimovanja muzike: počnite sa minimalnom jačinom sistema i izbegavajte duge sesije slušalica.
- Zvuk se dekodira samo u memoriji trenutne kartice i nikada se ne prenosi.

## Licencje i krediti

Projektni kod nema eksplicitnu licencu otvorenog koda; u paketu lamejs / LAME je LGPL-3.0 — vidi THIRD_PARTY_NOTICES.md.

---

Za više detalja, snimaka ekrana i kompletnu dokumentaciju pogledajte [Cjelokupna pojednostavljena kineska README](../../../README.md)

