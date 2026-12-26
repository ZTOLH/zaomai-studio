[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · **မြန်မာဘာသာ** · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# ZAOMAI LAB — ဘရောင်ဇာ အသံကျယ်ချဲ့ ဂျင်နရေတာ

ဘရောင်ဇာအတွင်းသာ အလုပ်လုပ်သော လုံးဝ static ဖြစ်သည့် ကျယ်လောင်သော ဂီတထုတ်လုပ်ရေး ကိရိယာ။ သီချင်းတစ်ပုဒ် ထည့်သွင်းပြီး ပြင်းထန်မှုအဆင့် ရွေးပါ။ အကုန်လုံးကို JavaScript DSP ဖြင့် ဒေသတွင်းသာ ထုတ်လုပ်၍ တင်ပို့သည်။ ဆာဗာမရှိ၊ အပ်လုဒ်မရှိ၊ အကောင့်ဝင်စရာမလိုပါ — index.html ကိုသာ ဖွင့်ပါ။

## အဓိက လုပ်ဆောင်ချက်များ

- တဖြည်းဖြည်း ပြင်းထန်လာသော အဆင့်လေးဆင့်: Normal / Super / Pro Max / မီးပုံပွဲ ပေါက်ကွဲမှု၊ ပစ်မှတ် -8,0 မှ -3,5 LUFS
- JavaScript ဖြင့် sample အဆင့် သန့်စင်သော DSP: EQ, drive, hard clip, tanh saturation, bit-crush, compression/limiter, BS.1770-4 loudness နှင့် true-peak normalization
- ထည့်သွင်းနိုင်သည်: MP3, WAV, FLAC, OGG/OGA, M4A, AAC, Opus, AIFF/AIF, WebM (အမြင့်ဆုံး 300 MB / 10 မိနစ်)
- တင်ပို့မှု ဖော်မတ် ၇ မျိုး (WAV 16/24/32f, MP3, FLAC, OGG Opus, AIFF)၊ အဆင့် ၄ ဆင့်ပါ ZIP နှင့် 1600×1200 နှိုင်းယှဉ်ပုံ PNG
- အတွင်းပါ ပေါင်းစပ်ထားသော သရုပ်ပြသီချင်း ၂ ပုဒ်၊ A/B နှိုင်းယှဉ်မှုနှင့် အလိုအလျောက် DSP/တင်ပို့မှု စမ်းသပ်ချက်များ

## အမြန်စတင်ရန်

Chrome / Edge 120+ တွင် `index.html` ကို ဖွင့်ပါ သို့မဟုတ် [တိုက်ရိုက်သရုပ်ပြ](https://ztolh.github.io/zaomai-studio/) သို့ သွားပါ။
သီချင်းထည့်ပါ သို့မဟုတ် သရုပ်ပြရွေးပါ၊ အဆင့်ရွေးပါ၊ Start ကိုနှိပ်ပါ၊ A/B နှိုင်းယှဉ်ပြီး လိုအပ်သော ဖော်မတ်ဖြင့် တင်ပို့ပါ။
အလိုအလျောက် စမ်းသပ်ချက် (Node 18+):
```bash
node test/dsp.test.cjs
node test/export.test.cjs
```

## စနစ်လိုအပ်ချက်များ

ခေတ်မီဘရောင်ဇာ (Chrome / Edge 120+ အကြံပြု)။ OGG Opus တင်ပို့ရန် WebCodecs AudioEncoder ပါသော Chromium လိုအပ်သည်။

## မှတ်ချက်များ

- ထွက်ရှိလာသော အသံကို အလွန်ကျယ်လောင်အောင် ပြုပြင်ထားသည် (-8 မှ -4 LUFS ခန့်)၊ ပုံမှန် streaming ဂီတထက် အများကြီး ကျယ်သဖြင့် စနစ်အသံအတိုးအကျယ်ကို အနိမ့်ဆုံးမှ စတင်ပြီး နားကြပ်ကြာရှည်ဝတ်ဆင်ခြင်း ရှောင်ပါ။
- အသံကို လက်ရှိ tab ၏ မှတ်ဉာဏ်ထဲတွင်သာ ဖြည့်သွင်းပြီး ဘယ်သောအခါမျှ အပ်လုဒ်မလုပ်ပါ။

## လိုင်စင်နှင့် ကျေးဇူးတင်စကား

ပရောဂျက်ကုဒ်တွင် တိကျသော open-source လိုင်စင် မပါဝင်ပါ။ ပါဝင်သော lamejs / LAME သည် LGPL-3.0 ဖြစ်သည် — THIRD_PARTY_NOTICES.md ကို ကြည့်ပါ။

---

အသေးစိတ်၊ ဖန်သားပြင်ဓာတ်ပုံနှင့် နည်းပညာမှတ်ချက်များအတွက် ကြည့်ပါ [အပြည့်အစုံ တရုတ်စာရွက်စာတမ်း](README.md)

