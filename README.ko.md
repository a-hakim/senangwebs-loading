# SenangWebs Loading (SWL)

<!-- README translations -->
[English](README.md) | [Bahasa Melayu](README.ms.md) | [Español](README.es.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português (Brasil)](README.pt-BR.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md)
<!-- /README translations -->

> 이 번역은 기계 번역의 도움을 받았습니다. [영문 README](README.md)를 기준으로 참고하세요. 코드 예제와 API 식별자는 원문 그대로 유지됩니다.

SenangWebs Loading (SWL) 는 웹 애플리케이션에 맞춤형 로딩 화면을 제공하는 가벼운 자바스크립트 라이브러리입니다. 최소한의 설정으로 웹 페이지에 우아한 로딩 애니메이션을 추가하여 페이지 로딩 중에 사용자 경험을 향상시킬 수 있습니다.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE.md)

<a id="features"></a>
## 특징

- DOM 로드 이전 인스턴트 로딩 지표
- 기존 프로젝트와 통합하기 쉽다
- 여러 종류의 로더: 스핀러, 펄싱 및 사용자 지정 이미지
- 로더 및 오버레이용 사용자 정의 가능한 색상
- 구성 가능한 오버레이 스택 레벨
- 배경 미묘한 효과 옵션
- 로딩 스크린의 가시성을 보장하기 위해 최소 기간 설정
- 우선 순위 로딩 - 페이지 내용 직전 표시
- 부드러운 회화 전환
- 이미지 사전 로딩 지원
- 의존도 없고, 순수한 바닐라 자바스크립트
- Tailwind CSS와 호환성
- 모든 현대 브라우저에서 반응하고 작동합니다

<a id="examples"></a>
## 예제
[https://unpkg.com/senangwebs-loading@latest/examples/index.html](https://unpkg.com/senangwebs-loading@latest/examples/index.html)

<a id="installation"></a>
## 설치

<a id="using-npm"></a>
### npm를 사용

```bash
npm install senangwebs-loading
```

<a id="using-a-cdn"></a>
### CDN 를 사용 하는 것

SenangWebs Loading를 HTML 파일의 헤드 섹션에 지연 속성으로 포함하십시오:

```html
<head>
  <script src="https://unpkg.com/senangwebs-loading@latest/dist/swl.js" defer></script>
</head>
```

<a id="usage"></a>
## 사용

1. SWL 자바스크립트 파일을 HTML의 헤드 섹션에 추가하여:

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

2. `data-swl` 속성과 모든 사용자 정의 옵션을 가진 div 요소를 추가합니다.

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
## 구성 옵션

다음 데이터 속성을 사용하여 로더를 사용자 정의 할 수 있습니다.

| 속성 | 기본 설정 | 설명 |
|---|---:|---|
| `data-swl-type` | `spinner` | 로더 타입: `spinner`, `pulse`또는 `image` |
| `data-swl-color` | `#000000` | 스피너 또는 파동 색상 |
| `data-swl-image` | 아무 것도 없습니다 | 사용자 지정 이미지 로더의 URL |
| `data-swl-duration` | `0` | 밀리초에서 최소 표시 기간 |
| `data-swl-bg-color` | `#ffffff` | 초복 배경 색상 |
| `data-swl-bg-opacity` | `0.8` | 초복 배경 불투명성 |
| `data-swl-bg-blur` | `0` | 픽셀로 배경 흐릿함 |
| `data-swl-z-index` | `9999` | 오버레이 스택 레벨; 구성된 값은 기본값을 우월합니다 |

<a id="performance-best-practices"></a>
## 성능 우수 실습

1. 글씨를 더더 속성으로 머리 속에 넣으십시오:
```html
<head>
  <script src="path/to/swl.js" defer></script>
</head>
```

2. 사용자 지정 로더 이미지를 미리 로드:
```html
<head>
  <link rel="preload" href="path/to/loader.gif" as="image">
</head>
```

3. 적절한 최소 기간을 사용하십시오.
- 작은 페이지: 500-1000ms
- 중간 페이지: 1000-2000ms
- 컨텐츠가 많은 페이지: 2000-3000ms

4. 응용 프로그램과 일치하는 z 지표를 선택하십시오:
- 기본값은 `9999`
- 로더가 응용 모달 위에 나타나야 할 경우 더 높은 값을 사용하십시오
- 선택된 애플리케이션 UI가 여전히 가시될 때 낮은 값을 사용한다

<a id="examples-1"></a>
## 예제

<a id="default-spinner"></a>
### 기본 스피너

```html
<div data-swl data-swl-color="#007bff" data-swl-duration="2000"></div>
```

<a id="pulsing-loader-with-custom-color"></a>
### 맞춤형 색상 로더

```html
<div data-swl data-swl-type="pulse" data-swl-color="#ff0000" data-swl-duration="3000"></div>
```

<a id="custom-image-loader"></a>
### 사용자 지정 이미지 로더

```html
<div data-swl data-swl-type="image" data-swl-image="/path/to/your/loader.gif" data-swl-duration="2500"></div>
```

<a id="customized-overlay"></a>
### 맞춤형 겹판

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
### 사용자 지정 로더 콘텐츠

```html
<div data-swl data-swl-duration="2000">
  <div class="custom-loader">Loading...</div>
</div>
```

<a id="browser-support"></a>
## 브라우저 지원

SenangWebs Loading는 다음과 같은 모든 현대 브라우저에서 작동합니다.

- 크롬
- 파이어폭스
- 사파리
- 가장자리
- 오페라

<a id="contributing"></a>
## 공헌

기증은 환영합니다! 당첨 신청서를 제출할 수 있습니다.

<a id="license"></a>
## 라이센스

이 프로젝트는 MIT 라이선스에 따라 라이센스를 받았습니다. 자세한 내용은 [LICENSE.md](LICENSE.md) 파일을 참조하십시오.

<a id="acknowledgments"></a>
## 감사

- 웹 개발 커뮤니티의 다양한 로딩 스크린 라이브러리에서 영감을 받았습니다.
- 이 도서관을 개선하는데 기여한 모든 공헌자들에게 감사드립니다.

<a id="support"></a>
## 지원

문제가 발생하거나 질문이 있다면 GitHub 저장소에 문제를 제출하십시오.
