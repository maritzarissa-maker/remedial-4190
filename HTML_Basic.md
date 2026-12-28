---
date: 2026-12-27
tittle: "HTML Basic"
Group: "HTML"
sorts: 3
terms: "programming"
owner: Maritza Rafaliandra Yudhistira
description: "Explanation of HTML Basics and Writing Examples"
---

## General 
### Dokumen HTML
Semua dokumen HTML harus diawali dengan `<!DOCTYPE html>`. Setiap dokumen dimuali dengan `<html>` dan diakhiri `</html>`, sedangkan yang ditampilkan ke pengguna dimuali `<body>` dan diakhiri `</body>`.
```
<!DOCTYPE html>
<html>
<body>

<h1>Heading</h1>
<p>Paragraf pertama</p>

</body>
</html>
```

### Deklarasi `<!DOCTYPE> 
Berfungsi memberitahu browser jenis dokumen HTML yang digunakan agar browser dapat menampilkan web dengan benar.

Deklarasi hanya dilakukan satu kali dan ditempatkan paling atas. penulisan tidak membedakan huruf kapital atau nonkapital, namun untuk HTML5 yang digunakan adalah **`<!DOCTYPE>`**

### HTML Heading
Bagian dalam HTML yang digunakan untuk membuat judul dan subjudul di halaman web. Dalam HTML terdapat 6 tingkat heading, dari `<h1>` sebagai yang paling tinggi ke `<h6>` sebagai tingkat paling rendah. 
```
<h1>Heading 1</h1>
<h2>Heading 2</h2>
<h3>Heading 3</h3>
```

### HTML Paragraph
Paragraf dibuat menggunakan `<p>` yang digunakan untuk menampilkan kumpulan teks dalam bentuk paragraf. Ditulis menggunakan `<p>` sebagai pembuka dan `</p>` sebagai penutup.
```
<p>paragraf</p>
```

### Tautan HTML
Tautan dibuat menggunakan tag `<a>` yang memungkinkan pengguna berpindah atau membuka alamat tertentu. Tujuan tautan ditentukan menggunakan `href`. 
```
<a href="https://www.w3schools.com">Merupakan tautan</a>
```
Atribut digunakan untuk memberi informasi tambahan pada HTML.

### Gambar HTML
Jika ingin menampilkan gambar di HTMl menggunakan `<img>` tanpa tag penutup yang memiliki beberapa atribut untuk menentukan informasi gambar:
1. `scr` menentukan lokasi file
2. `alt` memberi teks alternatif ketika gambar tidak dapat ditampilkan
3. `width` menentukan lebar gambar
4. `height` menentukan tinggi gambar
```
<img src="weverse.jpg" alt="weverse.com" width="104" height="142">
```

### Melihat Kode Sumber HTML
HTML menyediakan cara untuk melihat kode sumber yang digunakan dalam halaman web
1. View HTMl Source Code
Untuk melihat kode sumber HTML terdapat dua cara, yaitu:
   a. CTRL + U ketika membuka halaman web
   b. Klik kanan pada halaman web kemudian pilih _View page Source_
Lalu browser akan membuka tab yang menampilkan sumber kode sumber HTML
2. Inspect an HTML element
Selain untuk melihat kode sumber HTML, kita juga bisa memeriksa elemen tertentu, caranya:
  a. Klik kanan pada yang ingin diperiksa atau area kosong
  b. Pilih inspect
  c. Browser akan menampilkan panel yang berisi struktur HTML dan CSS dari halaman.
Dari panel tersebut kita dapat mengubah HTML secara langsung untuk melihat perubahannya, perubahan hanya sementara dan tidak otomatis mengubah file asli web.

## Attribute
| Atribut | Fungsi | Contoh Penggunaan |
| ------- | ------ | ----------------- |
| `href` | menentukan alamat tujuan tautan | `<a href="https://www.w3schools.com">` |
| `src` | menentukan lokasi file | `<img src="gambar.jpg">` |
| `alt` | memberi teks alternatif ketika gambar tidak dapat ditampilkan | `<img alt="Sampul buku">` |
| `width` | menetukan lebar gambar | `<img width="104">` |
| `height` | menentukan tinggi gambar | `<img height="142">` |

## Example 
### Contoh 1. Perkenalan Diri
```
<!DOCTYPE html>
<html>
<body>

<h1>Perkenalan Diri</h1>

<p>Halo semua, nama saya Kalila.</p>
<p>Saya mahasiswa Psikologi.</p>

</body>
</html>
```
**Output**
```
Perkenalan Diri
Halo semua, nama saya Kalila
Saya mahasiswa Psikologi
```

### Contoh 2. Judul dengan Berbagai Tingkat Heading
```
<!DOCTYPE html>
<html>
<body>

<h1>Toko Buah</h1>
<h2>Daftar Produk</h2>
<h3>Buah Lokal</h3>
<h4>Mangga</h4>
<h5>Mangga Harum Manis</h5>
<h6>Stok Terbatas Minggu Ini</h6>

</body>
</html>
```
**Output**
```
Toko Buah 
Daftar produk
Buah Lokal
Mangga
Mangga Harum Manis
Stok Terbatas Minggu Ini
```

### Contoh 3. Halaman menggunakan Paragraf
```
<!DOCTYPE html>
<html>
<body>

<h1>Klinik Hewan Jeong</h1>

<h2>Tentang Klinik Ini</h2>
<p>Klinik Hewan Jeong melayani perawatan kesehatan untuk kucing, 
anjing, dan hewan peliharaan lainnya.</p>

<h2>Layanan Klinik</h2>
<p>Pemilik hewan dapat melakukan pemeriksaan, vaksinasi, 
dan perawatan kebersihan hewan.</p>

</body>
</html>
```
**Output**
```
Klinik Hewan Jeong

Tentang Klinik Hewan Ini
Klinik Hewan Jeong melayani perawatan kesehatan untuk kucing, 
anjing, dan hewan peliharaan lainnya.

Layanan Klinik
Pemilik hewan dapat melakukan pemeriksaan, vaksinasi, 
dan perawatan kebersihan hewan.
```

### Contoh 4. Membuat Link
```
<!DOCTYPE html>
<html>
<body>

<h1>Website Pembelajaran</h1>

<p>Klik tautan berikut untuk membuka W3Schools:</p>

<a href="https://www.w3schools.com">
Kunjungi W3Schools
</a>

</body>
</html>
```
**Output**
```
Website Pembelajaran
Klik tautan berikut untuk membuka W3Schools:
Kunjungi W3Schools
```

### Contoh 5. Menampilkan Sampul Buku
```
<!DOCTYPE html>
<html>
<body>

<h1>Rekomendasi Buku</h1>

<h2>Surat untuk Jenaka</h2>

<img src="novel.jpg"
     alt="Sampul Buku Surat untuk Jenaka"
     width="200"
     height="280">

<p>Buku ini ditulis oleh Gigrey.</p>

</body>
</html>
```

## Security and Privacy 
Bagian Security and Privacy tidak disertakan karena pada halaman tidak tersedia.

## Technical Summary 
Bagian Technical Summary tidak disertakan karena pada halaman tidak tersedia.

## Spesification
Bagian Specification tidak disertakan karena pada halaman tidak tersedia.

## Compatibility 
Bagian Compatibility tidak disertakan karena pada halaman tidak tersedia.

## Reference
W3Schools. (n.d.). HTML Basic. Retrieved December 27, 2026, from https://www.w3schools.com/html/html_basic.asp
**Output**
Halaman akan menampilkan judul "Rekomendasi Buku", subjudul "Surat untuk Jenaka", gambar sampul buku, dan informasi penulis.
