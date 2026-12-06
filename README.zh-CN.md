# SenangWebs Loading (SWL)

<!-- README translations -->
[English](README.md) | [Bahasa Melayu](README.ms.md) | [Español](README.es.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português (Brasil)](README.pt-BR.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md)
<!-- /README translations -->

> 本译文由机器辅助翻译。[英文 README](README.md) 是权威参考。代码示例和 API 标识符保持原样。

SenangWebs Loading (SWL) 是一个轻量级的JavaScript库,为网络应用提供可定制的加载屏幕. 通过最小的设置,您可以在网页上添加优雅的加载动画,

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE.md)

<a id="features"></a>
## 特性

- 在DOM加载前即时加载指标
- 易于与现有项目集成
- 多种装机类型:旋转器,脉冲器和定制图像
- 可定制的装载器和覆盖器颜色
- 可配置的叠加堆水平
- 背景模糊效果选项
- 为确保装载屏幕的可见性设置最低持续时间
- 优先加载 - 在页面内容前立即显示
- 流的变化
- 图像预装支持
- 没有依赖,纯尼拉 JavaScript
- 与 Tailwind CSS 兼容
- 响应性和所有现代浏览器上工作

<a id="examples"></a>
## 举例
[https://unpkg.com/senangwebs-loading@latest/examples/index.html](https://unpkg.com/senangwebs-loading@latest/examples/index.html)

<a id="installation"></a>
## 安装

<a id="using-npm"></a>
### 使用npm

```bash
npm install senangwebs-loading
```

<a id="using-a-cdn"></a>
### 使用CDN

在 HTML 文件的头部部分中包含 SenangWebs Loading,并使用延迟属性:

```html
<head>
  <script src="https://unpkg.com/senangwebs-loading@latest/dist/swl.js" defer></script>
</head>
```

<a id="usage"></a>
## 使用

1. 在HTML的头部部分中,将SWL JavaScript文件包含在:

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

2. 添加一个具有`data-swl`属性和任何定制选项的 div元素:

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
## 配置选项

您可以使用以下数据属性定制加载器:

| 属性 | 默认 | 描述 |
|---|---:|---|
| `data-swl-type` | `spinner` | 装载器类型: `spinner`, `pulse`或是 `image` |
| `data-swl-color` | `#000000` | 旋转器或脉冲颜色 |
| `data-swl-image` | 没有 | 定制图像加载器的URL |
| `data-swl-duration` | `0` | 在毫秒中显示的最低时间 |
| `data-swl-bg-color` | `#ffffff` | 覆盖背景颜色 |
| `data-swl-bg-opacity` | `0.8` | 覆盖背景不透明度 |
| `data-swl-bg-blur` | `0` | 背景模糊在像素中 |
| `data-swl-z-index` | `9999` | 叠加堆水平;配置值超过默认值 |

<a id="performance-best-practices"></a>
## 绩效最佳实践

1. 设置脚本在头上,延迟属性:
```html
<head>
  <script src="path/to/swl.js" defer></script>
</head>
```

2. 预装定制加载器图像:
```html
<head>
  <link rel="preload" href="path/to/loader.gif" as="image">
</head>
```

3. 使用适当的最低时间:
- 对于小页面:500-1000ms
- 对于中等页面: 1000-2000ms
- 对于内容繁重的页面:2000-3000ms

4. 选择符合您的应用程序的z指数:
- 默认是`9999`
- 使用更高的值,当装机必须在应用模块上出现时
- 使用较低的值,当选择的应用UI仍然可见时

<a id="examples-1"></a>
## 举例

<a id="default-spinner"></a>
### 默认旋转器

```html
<div data-swl data-swl-color="#007bff" data-swl-duration="2000"></div>
```

<a id="pulsing-loader-with-custom-color"></a>
### 用定制颜色的脉冲充电器

```html
<div data-swl data-swl-type="pulse" data-swl-color="#ff0000" data-swl-duration="3000"></div>
```

<a id="custom-image-loader"></a>
### 定制图像加载器

```html
<div data-swl data-swl-type="image" data-swl-image="/path/to/your/loader.gif" data-swl-duration="2500"></div>
```

<a id="customized-overlay"></a>
### 定制叠加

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
### 定制装载器内容

```html
<div data-swl data-swl-duration="2000">
  <div class="custom-loader">Loading...</div>
</div>
```

<a id="browser-support"></a>
## 浏览器支持

SenangWebs Loading在所有现代浏览器上运行,包括:

- 色
- 软件
- 萨法里
- 边缘
- 剧院

<a id="contributing"></a>
## 贡献

捐款是受欢迎的! 请请随时提交撤销请求.

<a id="license"></a>
## 许可证

这项项目根据MIT许可证获得许可 - 详见[LICENSE.md](LICENSE.md)文件.

<a id="acknowledgments"></a>
## 认可

- 通过网络开发界的各种加载屏幕图书馆启发
- 感谢所有帮助改善图书馆的贡献者

<a id="support"></a>
## 支持

如果您遇到任何问题或有任何问题,请在 GitHub 存储库上提交问题.
