[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ZAOMAI LAB — Generator de volum sonor în browser

Un generator complet static de muzică foarte tare, care rulează exclusiv în browser. Aruncă o piesă, alege nivelul de intensitate, iar toată randarea și exportul se fac local cu JavaScript DSP. Fără server, fără încărcări, fără autentificare — deschide doar index.html.

## Funcții principale

- Patru niveluri crescătoare: Normal / Super / Pro Max / Explozie de artificii, țintă -8,0 până la -3,5 LUFS
- DSP pur la nivel de eșantion în JavaScript: EQ, drive, hard clip, saturare tanh, bit-crush, compresie/limiter, Sonoritate BS.1770-4 și normalizare true-peak
- Intrări: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (max. 300 MB / 10 min)
- 7 formate de export (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), plus pachet ZIP cu 4 niveluri și PNG comparativ 1600×1200
- Două piese demo sintetizate încorporate, comparație A/B și teste automate DSP/export

## Pornire rapidă

Deschide `index.html` în Chrome / Edge 120+ sau vizitează [demo-ul live](https://ztolh.github.io/zaomai-studio/).
Aruncă o piesă sau alege un demo, selectează nivelul, dă click Start, compară A/B și exportă în formatul dorit.
Teste automate (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Cerințe de sistem

Browser modern (se recomandă Chrome / Edge 120+); exportul OGG Opus necesită Chromium cu WebCodecs AudioEncoder.

## Note

- Ieșirea este masterizată foarte tare (-8 până la aproximativ -4 LUFS), mult peste muzica de streaming obișnuită: începe cu volumul sistemului la minim și evită utilizarea îndelungată a căștilor.
- Audio este decodat doar în memoria filei curente și nu este încărcat niciodată.

## Licență și credite

Codul proiectului nu are o licență open-source explicită; lamejs / LAME inclus este LGPL-3.0 — vezi THIRD_PARTY_NOTICES.md.

---

Pentru detalii complete, capturi de ecran și note tehnice, consultați [Documentație completă în chineză](../../../README.md)

