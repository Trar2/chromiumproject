<div align="center">

# Chromium Tribe | قبيلة كروميوم

**موقع تعريفي تفاعلي لقبيلة كروميوم، بواجهة عربية وإنجليزية.**  
An interactive Arabic and English website for the Chromium Tribe.

![HTML5](https://img.shields.io/badge/HTML5-orange?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-yellow?logo=javascript&logoColor=black)
![License](https://img.shields.io/badge/License-Apache--2.0-blue)

</div>

---

## 📖 حول المشروع | About

موقع ثابت يعرّف **قبيلة كروميوم** وشروط الانضمام إليها، ويوفر أداة تفاعلية لمعاينة اسم العضو وإشارة العضوية ونسخهما.

A static website introducing the **Chromium Tribe** and its membership rules. It also includes an interactive tool for previewing and copying a member name and membership tag.

يدعم الموقع اللغتين العربية والإنجليزية، مع تخطيطي الكتابة من اليمين إلى اليسار (RTL) ومن اليسار إلى اليمين (LTR).

The website supports Arabic and English, including right-to-left (RTL) and left-to-right (LTR) layouts.

## ✨ المميزات | Features

- 🌐 **لغتان:** التبديل بين العربية والإنجليزية.
- 🪪 **معاينة مباشرة:** معاينة اسم العضو وإشارة العضوية أثناء الكتابة.
- 📋 **نسخ سريع:** نسخ الاسم والإشارة إلى الحافظة.
- 🔎 **التحقق من الاسم:** التحقق من توافق الأحرف مع اللغة المختارة.
- 🚫 **رسائل رفض تفاعلية:** الأسماء أو الإشارات التي تحتوي على `fire` أو `فاير` تعرض شاشة رفض برسالة عشوائية.
- 📱 **تصميم متجاوب:** مناسب للشاشات الكبيرة والهواتف.
- ♿ **مراعاة إمكانية الوصول:** تسميات للحقول ومؤشرات تركيز ودعم إعداد تقليل الحركة.

## 🖥️ التشغيل | Getting Started

لا يحتاج المشروع إلى تثبيت حزم أو إعداد خادم خلفي.

No dependencies or backend setup are required.

### تشغيل مباشر | Open Directly

افتح ملف `index.html` باستخدام المتصفح.

Open `index.html` in your browser.

### تشغيل عبر خادم محلي | Run a Local Server

من داخل مجلد المشروع، نفّذ:

```bash
python -m http.server 8000
```

ثم افتح:

```text
http://localhost:8000
```

## 📁 هيكل المشروع | Project Structure

```text
chromium-tribe/
├── index.html
├── chromium-icon.svg
├── fonts/
│   ├── IBMPlexSansArabic-Regular.woff2
│   ├── IBMPlexSansArabic-Medium.woff2
│   ├── IBMPlexSansArabic-SemiBold.woff2
│   ├── IBMPlexSansArabic-Bold.woff2
│   ├── IBMPlexSans-Regular.woff2
│   ├── IBMPlexSans-Medium.woff2
│   ├── IBMPlexSans-SemiBold.woff2
│   └── IBMPlexSans-Bold.woff2
└── LICENSE
```

> **ملاحظة:** تأكد من وجود ملفات الخطوط داخل `fonts/` وبالأسماء الموضحة أعلاه حتى تظهر الخطوط المخصصة بشكل صحيح.  
> **Note:** Keep the font files in `fonts/` with the filenames shown above for the custom typography to work.

## 🧰 التقنيات | Built With

| التقنية | الاستخدام |
|---|---|
| HTML5 | بنية الصفحة ومحتواها |
| CSS3 | التصميم والتجاوب والحركات |
| Vanilla JavaScript | التفاعل والتحقق وتبديل اللغة والنسخ |
| IBM Plex Sans | الخط الإنجليزي |
| IBM Plex Sans Arabic | الخط العربي |

## 📝 ملاحظات | Notes

- المشروع لا يستخدم إطار عمل JavaScript أو نظام بناء.
- لا توجد قاعدة بيانات أو واجهة خلفية؛ تعمل التفاعلات داخل المتصفح.
- قد تتطلب خاصية النسخ بيئة آمنة مثل `localhost` أو HTTPS.
- يمكن تعديل محتوى الصفحة وشروط العضوية من `index.html`.

---

## 📄 الترخيص | License

هذا المشروع مرخّص بموجب **Apache License 2.0**. راجع ملف [`LICENSE`](LICENSE) للاطلاع على نص الترخيص.

This project is licensed under the **Apache License 2.0**. See [`LICENSE`](LICENSE) for the full license text.

<div align="center">

**Chromium Tribe · قبيلة كروميوم**

</div>
