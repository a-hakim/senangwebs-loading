# SenangWebs Loading (SWL)

<!-- README translations -->
[English](README.md) | [Bahasa Melayu](README.ms.md) | [Español](README.es.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português (Brasil)](README.pt-BR.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md)
<!-- /README translations -->

> Esta tradução foi feita com auxílio de tradução automática. O [README em inglês](README.md) é a referência principal. Os exemplos de código e os identificadores da API foram mantidos sem alterações.

SenangWebs Loading (SWL) é uma biblioteca de JavaScript leve que fornece telas de carregamento personalizáveis para aplicações web. Com uma configuração mínima, você pode adicionar animações elegantes de carregamento às suas páginas web, melhorando a experiência do usuário durante a carga da página.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE.md)

<a id="features"></a>
## Características

- Indicador de carga instantânea antes das cargas DOM
- Facilidade de integração com os projetos existentes
- Tipos de carregadores múltiplos: rotador, pulsador e imagem personalizada
- Colores personalizáveis para carregadores e revestimentos
- Nível de empilhamento de sobreposição configurável
- Opção de efeito de fundo borroso
- Estabelecimento da duração mínima para garantir a visibilidade da tela de carga
- Carregamento prioritário - mostra imediatamente antes do conteúdo da página
- Transições suaves de desaparecimento
- Suporte de pré-carregamento de imagens
- Sem dependências, JavaScript de vainilha pura
- Compatível com CSS Tailwind
- Responsivo e funciona em todos os navegadores modernos

<a id="examples"></a>
## Exemplos
[https://unpkg.com/senangwebs-loading@latest/examples/index.html](https://unpkg.com/senangwebs-loading@latest/examples/index.html)

<a id="installation"></a>
## Instalação

<a id="using-npm"></a>
### Usando npm

```bash
npm install senangwebs-loading
```

<a id="using-a-cdn"></a>
### Usando um CDN

Inclua SenangWebs Loading na seção de cabeçalho do seu arquivo HTML com o atributo defer:

```html
<head>
  <script src="https://unpkg.com/senangwebs-loading@latest/dist/swl.js" defer></script>
</head>
```

<a id="usage"></a>
## Utilização

1. Incluir o arquivo JavaScript SWL na seção de cabeçalho do seu HTML com defer:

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

2. Adicione um elemento div com o atributo `data-swl` e quaisquer opções de personalização:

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
## Opções de configuração

Você pode personalizar o carregador usando os seguintes atributos de dados:

| Atributo | Default | Descrição |
|---|---:|---|
| `data-swl-type` | `spinner` | Tipo de carregador: `spinner`, `pulse`, ou `image` |
| `data-swl-color` | `#000000` | Coloração do rotor ou pulso |
| `data-swl-image` | Não | URL para o carregador de imagem personalizado |
| `data-swl-duration` | `0` | Duração mínima de exibição em milissegundos |
| `data-swl-bg-color` | `#ffffff` | Cor de fundo de sobreposição |
| `data-swl-bg-opacity` | `0.8` | Opacidade de fundo de sobreposição |
| `data-swl-bg-blur` | `0` | Desfoque de fundo em pixels |
| `data-swl-z-index` | `9999` | Nível de empilhamento de sobreposição; o valor configurado supera o padrão |

<a id="performance-best-practices"></a>
## Melhores práticas de desempenho

1. Coloque o guião na cabeça com atributo defer:
```html
<head>
  <script src="path/to/swl.js" defer></script>
</head>
```

2. Precarregamento de imagens personalizadas do carregador:
```html
<head>
  <link rel="preload" href="path/to/loader.gif" as="image">
</head>
```

3. Utilize a duração mínima adequada:
- Para páginas pequenas: 500-1000ms
- Para páginas médias: 1000-2000ms
- Para páginas com conteúdo pesado: 2000-3000ms

4. Escolha um índice z que corresponda à sua aplicação:
- O padrão é `9999`
- Use um valor mais elevado quando o carregador deve aparecer acima dos módulos de aplicação
- Use um valor menor quando a interface de aplicação selecionada deve permanecer visível

<a id="examples-1"></a>
## Exemplos

<a id="default-spinner"></a>
### Spinner padrão

```html
<div data-swl data-swl-color="#007bff" data-swl-duration="2000"></div>
```

<a id="pulsing-loader-with-custom-color"></a>
### Carregador de pulsação com cor personalizada

```html
<div data-swl data-swl-type="pulse" data-swl-color="#ff0000" data-swl-duration="3000"></div>
```

<a id="custom-image-loader"></a>
### Carregador de imagens personalizado

```html
<div data-swl data-swl-type="image" data-swl-image="/path/to/your/loader.gif" data-swl-duration="2500"></div>
```

<a id="customized-overlay"></a>
### Superposição personalizada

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
### Conteúdo do carregador personalizado

```html
<div data-swl data-swl-duration="2000">
  <div class="custom-loader">Loading...</div>
</div>
```

<a id="browser-support"></a>
## Suporte de navegador

O SenangWebs Loading funciona em todos os navegadores modernos, incluindo:

- Chrome
- Firefox
- Safari
- Edge
- Ópera

<a id="contributing"></a>
## Contribuição

As contribuições são bem-vindas! Por favor, sinta-se à vontade para apresentar um pedido de retirada.

<a id="license"></a>
## Licença

Este projeto é licenciado sob a Licença MIT - veja o arquivo [LICENSE.md](LICENSE.md) para detalhes.

<a id="acknowledgments"></a>
## Reconhecimento

- Inspirado em várias bibliotecas de tela de carregamento na comunidade de desenvolvimento web
- Obrigado a todos os contribuintes que ajudaram a melhorar esta biblioteca

<a id="support"></a>
## Apoio

Se você encontrar algum problema ou tiver perguntas, por favor envie um problema no repositório do GitHub.
