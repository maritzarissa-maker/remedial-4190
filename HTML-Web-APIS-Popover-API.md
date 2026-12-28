---
date: 2026-12-27
tittle: "HTML Web APIS Popover API"
Group: "HTML"
sorts: 134
terms: "programming"
owner: Maritza Rafaliandra Yudhistira
description: "Explanation of an Additional HTML Feature: the Popover API for Developing Pop-up Elements"
---

## General 
### Pengertian 
Sebuah fitur bawaan HTML yang dapat memungkinkan kita membuat elemen yang muncul di atas halaman web tanpa harus menulis kode JavaScript. Sebelum fitur ini hadir, pengembang harus membuat kode sendiri untuk:
1. Menampilkan dan menyembunyikan elemen
2. Mengatur agar pop-up selalu berada di atas elemen halaman lain menggunakan `z-index`.
3. Menutup pop-up ketika pengguna memencet `Esc`.
Sekarang browser dapat menangani semua proses secara otomatis. Popover API sudah didukung oleh browser modern.
```
<button popovertarget="tip1">Show Tip</button>

<div id="tip1" popover>
    Here we can show a helpful tip.
</div>
```
Ketika tombol diklik pop-up akan muncul. Pengguna bisa menutupnya dengan mengklik area di luar pop-up atau menekan `Esc`.

### Jenis Popover 
1. Popover biasa (`popover` atau `popover="auto"`)
Jenis ini akan tertutup ketika pengguna mengklik area di luar pop-up, jika pop-up lain dibuka, maka pop-up sebelumnya akan tertutup.
2. Popover manual (`popover="manual"`)
Jenis ini akan tetap terbuka sampai ditutup secara manual.

### Fitur Tambahan
Dapat menentukan tindakan yang dilakukan oleh tombol terhadap pop-up menggunakan atribut `popovertargetaction` yang memungkinkan tombol digunakan untuk menampilkan atau menyembunyikan pop-up secara terpisah. 
| Nilai | Fungsi |
| ----- | ------ |
| `show` | membuka popover |
| `hide` | menutup popover |
| `toggle` | mengubah kondisi popover, dari terbuka ke tertutup dan sebaliknya |

```
<button popovertarget="tip1" popovertargetaction="show">
    Show
</button>

<button popovertarget="tip1" popovertargetaction="hide">
    Hide
</button>

<div id="tip1" popover>
    Here we can show a helpful tip.
</div>
```

### Mengatur Tampilan Popover dengan CSS
Tampilan pop-up bisa disesuaikan dengan CSS, misal dengan memberi jarak di bagian dalamnya dan membuat sudutnya melengkung lewat `border-radius`. Area dibelakang pop-up juga diatur tampilannya menggunakan pseudo-element CSS `: :backdrop`.
```
[popover] {
    padding: 1rem;
    border-radius: 8px;
}
[popover]::backdrop {
    background: rgb(0 0 0 / 0.3);
}
```

### Menggunakan Popover atau Dialog?
Popover dan `<dialog> samasama bisa menampilkan informasi di atas halaman web walaupun memiliki fungsi yang berbeda. 
1. Popover untuk informasi ringan yang tidak menghalangi pengguna mengakses bagian halaman lain (menu, petunjuk, atau info tambahan).
2. Dialog untuk situasi ketika pengguna harus menyelesaikan sesuatu sebelum melanjutkan, seperti konfirmasi.
Popover digunakan untuk informasi tambahan yang tidak mengganggu dan dialog untuk hal yang perlu tindakan pengguna.

## Attribute 
| Atribut | Fungsi |
| ------- | ------ |
| `popover` | mengubah suatu elemen HTML menjadi popover |
| `popover="auto"` | membuat popover yang dapat tertutup ketika pengguna mengklik area di luar pop-up |
| `popover="manual"` | membuat popover yang hanya dapat ditutup melalui tindakan manual |
| `popovertarget` | menghubungkan tombol dengan elemen popover berdasarkan ID |
| `popovertargetaction` | menentukan tindakan tombol terhadap popover, seperti show, hide, atau toggle |
| `::backdrop` | mengatur tampilan area di belakang popover melalui CSS | 
| `padding` | mengatur jarak bagian dalam popover | 
| `border-radius` | mengatur kelengkungan sudut popover |

## Example
### Contoh 1. Pop-up Informasi Buku
```
<!DOCTYPE html>
<html>
<body>

<h2>Informasi Buku</h2>

<button popovertarget="infoBuku">
    Lihat Informasi
</button>

<div id="infoBuku" popover>
    <h3>Before May</h3>
    <p>Penulis: KIL</p>
    <p>Tahun terbit: 2022</p>
</div>

</body>
</html>
```
**Output sebelum diklik**
```
Informasi Buku
[Lihat Informasi]
```
**Output setelah diklik**
```
Informasi Buku
[Lihat Informasi]

----------------------
Before May
Penulis: KIL
Tahun terbit: 2022
----------------------
```

### Contoh 2. Tombol Show dan Hide
```
<!DOCTYPE html>
<html>
<body>

<h2>Menu Rumah Makan Padang</h2>

<button popovertarget="menu"
        popovertargetaction="show">
    Buka Menu
</button>

<button popovertarget="menu"
        popovertargetaction="hide">
    Tutup Menu
</button>

<div id="menu" popover>
    <p>Lauk</p>
    <p>Paket nasi dan lauk</p>
    <p>Minuman</p>
</div>

</body>
</html>
```
**Output sebelum diklik**
```
Menu Rumah Makan Padang

[Buka Menu] [Tutup Menu]
```
**Output setelah diklik**
```
Menu Rumah Makan Padang
[Buka Menu] [Tutup Menu]

--------------------
Lauk
Paket nasi dan lauk
Minuman
--------------------
```

### Contoh 3. Pop-up dengan Tampilan CSS
```
<!DOCTYPE html>
<html>
<head>

<style>
[popover] {
    padding: 20px;
    border-radius: 10px;
    border: 1px solid gray;
    width: 200px;
}

[popover]::backdrop {
    background: rgb(0 0 0 / 0.3);
}
</style>

</head>
<body>

<h2>Informasi Museum</h2>

<button popovertarget="informasi">
    Lihat Informasi
</button>

<div id="informasi" popover>
    <h3>Jam Operasional</h3>
    <p>Senin - Jumat</p>
    <p>08.00 - 16.00 WIB</p>
</div>

</body>
</html>
```
**Output** menampilkan tombol "Lihat informasi" dan ketika tombol di klik muncul kontak informasi dengan sudut melengkung dan latar belakang yang sedikit gelap. 

### Contoh 4. Popover Manual untuk Notifikasi
```
<!DOCTYPE html>
<html>
<body>

<h2>Keranjang Buku</h2>

<button popovertarget="notifikasi">
    Tambahkan Buku
</button>

<div id="notifikasi" popover="manual">
    <p>Buku berhasil ditambahkan!</p>

    <button popovertarget="notifikasi"
            popovertargetaction="hide">
        Tutup
    </button>
</div>

</body>
</html>
```
**Output sebelum di klik**
```
Keranjang Buku
[Tambahkan Buku]
```
**Output Setelah diklik**
```
Keranjang Buku 
[Tambahkna Buku]
----------------------------
Buku berhasil ditambahkan!

[Tutup]
----------------------------
```

### Contoh 5. pop-up Petunuk Penggunaan Website
```
<!DOCTYPE html>
<html>
<body>

<h2>Website Perpustakaan</h2>

<p>Selamat datang di website perpustakaan.</p>

<button popovertarget="petunjuk">
    Petunjuk Penggunaan
</button>

<div id="petunjuk" popover>
    <h3>Cara Menggunakan Website</h3>

    <ol>
        <li>Buka menu Daftar Buku.</li>
        <li>Pilih buku yang ingin dibaca.</li>
        <li>Klik tombol Pinjam Buku.</li>
    </ol>
</div>

</body>
</html>
```
**Output sebelum diklik**
```
Website Perpustakaan

Selamat datang di website perpustakaan.

[Petunjuk Penggunaan]
```
**Output setelah diklik**
```
Website Perpustakaan

[Petunjuk Penggunaan]

--------------------------------
Cara Menggunakan Website

1. Buka menu Daftar Buku.
2. Pilih buku yang ingin dibaca.
3. Klik tombol Pinjam Buku.
--------------------------------
```

## Security and Privacy 
Bagian Security and Privacy tidak disertakan karena pada halaman tidak tersedia.

## Techncal Summary
Bagian Technical Summary tidak disertakan karena pada halaman tidak tersedia.

## Spesifications
Bagian Specification tidak disertakan karena pada halaman tidak tersedia.

## Compatibility 
Terdapat beberap browser yang mendukung penggunaan Popover API secara penuh, yaitu: 
| Browser | Versi |
| ------- | ----- | 
| Chrome | 114 | 
| Edge | 114 | 
| Firefox | 125 | 
| Safari | 17 |
| Opera | 100 | 

## Reference 
W3Schools. (n.d.). _Popover API_. Retrieved December 27, 2026, from https://www.w3schools.com/html/html5_popover.asp
