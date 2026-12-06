# SenangWebs Loading (SWL)

<!-- README translations -->
[English](README.md) | [Bahasa Melayu](README.ms.md) | [Español](README.es.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português (Brasil)](README.pt-BR.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md)
<!-- /README translations -->

> यह अनुवाद मशीन की सहायता से किया गया है। [अंग्रेज़ी README](README.md) को मुख्य संदर्भ मानें। कोड के उदाहरण और API पहचानकर्ता मूल रूप में रखे गए हैं।

SenangWebs Loading (SWL) एक हल्का जावास्क्रिप्ट लाइब्रेरी है जो वेब अनुप्रयोगों के लिए अनुकूलन योग्य लोडिंग स्क्रीन प्रदान करती है। न्यूनतम सेटअप के साथ, आप अपने वेब पृष्ठों में सुरुचिपूर्ण लोडिंग एनीमेशन जोड़ सकते हैं, जिससे पृष्ठ लोड होने के दौरान उपयोगकर्ता अनुभव में सुधार होता है।

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE.md)

<a id="features"></a>
## विशेषताएं

- DOM लोड से पहले तत्काल लोड करने का सूचक
- मौजूदा परियोजनाओं के साथ एकीकृत करने में आसान
- कई लोडर प्रकारः स्पिनर, पल्सिंग और कस्टम छवि
- लोडर और ओवरले के लिए अनुकूलन योग्य रंग
- विन्यास योग्य ओवरलैप स्टैकिंग स्तर
- पृष्ठभूमि धुंधला प्रभाव विकल्प
- लोड स्क्रीन की दृश्यता सुनिश्चित करने के लिए न्यूनतम अवधि सेटिंग
- प्राथमिकता लोडिंग - पृष्ठ सामग्री से तुरंत पहले दिखाता है
- सुचारू रूप से फीका होने वाले संक्रमण
- छवि प्रीलोडिंग समर्थन
- कोई निर्भरता नहीं, शुद्ध वैनिला जावास्क्रिप्ट
- Tailwind CSS के साथ संगत
- उत्तरदायी और सभी आधुनिक ब्राउज़रों पर काम करता है

<a id="examples"></a>
## उदाहरण
[https://unpkg.com/senangwebs-loading@latest/examples/index.html](https://unpkg.com/senangwebs-loading@latest/examples/index.html)

<a id="installation"></a>
## स्थापना

<a id="using-npm"></a>
### npm का उपयोग करना

```bash
npm install senangwebs-loading
```

<a id="using-a-cdn"></a>
### सीडीएन का उपयोग करना

अपने HTML फ़ाइल के शीर्ष अनुभाग में SenangWebs Loading को डिफर विशेषता के साथ शामिल करेंः

```html
<head>
  <script src="https://unpkg.com/senangwebs-loading@latest/dist/swl.js" defer></script>
</head>
```

<a id="usage"></a>
## उपयोग

1. अपने HTML के हेड सेक्शन में SWL जावास्क्रिप्ट फ़ाइल को डिफर के साथ शामिल करेंः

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

2. `data-swl` विशेषता और किसी भी अनुकूलन विकल्प के साथ एक div तत्व जोड़ेंः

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
## विन्यास विकल्प

आप निम्न डेटा गुणों का उपयोग करके लोडर अनुकूलित कर सकते हैंः

| विशेषता | डिफ़ॉल्ट | विवरण |
|---|---:|---|
| `data-swl-type` | `spinner` | लोडर प्रकारः `spinner`, `pulse`या `image` |
| `data-swl-color` | `#000000` | स्पिनर या पल्स रंग |
| `data-swl-image` | कोई नहीं | कस्टम छवि लोडर के लिए URL |
| `data-swl-duration` | `0` | मिलिसेकंड में न्यूनतम प्रदर्शन अवधि |
| `data-swl-bg-color` | `#ffffff` | ओवरले पृष्ठभूमि रंग |
| `data-swl-bg-opacity` | `0.8` | ओवरलैप पृष्ठभूमि अस्पष्टता |
| `data-swl-bg-blur` | `0` | पिक्सल में पृष्ठभूमि धुंधला |
| `data-swl-z-index` | `9999` | ओवरलैप स्टैकिंग स्तर; कॉन्फ़िगर मान डिफ़ॉल्ट को ओवरलैप करता है |

<a id="performance-best-practices"></a>
## प्रदर्शन सर्वोत्तम प्रथाएँ

1. डिफर विशेषता के साथ सिर में स्क्रिप्ट रखेंः
```html
<head>
  <script src="path/to/swl.js" defer></script>
</head>
```

2. पूर्व लोड कस्टम लोडर छवियोंः
```html
<head>
  <link rel="preload" href="path/to/loader.gif" as="image">
</head>
```

3. उपयुक्त न्यूनतम अवधि का प्रयोग करेंः
- छोटे पृष्ठों के लिएः 500-1000ms
- मध्यम पृष्ठों के लिएः 1000-2000ms
- सामग्री-भारी पृष्ठों के लिएः 2000-3000ms

4. एक z- सूचकांक चुनें जो आपके आवेदन से मेल खाता हैः
- डिफ़ॉल्ट `9999` है
- लोडर को एप्लिकेशन मॉडल्स के ऊपर दिखने पर एक उच्च मूल्य का उपयोग करें
- चयनित एप्लिकेशन यूआई दिखाई देने पर कम मान का उपयोग करें

<a id="examples-1"></a>
## उदाहरण

<a id="default-spinner"></a>
### डिफ़ॉल्ट स्पिनर

```html
<div data-swl data-swl-color="#007bff" data-swl-duration="2000"></div>
```

<a id="pulsing-loader-with-custom-color"></a>
### कस्टम रंग के साथ पल्सिंग लोडर

```html
<div data-swl data-swl-type="pulse" data-swl-color="#ff0000" data-swl-duration="3000"></div>
```

<a id="custom-image-loader"></a>
### कस्टम छवि लोडर

```html
<div data-swl data-swl-type="image" data-swl-image="/path/to/your/loader.gif" data-swl-duration="2500"></div>
```

<a id="customized-overlay"></a>
### अनुकूलित ओवरले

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
### कस्टम लोडर सामग्री

```html
<div data-swl data-swl-duration="2000">
  <div class="custom-loader">Loading...</div>
</div>
```

<a id="browser-support"></a>
## ब्राउज़र समर्थन

SenangWebs Loading सभी आधुनिक ब्राउज़रों पर काम करता है, जिसमें शामिल हैंः

- क्रोम
- फ़ायरफ़ॉक्स
- सफारी
- किनारा
- ओपेरा

<a id="contributing"></a>
## योगदान

योगदान का स्वागत है! कृपया एक ड्रॉप अनुरोध प्रस्तुत करने के लिए स्वतंत्र महसूस करें।

<a id="license"></a>
## लाइसेंस

इस परियोजना को एमआईटी लाइसेंस के तहत लाइसेंस दिया गया है - विवरण के लिए [LICENSE.md](LICENSE.md) फ़ाइल देखें।

<a id="acknowledgments"></a>
## प्रशंसा

- वेब विकास समुदाय में विभिन्न लोडिंग स्क्रीन पुस्तकालयों से प्रेरित
- इस पुस्तकालय को बेहतर बनाने में मदद करने वाले सभी योगदानकर्ताओं का धन्यवाद

<a id="support"></a>
## सहायता

यदि आपको कोई समस्या है या प्रश्न हैं, तो कृपया GitHub रिपॉजिटरी में एक समस्या दर्ज करें।
