<div align="center">

# 🌅 Royal Today — আজকের দিন, আজকের তথ্য

**বাংলা (বঙ্গাব্দ), ইংরেজি (খ্রীষ্টাব্দ) ও হিজরি (আরবি) ত্রয়ী ক্যালেন্ডার এবং সূর্যোদয়-সূর্যাস্তের স্বয়ংক্রিয় ১০৮০×১০৮০ সোশ্যাল মিডিয়া পোস্ট ও ওয়েব প্ল্যাটফর্ম।**

[![Live Website](https://img.shields.io/badge/🌐_লাইভ_ওয়েবসাইট-GitHub_Pages-065f46?style=for-the-badge)](https://royal-technologies.github.io/Royal-Today/)
[![Royal Technologies](https://img.shields.io/badge/🏢_কারিগরি_সহায়তা-Royal_Technologies-D4AF37?style=for-the-badge)](https://www.royaltechbd.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-047857?style=for-the-badge)](LICENSE)

[![Node.js](https://img.shields.io/badge/Node.js-22%2B-339933?style=flat-square&logo=node.js&logoColor=white)](https://nodejs.org/)
[![Renderer](https://img.shields.io/badge/Renderer-1080×1080_PNG-E34F26?style=flat-square)](templates/royal-today-card.js)
[![Styles](https://img.shields.io/badge/Card_Designs-200_Styles_(20×10)-B45309?style=flat-square)](templates/royal-today-card.js)
[![GitHub Actions](https://img.shields.io/badge/Automation-Daily_12:05_AM_BST-2088FF?style=flat-square&logo=github-actions&logoColor=white)](.github/workflows/daily-today.yml)

<br />

<a href="cards/today.png">
  <img src="cards/today.png" alt="Royal Today — আজকের দিন, আজকের তথ্য কার্ড" width="440" />
</a>

*চিত্র: প্রতিদিন স্বয়ংক্রিয়ভাবে প্রকাশিত আজকের ১০৮০×১০৮০ সোশ্যাল কার্ড (`cards/today.png`)*

</div>

---

## 🌟 প্রজেক্টের পরিচিতি (Overview)

**Royal Today (রয়েল টুডে)** হলো একটি স্বয়ংক্রিয় সোশ্যাল পোস্ট ও ত্রয়ী ক্যালেন্ডার প্ল্যাটফর্ম। এটি প্রতিদিন বাংলাদেশ সময় রাত **১২:০৫ টায়** বাংলা (বঙ্গাব্দ), হিজরি (আরবি) ও ইংরেজি (খ্রীষ্টাব্দ) তারিখ, সূর্যোদয়-সূর্যাস্তের নির্ভুল সময় এবং ঋতুর তথ্যসহ চমৎকার **১০৮০×১০৮০ পিক্সেল** সোশ্যাল মিডিয়া পোস্ট কার্ড ও প্রস্তুত ক্যাপশন (`cards/today.json`) তৈরি করে।

| বৈশিষ্ট্য | বিবরণ |
|:---|:---|
| 📅 **ত্রয়ী ক্যালেন্ডার সমন্বয়** | হিজরি (চাঁদ দেখা সমন্বয় `±১ দিন` অপশনসহ), বাংলা একাডেমি সংশোধিত বঙ্গাব্দ এবং খ্রীষ্টাব্দ তারিখ ও বার |
| ☀️ **সূর্য ও জ্যোতির্বৈজ্ঞানিক ইঞ্জিন** | NOAA সোলার অ্যালগরিদমের মাধ্যমে ঢাকা (`23.8103° N, 90.4125° E`) সহ বাংলাদেশের **২২টি জেলার** নির্ভুল সূর্যোদয় ও সূর্যাস্ত |
| 🍂 **ঋতু ও প্রভাতী দোয়া** | ঋতুর সঠিক তথ্য এবং পরিচ্ছন্ন প্রভাতী ইসলামিক শুভেচ্ছা ও নামাজের তাগিদ |
| 📤 **তাৎক্ষণিক শেয়ার ও কপি** | ব্রাউজারে লাইভ কাস্টমাইজার, এক ক্লিকে PNG ডাউনলোড, ক্লিপবোর্ড ইমেজ কপি (`Ctrl+V`), ওয়েব শেয়ার ও রেডি ক্যাপশন কপি |
| 🤖 **সম্পূর্ণ অটোমেশন** | পিসি চালু না রেখেই GitHub Actions-এ প্রতিদিন স্বয়ংক্রিয় কার্ড জেনারেশন ও আর্কাইভিং (`RT-YYYYMMDD.png`) |

---

## 🎨 রয়েল কার্ড আর্কিটেকচার (১০ থিম × ২০ লেআউট = ২০০ স্টাইল)

প্রতিটি কার্ড **১০৮০×১০৮০ পিক্সেল** রেজোলিউশনে অফলাইন সংরক্ষিত **Hind Siliguri** ও **Amiri** ফন্ট এবং খাঁটি ভেক্টর ইসলামী জ্যামিতির মাধ্যমে রেন্ডার হয়:

* 🛡️ **ডাইনামিক কনট্রাস্ট ইঞ্জিন:** গাঢ় ও হালকা—উভয় ধরনের ব্যাকগ্রাউন্ডের ক্ষেত্রেই টেক্সট স্বয়ংক্রিয়ভাবে হাই-কনট্রাস্টে রূপান্তরিত হয়।
* 🔤 **জিরো গ্লিফ ত্রুটি:** লিনাক্স, উইন্ডোজ বা মোবাইল—সর্বত্র ভাঙা বর্ণ বা বক্স (`□`) ছাড়াই পরিচ্ছন্ন রেন্ডারিং।
* 🏷️ **পরিচ্ছন্ন ফুটার বিন্যাস:** কার্ডের নিচে ভারসাম্যপূর্ণ ফুটারে `Royal Today` • `আজকের দিন, আজকের তথ্য` • `www.royaltechbd.com`।

<details>
<summary>🖼️ <b>১০টি রয়েল কালার থিম ও ২০টি ডিজাইন লেআউটের পূর্ণ তালিকা দেখতে ক্লিক করুন</b></summary>

<br />

| স্থাপত্য ফ্রেম (১–১০) | সিনিক ও ক্যানভাস ব্যাকগ্রাউন্ড (১১–২০) | ১০টি রয়েল কালার থিম |
|:---|:---|:---|
| `mihrab-arch` (মেহরাব আর্চ) | `scenic-mountain-twilight` (গোধূলি বেলার পাহাড়) | `royal-emerald` (পান্না সবুজ) |
| `royal-minimal` (রাজকীয় মিনিমালিজম) | `scenic-kaaba-parchment` (ভিন্টেজ কাবা পাণ্ডুলিপি) | `midnight-navy` (গভীর নীলকান্ত) |
| `geometric-mandala` (ইসলামিক রজেট ও মান্ডালা) | `scenic-rehal-quran` (কাঠের রেহাল ও কোরআন) | `imperial-black` (কাবার গিলাফ ও সোনা) |
| `illuminated-manuscript` (মদিনা পাণ্ডুলিপি ফ্রেম) | `scenic-desert-stars` (তারকাময় মরুভূমি) | `warm-parchment` (মদিনা পাণ্ডুলিপি) |
| `iznik-tiles` (অটোমান ইজনিক টাইলস) | `scenic-golden-clouds` (সোনালী সূর্যাস্ত মেঘমালা) | `royal-maroon` (দামেস্ক মেরুন) |
| `architectural-pillars` (রাজকীয় স্তম্ভ ও তোরণ) | `scenic-mosque-dusk` (গোধূলি মসজিদ গম্বুজ) | `ottoman-turquoise` (অটোমান ফিরোজা) |
| `celestial-crescent` (হিলাল ও গ্যালাক্সি) | `scenic-medina-sanctuary` (মদিনার শ্যামলিম প্রাঙ্গণ) | `desert-amber` (মরু জাফরান ও অ্যাম্বার) |
| `alhambra-palace` (আন্দালুসীয় আলহামব্রা) | `scenic-alabaster-gold` (শুভ্র আইভরি ও সোনা) | `amethyst-violet` (রাজকীয় বেগুনি) |
| `octagram-medallion` (আটকোণা মেডেলিয়ন) | `scenic-crimson-horizon` (রক্তিম দামেস্ক দিগন্ত) | `andalusian-olive` (আন্দালুসীয় অলিভ) |
| `kiswah-gold-ribbon` (কাবার গিলাফ ফিতা) | `scenic-kiswah-night` (কাবার কালো রেশম) | `classic-ivory` (শুভ্র মুক্তা আইভরি) |

</details>

---

## ⏰ রাত ১২:০৫ টায় অটোমেশন ও লাইভ ফিড

* 🖼️ **আজকের ইমেজ (Raw PNG):** [`cards/today.png`](https://raw.githubusercontent.com/Royal-Technologies/Royal-Today/main/cards/today.png)
* 📋 **আজকের ক্যাপশন ও ডেটা (Raw JSON):** [`cards/today.json`](https://raw.githubusercontent.com/Royal-Technologies/Royal-Today/main/cards/today.json)

| অটোমেশন মাধ্যম | বাংলাদেশ সময় (BST) | আন্তর্জাতিক / কনফিগ | ফাইল |
|:---|:---|:---|:---|
| **GitHub Actions ক্লাউড রানার** | প্রতিদিন রাত **১২:০৫ AM** | `cron: '5 18 * * *'` (`18:05 UTC`) | [`.github/workflows/daily-today.yml`](.github/workflows/daily-today.yml) |
| **Windows Task Scheduler** | প্রতিদিন রাত **১২:০৫ AM** | `12:05AM` ডেইলি ট্রিগার | [`scripts/setup-scheduler.ps1`](scripts/setup-scheduler.ps1) |
| **৬০-দিন নিষ্ক্রিয়তা প্রতিরোধক** | প্রতি রোববার | `cron: '0 0 * * 0'` (`00:00 UTC`) | [`.github/workflows/keepalive.yml`](.github/workflows/keepalive.yml) |

### ম্যানুয়ালি ওয়েব বা লোকাল শিডিউলার চালানো
* **গিটহাব থেকে ম্যানুয়াল রান:** রিপোজিটরির **Actions** ট্যাব ➔ **"Royal Today - Daily Card Generator"** ➔ **Run workflow**।
* **উইন্ডোজ শিডিউলার রেজিস্টার (প্রজেক্টের মূল ফোল্ডার থেকে PowerShell as Administrator):**
  ```powershell
  powershell -ExecutionPolicy Bypass -File scripts\setup-scheduler.ps1
  ```
* **লোকাল শিডিউলার দ্রুত টেস্ট ও আনরেজিস্টার:**
  ```powershell
  powershell -File scripts\trigger-today.ps1
  Unregister-ScheduledTask -TaskName "RoyalToday_DailyGenerator" -Confirm:$false
  ```

---

## 📁 প্রজেক্ট স্ট্রাকচার

```text
Royal Today/
├── index.html                    # রেসপনসিভ লাইভ কার্ড প্রিভিউ ও কাস্টমাইজার ওয়েব অ্যাপ
├── package.json                  # প্রজেক্ট কনফিগারেশন ও npm স্ক্রিপ্ট
├── LICENSE                       # MIT লাইসেন্স
├── assets/
│   ├── favicon.svg               # ব্র্যান্ড আইকন
│   ├── css/style.css             # ডার্ক/লাইট মোড গ্লাস-মরফিজম স্টাইল
│   ├── js/
│   │   ├── calendar-calc.js      # বাংলা, হিজরি, খ্রীষ্টাব্দ ও NOAA সূর্য সময়সূচি ইঞ্জিন
│   │   └── app.js                # ইন্টারেক্টিভ কন্ট্রোল ও লাইভ ক্যানভাস রেন্ডারিং
│   └── fonts/                    # অফলাইন ফন্টসমূহ (Hind Siliguri, Amiri)
├── templates/
│   └── royal-today-card.js       # ১০৮০×১০৮০ ক্যানভাস ইঞ্জিন (১০ থিম × ২০ লেআউট)
├── scripts/
│   ├── generate-today.js         # দৈনিক কার্ড ও JSON ক্যাপশন জেনারেটর
│   ├── setup-scheduler.ps1       # Windows Task Scheduler সেটআপ (রাত ১২:০৫ AM)
│   └── trigger-today.ps1         # লোকাল ম্যানুয়াল ট্রিগার স্ক্রিপ্ট
├── cards/
│   ├── today.png                 # আজকের পোস্ট-রেডি কার্ড (১০৮০×১০৮০ PNG)
│   ├── today.json                # ক্যাপশন, তারিখ ও সূর্য সময়সূচির মেটাডাটা
│   └── RT-YYYYMMDD.png           # তারিখ অনুযায়ী সংরক্ষিত আর্কাইভ কার্ড
└── .github/workflows/
    ├── daily-today.yml           # প্রতিদিন রাত ১২:০৫ টায় স্বয়ংক্রিয় ক্লাউড রানার
    └── keepalive.yml             # ৬০ দিন নিষ্ক্রিয়তা প্রতিরোধক ওয়ার্কফ্লো
```

---

## 🚀 লোকাল ব্যবহার ও কমান্ডসমূহ

```bash
# ১. ডিপেন্ডেন্সি ইনস্টল
npm install

# ২. আজকের কার্ড ও ক্যাপশন জেনারেট করা
npm run generate

# ৩. নির্দিষ্ট থিম ও লেআউটে জেনারেট করা
node scripts/generate-today.js --theme=royal-emerald --layout=mihrab-arch

# ৪. নির্দিষ্ট তারিখ, জেলা ও হিজরি চাঁদ সমন্বয়সহ রান করা
node scripts/generate-today.js --date=2026-12-01 --district=chittagong --hijri-offset=0
```

* **ওয়েব ভিউয়ার:** সরাসরি [GitHub Pages](https://royal-technologies.github.io/Royal-Today/) ভিজিট করুন অথবা প্রজেক্টের `index.html` ফাইলটি যেকোনো ব্রাউজারে ওপেন করুন।

<details>
<summary>📜 <b>প্রস্তুত ক্যাপশন নমুনা (`cards/today.json`) দেখতে ক্লিক করুন</b></summary>

```text
আসসালামুআলাইকুম
শুভ সকাল

আজ মঙ্গলবার
২০ জমাদিউস সানি ১৪৪৮ হিজরী
১৬ এ অগ্রহায়ণ ১৪৩৩ বঙ্গাব্দ
০১ ডিসেম্বর ২০২৬ খ্রীষ্টাব্দ
সূর্যোদয়-৬:২৪ ও সূর্যাস্ত-৫:১১(ঢাকা)
এখন হেমন্তকাল

সময়মত নামাজ পড়ুন
সর্বদা আল্লাহকে স্মরণ করুন
আনন্দময় কাটুক আপনার সারাদিন।

#RoyalToday #SubhoSokal #BanglaCalendar #HijriCalendar #SunriseSunset #Dhaka #Bangladesh #RoyalTechnologies
```

</details>

---

## 🏢 নির্মাতা ও কারিগরি সহায়তা (Developer & Contact)

<div align="center">

### **Royal Technologies**
*আধুনিক ওয়েব অ্যাপ্লিকেশন, অটোমেশন ইঞ্জিন ও এন্টারপ্রাইজ সফটওয়্যার সমাধান*

| বিবরণ | তথ্য |
|:---|:---|
| 🏛️ **প্রতিষ্ঠান** | **Royal Technologies** |
| 📍 **ঠিকানা** | D - 408, Housing Estate, Kushtia -7000 |
| 📧 **ইমেইল** | [info@royaltechbd.com](mailto:info@royaltechbd.com) |
| 🌐 **ওয়েবসাইট** | [https://www.royaltechbd.com](https://www.royaltechbd.com) |
| 📞 **মোবাইল / হটলাইন** | [`01552333272`](tel:+8801552333272) |

<br />

[![Website](https://img.shields.io/badge/🌐_Visit_Website-www.royaltechbd.com-065f46?style=for-the-badge)](https://www.royaltechbd.com)
[![Email](https://img.shields.io/badge/📧_Email-info@royaltechbd.com-D4AF37?style=for-the-badge)](mailto:info@royaltechbd.com)
[![Call](https://img.shields.io/badge/📞_Call-01552333272-0F172A?style=for-the-badge)](tel:+8801552333272)

</div>

---

<div align="center">

📜 **লাইসেন্স:** [MIT License](LICENSE) &nbsp;•&nbsp; © **Royal Technologies** — *D - 408, Housing Estate, Kushtia -7000*

</div>
