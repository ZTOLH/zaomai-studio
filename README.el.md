[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · **Ελληνικά** · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# ZAOMAI LAB — Γεννήτρια έντασης ήχου στον περιηγητή

Μια εντελώς στατική γεννήτρια δυνατής μουσικής που λειτουργεί αποκλειστικά στον περιηγητή. Ρίξτε ένα κομμάτι, επιλέξτε επίπεδο έντασης και η απόδοση και εξαγωγή γίνονται τοπικά με JavaScript DSP. Χωρίς διακομιστή, ανεβάσματα ή σύνδεση — απλώς ανοίξτε το index.html.

## Κύρια χαρακτηριστικά

- Τέσσερα αυξανόμενα επίπεδα: Normal / Super / Pro Max / Έκρηξη Βεγγαλικού, στόχος -8,0 έως -3,5 LUFS
- Καθαρό DSP σε επίπεδο δειγμάτων σε JavaScript: EQ, drive, hard clip, tanh κορεσμός, bit-crush, συμπίεση/limiter, ένταση BS.1770-4 και κανονικοποίηση true-peak
- Είσοδος: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (έως 300 MB / 10 λεπτά)
- 7 μορφές εξαγωγής (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF), συν ένα ZIP 4 επιπέδων και εικόνα σύγκρισης PNG 1600×1200
- Δύο ενσωματωμένα συνθετικά δείγματα, σύγκριση A/B και αυτόματες δοκιμές DSP/εξαγωγής

## Γρήγορη εκκίνηση

Ανοίξτε το `index.html` σε Chrome / Edge 120+ ή επισκεφθείτε τη [ζωντανή επίδειξη](https://ztolh.github.io/zaomai-studio/).
Ρίξτε ένα κομμάτι ή επιλέξτε δείγμα, διαλέξτε επίπεδο, κάντε κλικ στο Start, συγκρίνετε A/B και εξαγάγετε στην επιθυμητή μορφή.
Αυτόματες δοκιμές (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## Απαιτήσεις συστήματος

Σύγχρονος περιηγητής (συνιστάται Chrome / Edge 120+)· η εξαγωγή OGG Opus απαιτεί Chromium με WebCodecs AudioEncoder.

## Σημειώσεις

- Η έξοδος είναι δυνατά mastered (-8 έως περίπου -4 LUFS), πολύ πιο δυνατή από τη συνηθισμένη μουσική ροής: ξεκινήστε με την ένταση του συστήματος στο ελάχιστο και αποφύγετε παρατεταμένη χρήση ακουστικών.
- Ο ήχος αποκωδικοποιείται μόνο στη μνήμη της τρέχουσας καρτέλας και δεν ανεβαίνει ποτέ.

## Άδεια και ευχαριστίες

Ο κώδικας του έργου δεν έχει ρητή άδεια ανοικτού κώδικα· το συνοδευτικό lamejs / LAME είναι LGPL-3.0 — δείτε THIRD_PARTY_NOTICES.md.

---

Για όλες τις λεπτομέρειες, στιγμιότυπα και τεχνικές σημειώσεις, δείτε [Πλήρης τεκμηρίωση στα κινεζικά](README.md)

