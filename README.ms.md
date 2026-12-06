# SenangWebs Loading (SWL)

<!-- README translations -->
[English](README.md) | [Bahasa Melayu](README.ms.md) | [Español](README.es.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português (Brasil)](README.pt-BR.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md)
<!-- /README translations -->

> Terjemahan ini dibantu mesin. Rujuk [README bahasa Inggeris](README.md) sebagai sumber rujukan utama. Contoh kod dan pengecam API dikekalkan seperti asal.

SenangWebs Loading (SWL) adalah pustaka JavaScript ringan yang menyediakan skrin memuatkan yang boleh disesuaikan untuk aplikasi web. Dengan setup yang minimum, anda boleh menambah animasi memuat naik yang elegan ke halaman web anda, meningkatkan pengalaman pengguna semasa memuat halaman.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE.md)

<a id="features"></a>
## ciri-ciri

- Indikator beban segera sebelum beban DOM
- Mudah diintegrasikan dengan projek sedia ada
- pelbagai jenis loader: spinner, pulsing, dan imej tersuai
- Warna yang boleh disesuaikan untuk pengunggah dan lapisan
- Tingkat penumpukan overlay yang boleh dikonfigurasi
- Pilihan kesan kabur latar belakang
- Tetapan tempoh minimum untuk memastikan ketara skrin memuat
- Pemuatan keutamaan - menunjukkan sebelum kandungan halaman
- Pelancaran yang lancar
- Sokongan untuk memuat naik gambar
- Tiada ketergantungan, JavaScript vanila tulen
- Sesuai dengan Tailwind CSS
- Responsif dan berfungsi pada semua penyemak imbas moden

<a id="examples"></a>
## Contoh
[https://unpkg.com/senangwebs-loading@latest/examples/index.html](https://unpkg.com/senangwebs-loading@latest/examples/index.html)

<a id="installation"></a>
## Pemasangan

<a id="using-npm"></a>
### Menggunakan npm

```bash
npm install senangwebs-loading
```

<a id="using-a-cdn"></a>
### Menggunakan CDN

Masukan SenangWebs Loading dalam bahagian kepala fail HTML anda dengan atribut defer:

```html
<head>
  <script src="https://unpkg.com/senangwebs-loading@latest/dist/swl.js" defer></script>
</head>
```

<a id="usage"></a>
## Penggunaan

1. Masukan fail JavaScript SWL dalam bahagian kepala HTML anda dengan menunda:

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

2. Tambahkan elemen div dengan atribut `data-swl` dan sebarang pilihan penyesuaian:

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
## Pilihan konfigurasi

Anda boleh menyesuaikan loader menggunakan atribut data berikut:

| Atribut | Default | Penerangan |
|---|---:|---|
| `data-swl-type` | `spinner` | Jenis pengisian: `spinner`, `pulse`, atau `image` |
| `data-swl-color` | `#000000` | Warna spinner atau pulsa |
| `data-swl-image` | tiada | URL untuk loader imej tersuai |
| `data-swl-duration` | `0` | Tempoh paparan minimum dalam milidetik |
| `data-swl-bg-color` | `#ffffff` | Warna latar belakang overlay |
| `data-swl-bg-opacity` | `0.8` | Opaciti latar belakang penyangga |
| `data-swl-bg-blur` | `0` | Bingung latar belakang dalam piksel |
| `data-swl-z-index` | `9999` | Tahap penumpuk overlay; nilai yang dikonfigurasi melebihi lalai |

<a id="performance-best-practices"></a>
## Praktek Terbaik Prestasi

1. Letakkan skrip di kepala dengan sifat defer:
```html
<head>
  <script src="path/to/swl.js" defer></script>
</head>
```

2. Preload gambar loader tersuai:
```html
<head>
  <link rel="preload" href="path/to/loader.gif" as="image">
</head>
```

3. Gunakan tempoh minimum yang sesuai:
- Untuk halaman kecil: 500-1000ms
- Untuk laman sederhana: 1000-2000ms
- Untuk halaman yang berat kandungan: 2000-3000ms

4. Pilih indeks z yang sesuai dengan aplikasi anda:
- Default adalah `9999`
- Gunakan nilai yang lebih tinggi apabila loader mesti muncul di atas modal aplikasi
- Gunakan nilai yang lebih rendah apabila UI aplikasi yang dipilih harus tetap kelihatan

<a id="examples-1"></a>
## Contoh

<a id="default-spinner"></a>
### Spinner lalai

```html
<div data-swl data-swl-color="#007bff" data-swl-duration="2000"></div>
```

<a id="pulsing-loader-with-custom-color"></a>
### Pengunggah Pulsing dengan Warna Sesuai

```html
<div data-swl data-swl-type="pulse" data-swl-color="#ff0000" data-swl-duration="3000"></div>
```

<a id="custom-image-loader"></a>
### Loader Imej Sesuai

```html
<div data-swl data-swl-type="image" data-swl-image="/path/to/your/loader.gif" data-swl-duration="2500"></div>
```

<a id="customized-overlay"></a>
### Overlay yang disesuaikan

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
### Kandungan pengunggah tersuai

```html
<div data-swl data-swl-duration="2000">
  <div class="custom-loader">Loading...</div>
</div>
```

<a id="browser-support"></a>
## Sokongan penyemak imbas

SenangWebs Loading berfungsi pada semua penyemak imbas moden, termasuk:

- Chrome
- Firefox
- Safari
- Edge
- Opera

<a id="contributing"></a>
## Mempunyai sumbangan

Sumbangan dialu-alukan! Sila bebaskan untuk menghantar Permintaan Putar.

<a id="license"></a>
## Lesen

Projek ini dilisensi di bawah Lesen MIT - lihat fail [LICENSE.md](LICENSE.md) untuk butiran.

<a id="acknowledgments"></a>
## Pengakuan

- Diilhamkan oleh pelbagai pustaka skrin memuat naik dalam komuniti pembangunan web
- Terima kasih kepada semua penyumbang yang telah membantu meningkatkan pustaka ini

<a id="support"></a>
## Sokongan

Jika anda menghadapi sebarang masalah atau mempunyai soalan, sila lalui isu di repositori GitHub.
