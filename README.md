<div align="center">

# Chromium Tribe · قبيلة كروميوم

**الكود المصدري للموقع التعريفي التفاعلي لقبيلة كروميوم، بواجهة عربية وإنجليزية.**

The source code of an interactive Arabic and English website for the Chromium Tribe.

![HTML5](https://img.shields.io/badge/HTML5-orange?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
[![License](https://img.shields.io/badge/License-Apache--2.0-blue)](LICENSE)

</div>

---

## 📖 حول المشروع · About

موقع ثابت يعرّف **قبيلة كروميوم** وشروط الانضمام إليها، ويوفّر أداة تفاعلية لمعاينة اسم العضو وإشارة العضوية ونسخهما.
يدعم الموقع اللغتين العربية والإنجليزية، مع تخطيطي الكتابة من اليمين إلى اليسار (RTL) ومن اليسار إلى اليمين (LTR).

A static website introducing the **Chromium Tribe** and its membership rules. It includes an interactive tool for previewing and copying a member name and membership tag.
The site supports Arabic and English, with both right-to-left (RTL) and left-to-right (LTR) layouts.

<!-- أضف هنا لقطة شاشة أو رابط العرض المباشر | Add a screenshot or live demo link here
![Preview](docs/preview.png)
-->

## ✨ المميزات · Features

- واجهة ثنائية اللغة مع تبديل فوري بين العربية والإنجليزية.
- تخطيط RTL/LTR تلقائي حسب اللغة المختارة.
- أداة تفاعلية لمعاينة اسم العضو وإشارة العضوية ونسخهما.
- خطوط مخصصة مضمّنة (IBM Plex Sans وIBM Plex Sans Arabic).
- بدون JavaScript أو إطار عمل أو نظام بناء أو واجهة خلفية.

---

- Instant switching between Arabic and English.
- Automatic RTL/LTR layout based on the selected language.
- Interactive preview and copy tool for member names and tags.
- Bundled custom fonts (IBM Plex Sans and IBM Plex Sans Arabic).
- No JavaScript, framework, build step, or backend.

## 🖥️ التشغيل · Getting Started

لا يحتاج المشروع إلى تثبيت حزم أو إعداد خادم خلفي.

No dependencies or backend setup are required.

### تشغيل مباشر · Open Directly

افتح ملف `index.html` في المتصفح.

Open `index.html` in your browser.

### تشغيل عبر خادم محلي · Run a Local Server

من داخل مجلد المشروع، نفّذ:

From the project folder, run:

```bash
python -m http.server 8000
```

ثم افتح · Then open:

```text
http://localhost:8000
```

## 📁 هيكل المشروع · Project Structure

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
>
> **Note:** Keep the font files in `fonts/` with the filenames shown above for the custom typography to work.

## 🧰 التقنيات · Built With

| التقنية · Technology | الاستخدام · Usage |
|---|---|
| HTML5 | بنية الصفحة ومحتواها · Page structure and content |
| CSS3 | التصميم والتجاوب والحركات · Styling, responsiveness, animations |
| IBM Plex Sans | الخط الإنجليزي · English typeface |
| IBM Plex Sans Arabic | الخط العربي · Arabic typeface |

## ✏️ التخصيص · Customization

يمكن تعديل محتوى الصفحة وشروط العضوية وترجماتها مباشرة من `index.html`.

Page content, membership rules, and translations can be edited directly in `index.html`.

## 🤝 المساهمة · Contributing

المساهمات مرحّب بها، مثل تحسين الترجمة أو اقتراح تعديلات على الشروط أو إصلاح الأخطاء:

1. انسخ المستودع (Fork).
2. أنشئ فرعًا جديدًا لتعديلك.
3. أرسل طلب دمج (Pull Request) مع وصف مختصر للتغيير.

Contributions are welcome, including translation improvements, suggested changes to the membership rules, and bug fixes:

1. Fork the repository.
2. Create a branch for your change.
3. Open a Pull Request with a short description.

## 📝 ملاحظات · Notes

- لا توجد قاعدة بيانات أو واجهة خلفية، ولا يستخدم المشروع JavaScript.

---

- There is no database or backend, and the project does not use JavaScript.

---

## 📄 الترخيص · License

هذا المشروع مرخّص بموجب **Apache License 2.0**. راجع ملف [`LICENSE`](LICENSE) للاطلاع على النص الكامل.

خطوط IBM Plex مرخّصة بموجب **SIL Open Font License 1.1** (OFL-1.1)، وتخضع لشروطها الخاصة.

This project is licensed under the **Apache License 2.0**. See [`LICENSE`](LICENSE) for the full text.

The IBM Plex fonts are licensed under the **SIL Open Font License 1.1** (OFL-1.1) and remain subject to its terms.

<div align="center">

**Chromium Tribe · قبيلة كروميوم**

</div>
