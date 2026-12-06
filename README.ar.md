# SenangWebs Loading (SWL)

<!-- README translations -->
[English](README.md) | [Bahasa Melayu](README.ms.md) | [Español](README.es.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português (Brasil)](README.pt-BR.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md)
<!-- /README translations -->

> أُنجزت هذه الترجمة بمساعدة الترجمة الآلية. يُرجى الرجوع إلى [ملف README باللغة الإنجليزية](README.md) بوصفه المرجع الأساسي. تبقى أمثلة الشيفرة ومعرّفات API كما هي.

SenangWebs Loading (SWL) هي مكتبة JavaScript خفيفة الوزن توفر شاشات تحميل قابلة للتخصيص لتطبيقات الويب. مع الحد الأدنى من الإعدادات، يمكنك إضافة الرسوم المتحركة الرائعة لصفحاتك الإلكترونية، وتعزيز تجربة المستخدم أثناء تحميل الصفحة.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE.md)

<a id="features"></a>
## الخصائص

- مؤشر التحميل الفوري قبل تحميل DOM
- سهلة التكامل مع المشاريع القائمة
- أنواع متعددة من الشحنات: المتحرك، النبض، والصورة المخصصة
- ألوان قابلة للتخصيص لتحميلات وتغطية
- مستوى التعبئة القابل للتشغيل
- خيار تأثير الضباب الخلفي
- تحديد الحد الأدنى من المدة لضمان رؤية شاشة التحميل
- تحميل الأولويات - يظهر مباشرة قبل محتوى الصفحة
- الانتقالات السلسة للتلاشى
- دعم تحميل الصور مسبقًا
- لا تعتمد، الفانيليا النقية جاوا سكريبت
- متوافق مع CSS Tailwind
- يستجيب ويعمل على جميع المتصفحات الحديثة

<a id="examples"></a>
## أمثلة
[https://unpkg.com/senangwebs-loading@latest/examples/index.html](https://unpkg.com/senangwebs-loading@latest/examples/index.html)

<a id="installation"></a>
## التثبيت

<a id="using-npm"></a>
### باستخدام npm

```bash
npm install senangwebs-loading
```

<a id="using-a-cdn"></a>
### استخدام CDN

إدراج SenangWebs Loading في القسم الرئيسي لملف HTML الخاص بك مع سمة تأجيل:

```html
<head>
  <script src="https://unpkg.com/senangwebs-loading@latest/dist/swl.js" defer></script>
</head>
```

<a id="usage"></a>
## استخدام

1. إضافة ملف SWL JavaScript في قسم الرأس من HTML الخاص بك مع تأجيل:

```html
<!-- If installed via npm -->
<head>
  <script src="path/to/swl.js" defer></script>
</head>

<!-- Or if using unpkg -->
<head>
  <script src="https://unpkg.com/senangwebs-loading@latest/dist/swl.js" defer></script>
</head>
```

2. إضافة عنصر div مع سمة `data-swl` وأي خيارات تخصيص:

```html
<div 
  data-swl 
  data-swl-type="spinner" 
  data-swl-color="#007bff" 
  data-swl-duration="2000"
  data-swl-bg-color="#ffffff"
  data-swl-bg-opacity="0.8"
  data-swl-bg-blur="5"
  data-swl-z-index="9999"
>
  <!-- Optional: Custom loader content -->
</div>
```

<a id="configuration-options"></a>
## خيارات الإعداد

يمكنك تخصيص المحمول باستخدام صفات البيانات التالية:

| سمة | الافتراضي | وصف |
|---|---:|---|
| `data-swl-type` | `spinner` | نوع الحمولة: `spinner`, `pulse`أو `image` |
| `data-swl-color` | `#000000` | لون الدوران أو النبض |
| `data-swl-image` | لا شيء | عنوان URL لتحميل الصورة المخصص |
| `data-swl-duration` | `0` | الحد الأدنى من مدة العرض في الميلي ثانية |
| `data-swl-bg-color` | `#ffffff` | لون الخلفية |
| `data-swl-bg-opacity` | `0.8` | ضبابية الخلفية من التغطية |
| `data-swl-bg-blur` | `0` | ضباب الخلفية في البيكسلات |
| `data-swl-z-index` | `9999` | مستوى التكثيف على الإطلاع. القيمة الموضحة تفوق القيمة الافتراضية |

<a id="performance-best-practices"></a>
## أفضل ممارسات الأداء

1. ضع النص في الرأس مع صفة تأجيل:
```html
<head>
  <script src="path/to/swl.js" defer></script>
</head>
```

2. تحميل الصور المخصصة لتحميل:
```html
<head>
  <link rel="preload" href="path/to/loader.gif" as="image">
</head>
```

3. استخدم الحد الأدنى المناسب:
- للصفحات الصغيرة: 500-1000ms
- للصفحات المتوسطة: 1000-2000ms
- للصفحات ذات المحتوى الثقيل: 2000-3000ms

4. اختر مؤشر z يطابق طلبك:
- الإعداد الافتراضي هو `9999`
- استخدم قيمة أعلى عندما يجب أن يظهر الحمولة فوق محركات التطبيق
- استخدم قيمة أقل عندما يظل واجهة استخدام التطبيق المحددة مرئية

<a id="examples-1"></a>
## أمثلة

<a id="default-spinner"></a>
### الدوارة الافتراضية

```html
<div data-swl data-swl-color="#007bff" data-swl-duration="2000"></div>
```

<a id="pulsing-loader-with-custom-color"></a>
### شحن نبض مع لون مخصص

```html
<div data-swl data-swl-type="pulse" data-swl-color="#ff0000" data-swl-duration="3000"></div>
```

<a id="custom-image-loader"></a>
### شحن الصور المخصص

```html
<div data-swl data-swl-type="image" data-swl-image="/path/to/your/loader.gif" data-swl-duration="2500"></div>
```

<a id="customized-overlay"></a>
### التغطية المخصصة

```html
<div 
  data-swl
  data-swl-type="spinner"
  data-swl-color="#00ff00" 
  data-swl-duration="3000" 
  data-swl-bg-color="#000000"
  data-swl-bg-opacity="0.5"
  data-swl-bg-blur="5"
  data-swl-z-index="10000">
</div>
```

<a id="custom-loader-content"></a>
### المحتوى المخصص لتحميل

```html
<div data-swl data-swl-duration="2000">
  <div class="custom-loader">Loading...</div>
</div>
```

<a id="browser-support"></a>
## دعم المتصفح

يعمل SenangWebs Loading على جميع المتصفحات الحديثة ، بما في ذلك:

- الكروم
- فايرفوكس
- سفاري
- الحافة
- الأوبرا

<a id="contributing"></a>
## المساهمة

المساهمات مرحب بها رجاءً لا تتردد في تقديم طلب السحب

<a id="license"></a>
## الترخيص

تم ترخيص هذا المشروع بموجب رخصة MIT - انظر ملف [LICENSE.md](LICENSE.md) للحصول على تفاصيل.

<a id="acknowledgments"></a>
## الاعتراف

- مستوحاة من مختلف مكتبات الشاشة التحميل في مجتمع تطوير الويب
- شكراً لكل المساهمين الذين ساعدوا في تحسين هذه المكتبة

<a id="support"></a>
## الدعم

إذا واجهت أي مشاكل أو كان لديك أسئلة، يرجى إرسال مشكلة في مخزن GitHub.
