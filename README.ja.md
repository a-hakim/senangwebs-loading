# SenangWebs Loading (SWL)

<!-- README translations -->
[English](README.md) | [Bahasa Melayu](README.ms.md) | [Español](README.es.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português (Brasil)](README.pt-BR.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md)
<!-- /README translations -->

> この翻訳は機械翻訳を利用しています。[英語版 README](README.md) を正式な参照元としてください。コード例と API 識別子は原文のままです。

SenangWebs Loading (SWL) は Web アプリケーションのカスタマイズ可能なロードスクリーンを提供する軽量な JavaScript ライブラリです. ウェブページにエレガントな読み込みアニメーションを追加して ページの読み込み中にユーザー体験を向上させることができます

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE.md)

<a id="features"></a>
## 特徴

- DOM 負荷前に即時負荷指標
- 既存のプロジェクトに簡単に統合できる
- 複数のロードタイプ:スピナー,パルスリング,カスタマイズされた画像
- ローダーおよびオーバーレイ用のカラーをカスタマイズできる
- 設定可能なオーバーレイのスタイリングレベル
- バックグラウンド模糊効果のオプション
- 充電画面の可視性を確保するための最小時間設定
- 優先順位の読み込み - ページ内容直前の表示
- 滑らかな消化移行
- 画像プリロードサポート
- 依存症なし,純粋なヴァニル・JavaScript
- タイルウィンド CSS に対応する
- 対応し,現代のすべてのブラウザで動作する

<a id="examples"></a>
## 例
[https://unpkg.com/senangwebs-loading@latest/examples/index.html](https://unpkg.com/senangwebs-loading@latest/examples/index.html)

<a id="installation"></a>
## 設置

<a id="using-npm"></a>
### npm を使用する

```bash
npm install senangwebs-loading
```

<a id="using-a-cdn"></a>
### CDN を使用する

SenangWebs Loading を HTML ファイルのヘッドセクションに,デフェア属性で追加する:

```html
<head>
  <script src="https://unpkg.com/senangwebs-loading@latest/dist/swl.js" defer></script>
</head>
```

<a id="usage"></a>
## 使用

1. SWL JavaScript ファイルを HTML のヘッドセクションに追加する:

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

2. `data-swl`属性と任意のカスタマイズオプションを持つ div要素を追加する:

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
## 構成オプション

次のデータ属性を使用してローダーをカスタマイズできます.

| 属性 | デフォルト | 記述 |
|---|---:|---|
| `data-swl-type` | `spinner` | ローダータイプ: `spinner`, `pulse`または `image` |
| `data-swl-color` | `#000000` | スピナーまたはパルス色 |
| `data-swl-image` | どれか | カスタム画像ローダのURL |
| `data-swl-duration` | `0` | ミリ秒での最小表示期間 |
| `data-swl-bg-color` | `#ffffff` | オーバーレイ背景色 |
| `data-swl-bg-opacity` | `0.8` | オーバーレイ・バックグラウンドの不透明性 |
| `data-swl-bg-blur` | `0` | バックグラウンドのピクセル模糊 |
| `data-swl-z-index` | `9999` | オーバーレイスタッキングレベル;設定された値はデフォルトを上回る |

<a id="performance-best-practices"></a>
## 業績の最良の実践

1. Defer属性でスクリプトを頭に置きます:
```html
<head>
  <script src="path/to/swl.js" defer></script>
</head>
```

2. プリロードカスタムローダー画像:
```html
<head>
  <link rel="preload" href="path/to/loader.gif" as="image">
</head>
```

3. 適切な最低期間を使用します.
- 小さいページでは500~1000ms
- 中型ページ: 1000-2000ms
- 内容が重なるページ: 2000-3000ms

4. 申請に一致する z インデックスを選択します:
- デフォルトは `9999`
- ローダーがアプリケーションモダルの上に表示される場合,より高い値を使用します
- 選択したアプリケーション UI が表示される場合,より低い値を使用します

<a id="examples-1"></a>
## 例

<a id="default-spinner"></a>
### デフォルトスピナー

```html
<div data-swl data-swl-color="#007bff" data-swl-duration="2000"></div>
```

<a id="pulsing-loader-with-custom-color"></a>
### カスタムカラー付きのパルスローダ

```html
<div data-swl data-swl-type="pulse" data-swl-color="#ff0000" data-swl-duration="3000"></div>
```

<a id="custom-image-loader"></a>
### カスタム画像ロード

```html
<div data-swl data-swl-type="image" data-swl-image="/path/to/your/loader.gif" data-swl-duration="2500"></div>
```

<a id="customized-overlay"></a>
### カスタマイズされたオーバーレイ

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
### カスタムロードコンテンツ

```html
<div data-swl data-swl-duration="2000">
  <div class="custom-loader">Loading...</div>
</div>
```

<a id="browser-support"></a>
## ブラウザサポート

SenangWebs Loadingは,次のどの現代のブラウザで動作します.

- クローム
- ファイアフォックス
- サファリー
- エッジ
- オペラ

<a id="contributing"></a>
## 貢献する

寄付は歓迎です 引き出願書を提出してください.

<a id="license"></a>
## ライセンス

このプロジェクトはMITライセンスの下でライセンスされています - 詳細については[LICENSE.md](LICENSE.md)ファイルを参照してください.

<a id="acknowledgments"></a>
## 賞賛

- ウェブ開発コミュニティの様々なロードスクリーンライブラリからインスピレーション
- この図書館の改善に貢献した皆様に感謝します

<a id="support"></a>
## 支援

問題を抱えているか質問がある場合は GitHub リポジトリに問題を提出してください.
