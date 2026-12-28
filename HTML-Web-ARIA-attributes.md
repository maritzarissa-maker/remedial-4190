---
date: 2026-12-27
tittle: "HTML Web Accessibility ARIA Attributes"
Group: "HTML"
sorts: 126
terms: "programming"
owner: Maritza Rafaliandra Yudhistira
description: "Explanation of ARIA in HTML"
---

## General
### Pengertian
*Accessible Rich Internet Applications* (ARIA) kumpulan atribut HTML yang memberikan informasi tambahan pada teknologi asistif. ARIA membantu pengguna yang memiliki keterbatasan dalam memahami fungsi dan informasi di halaman web.

### Aturan Pertama ARIA
Aturan pertama adalah **Gunakan elemen HTML asli jika tersedia**. Jika ingin membuat tombol, gunakan `<button>` daripada `<div>` yang harus diberi atribut `role="button"`.

Hal ini karena `<button>` sudah memiliki fungsi bawaan untuk digunakan di keyboard dan dipindai screen reader. Sedangkan, elemen `<div>` tidak memiliki fungsi secara otomatis dan butuh kode tambahan. 
```
<button>Save</button>
```
ARIA digunakan untuk melengkapi elemen HTML bukan menggantikan elemnya yang sudah memiliki fungsi sesuai kebutuhan.

## Attributes
### Atribut yang umum digunakan
| Atribut | Fungsi |
| ------- | ------ |
| `aria-label` | Memberikan nama pada elemen yang tidak memiliki teks terlihat |
| `aria-labelledby` | Menghubungkan elemen dengan ID elemen lain yang digunakan sebagai label |
| `aria-describedby` | Menghubungkan elemen dengan ID lain yang memberikan penjelasan tambahan |
| `aria-hidden="true"` | Menyembunyikan elemen dekoratifdari teknologi asistif |
| `aria-expanded="true/false"` | Menunjukkan apakah bagian yang dapat dibuka dan ditutup sedang terbuka atau tertutup |
| `aria-live="polite/assertive"` | Memberi tahu screen reader ketika terdapat perubahan konten tanpa memindahkan fokus pengguna |
| `aria-current="page/step/..."` | Menandai bagian yang sedang aktif |
| `aria-invalid="true/false"` | Menunjukkan apakah nilai input pada fomulir tidak memenuhi ketentuan validasi |

### `aria-label` 
Digunakan untuk memberikan nama atau keterangan pada elemen HTML yang tidak memiliki teks terlihat. Atribut sering digunakan pada tombol yang hanya menampilkan ikon. 
```
<button aria-label="Close">X</button>
```
Tombol hanya menampilkan simbol X, sedangkan screen reader membacanya sebagai "Close, button".

Jika keterangan elemen sudah tersedia dalam teks lain, hanya perlu menggunakan **`aria-labelledby`** untuk menghubungkan elemen dengan teks yang sudah ada. 
```
<h2 id="cartTitle">Shopping cart</h2>
<ul aria-labelledby="cartTitle">...</ul>
```
`aria-labelledby="cartTitle"` menghubungkan elemen `<ul>` dengan elemen `id="cartTitle"`.

### `role`
Digunakan untuk menjelaskan fungsi suatu elemen kepada teknologi asistif. Sebagian besar elemen HTML sudah memiliki fungsi bawaan, sehingga atribut `role` diperlukan jika tidak ada elemen HTML yang sesuai untuk kebutuhan tertentu. 
```
<div role="alert">Your session will end in 2 minute.</div>
```
`role="alert"` memberitahu screen reader bahwa isi elemen merupakan pesan penting yang harus dibaca. Atribut `role` memiliki beberapa nilai, yaitu:
| Nilai | Fungsi |
| ----- | ------ |
| `alert` | Menandai pesan penting yang harus dibaca |
|  `status` | Menandai informasi yang tidak terlalu mendesak |
| `tab` | Menandai sebuah tab |
| `tablist` | Menandai kumpulan tab |
| `tabpanel` | Menandai area konten yang berkaitan dengan tab |
| `img` | Menandai kumpulan elemen yang secara bersama membentuk gambar |

### `aria-live` 
Ketika konten berubah tanpa memuat ulang halaman web, screen reader bisa saja tidak mengetahui perubahan. Atribut `aria-live` berguna untuk memberi tahu screen reader agar membaca informasi yang baru muncul.
```
<p aria-live="polite" id="message"></p>

<script>
document.getElementById("message").textContent =
    "3 items added to your cart";
</script>
```
Ketika teks di dalam <p> berubah, screen reader akan mendapatkan informasi mengenai perubahan. Atribut `aria-live` memiliki 2 nilai:
1. `polite` screen reader akan menunggu sampai selesai membaca info sebelumnya sebelum membaca yang baru.
2. `assertive` screen reader akan menyampaikan informasi baru dengan memotong informasi yang sedang dibaca, hanya untuk pesan mendesak.

## Example
### Contoh 1. `aria-label` pada tombol
```
<!DOCTYPE html>
<html>
<body>

<h2>Halaman Website</h2>

<button aria-label="Tutup halaman">X</button>

</body>
</html>
```
**Terdapat tombol [X] yang membaca tombol tersebut sebagai "Tutup halaman"**

### Contoh 2. `aria-labelledby` untuk Label
```
<!DOCTYPE html>
<html>
<body>

<h2 id="judulBuku">Daftar Koleksi Buku</h2>

<ul aria-labelledby="judulBuku">
    <li>Pesta Halloween</li>
    <li>Surat untuk Jenaka</li>
    <li>The Little Prince</li>
</ul>

</body>
</html>
```
**Output**
```
Daftar Koleksi Buku

- Pesta Halloween
- Surat untuk Jenaka
- The Little prince
```

### Contoh 3. `role-"alert"` untuk Pesan Penting
```
<!DOCTYPE html>
<html>
<body>

<h2>Informasi Perpustakaan</h2>

<div role="alert">
    Batas peminjaman buku tinggal sehari!
</div>

</body>
</html>
```
**Output**
```
Informasi Perpustakaan

Batas peminjaman buku tinggal sehari!
```

### Contoh 4. `aria-live` untuk Pemberitahuan
```
<!DOCTYPE html>
<html>
<body>

<h2>Keranjang Buku</h2>

<button onclick="tambahBuku()">Tambah Buku</button>

<p aria-live="polite" id="message"></p>

<script>
function tambahBuku() {
    document.getElementById("message").textContent =
        "1 buku berhasil ditambahkan.";
}
</script>

</body>
</html>
```
**Output sebelum diklik**
```
Keranjang Buku

[Tambah Buku]
```
**Output setelah diklik**
```
Keranjang Buku

[Tambah Buku]

1 buku berhasil ditambahkan.
```

### Contoh 5. `aria-expanded` untuk Menu
```
<!DOCTYPE html>
<html>
<body>

<h2>Menu Rumah Makan Padang</h2>

<button aria-expanded="false"
        aria-controls="menu"
        onclick="bukaMenu()"
        id="tombol">
    Lihat Menu
</button>

<ul id="menu" hidden>
    <li>Lauk</li>
    <li>Paket nasi dan lauk</li>
    <li>Minuman</li>
</ul>

<script>
function bukaMenu() {
    const menu = document.getElementById("menu");
    const tombol = document.getElementById("tombol");

    menu.hidden = !menu.hidden;
    tombol.setAttribute("aria-expanded", !menu.hidden);
}
</script>

</body>
</html>
```
**Output sebelum diklik**
```
Menu Rumah Makan Padang

[Lihat Menu]
```
**Output setelah diklik**
```
Menu Rumah Makan Padang

[Lihat Menu]

- Lauk
- Paket nasi dan lauk
- Minuman
```

## Security and Privacy
Bagian Security and Privacy tidak disertakan karena pada halaman tidak tersedia.

## Technical Summary
Bagian Technical Summary tidak disertakan karena pada halaman tidak tersedia.

## Specification 
Bagian Specification tidak disertakan karena pada halaman tidak tersedia.

## Compatibility
Bagian Compatibility tidak disertakan karena pada halaman tidak tersedia.

## Reference
W3Schools. (n.d.). _Web Accessibility - ARIA Attributes._ Retrieved December 27, 2026, from https://www.w3schools.com/html/html_accessibility_aria.asp
