---
date: 2026-12-27
tittle: "JavaScript Sets"
Group: "JavaScript"
sorts: 1
terms: "programming"
owner: Maritza Rafaliandra Yudhistira
description: "Penjelesan materi Sets pada JavaScript, struktur data untuk menyimpan nilai unik." 
---

## General 
### A. JavaScript Set
Set, ukuran data yang digunakan untuk menyimpulkan kumpulan nilai unik yang tidak akan disimpan lebih dari satu kali. Dalam satu Set bisa berbagai jenis data, baik itu angka, huruf, atau objek. 

### B. Cara membuat Set
Dapat dibuat dengan 2 cara:
1. Masukkan array sebagai isi awal saat Set dibuat `new Set()`.
2. Membuat Set yang masih kosong, lalu mengisi dengan data lewat `add()`.

### C. The new Set() Method
1. Array ke dalam `new Set()`
```
const angka = new Set([1, 2, 3, 4, 5]);
```
Kode membuat Set yang isinya angka 1, 2, 3, 4, 5. 
2. Set kosong dan menambahkan nilai
```
const buah = new Set();
buah.add("Mangga");
buah.add("Durian");
buah.add("Anggur");
```
Set dalam keadaan kosong kemudian diisi menggunakan `add()`.
3. Menambah nilai melalui variabel
```
const hewan = new Set();
const a = "Kalajengking"; 
const b = "Hiu"; 
const c = "Semut";

hewan.add(a);
hewan.add(b);
hewan.add(c);
```
Nilai variabel dimasukkan ke dalam Set dengan `add()`.

### D. The Add() 
Metode `add()` digunakan untuk menambah nilai baru dalam Set.
```
const warna = new Set();
warna.add("Abu-abu");
warna.add("Coklat");
warna.add("Pink");
```
Set tidak menyimpan nilai yang sama, jika nilai yang sudah ada dimasukkan kembali, maka Set tidak akan menambahkan duplikatnya. 
```
const angka = new Set();
angka.add(22);
angka.add(24);
angka.add(27);
angka.add(24);
angka.add(24);
angka.add(24);
```
Hasil yang keluar hanya `22, 24, 27` karena `24` hanya disimpan satu kali.

### E. Menampilkan isi Set
Untuk menampilkan nilai yang ada dalam Set, dapat menggunakan perulangan `for...of`.
```
const buah = new Set(["Mangga", "Durian", "Anggur"]);
let hasil = "";
for (const x of buah) {
  hasil += x + " ";
}
console.log(hasil);
```
Perulangan mengambil setiap nilai Set, dan menggambungkannya dalam variabel hasil. 

### F. Set Bagian Objek
Set termasuk dalam tipe data Objek dan ada 2 cara memeriksanya.
1. Menggunakan typeof
```
typeof buah;
```
hasilnya **objek**
2. Menggunakan instanceof
```
buah instanceof Set;
```
hasilnya **true** artinya `buah` adalah objek yang dibuat Set.

## Attribute
### A. Karakteristik Set
| Karakteristik	| Keterangan |
| ------------- | ---------- |
| Nilai unik	| Set hanya menyimpan setiap nilai satu kali |
| Jenis data	| Dapat menyimpan berbagai jenis nilai, termasuk angka, string, dan objek |
| Data duplikat	| Nilai yang sama tidak akan ditambahkan kembali |
| Pembuatan	| Dapat dibuat menggunakan new Set() |
| Penambahan data |	Menggunakan method add() |
| Pengulangan data	| Nilai Set dapat ditampilkan menggunakan for...of |
| Tipe data	| Set termasuk tipe data objek |

### B. Operator yang Digunakan
| Method | Fungsi |
| ------ | ------ |
| new Set()	| Membuat objek Set baru |
| add()	| Menambahkan nilai ke dalam Set |
| for...of	| Mengambil dan menampilkan setiap nilai dalam Set |
| typeof	| Memeriksa tipe data suatu nilai |
| instanceof	| Memeriksa apakah suatu objek merupakan instance dari Set |

## Example
### Contoh 1. Nama Keanggotaan
```
const anggota = new Set(["Jay", "Jake", "Riki", "Jay"]);
console.log(anggota);
```
**Set(3) {"Jay", "Jake", "Riki"}**

### Contoh 2. Koleksi Buku
```
const buku = new Set();
buku.add("Hello, Cello");
buku.add("Surat untuk Jenaka");
buku.add("The Little Prince");
console.log(buku);
```
** Set(3) {"Hello, Cello", "Surat untuk Jenaka", "The Little Prince"}

### Contoh 3. Tambah Data dengan Variabel
```
const kategori = new Set();
const a = "Emo";
const b = "Soft Pop";
const c = "Indonesian Pop";
kategori.add(a);
kategori.add(b);
kategori.add(c);
console.log(kategori);
```
**Set(3) {"Emo". "Soft Pop", "Indonesian Pop"}

### Contoh 4. Daftar Buku
```
const koleksi = new Set(["Surat untuk Jenaka", "Kembali ke Batavia", "Surat dari Pram"]);
for (const buku of koleksi) {
  console.log(buku);
}
```
**Surat untuk Jenaka**
**Kembali ke Batavia**
**Surat dari Pram**

### Contoh 5. Menghapus Duplikat Data
```
const daftarAnggota = ["Jay", "Jake", "Riki", "Jake", "Jay"];
const anggotaUnik = new Set(daftarAnggota);
console.log(anggotaUnik);
```
**Set(3) {"Jay", "Jake", "Riki"}**

## Security and Privacy 
Bagian Security and Privacy tidak disertakan karena pada halaman tidak tersedia.

## Techncal Summary
Bagian Technical Summary tidak disertakan karena pada halaman tidak tersedia.

## Spesifications
Bagian Specificarion tidak disertakan karena pada halaman tidak tersedia.

## Compatibility 
JavaAcript Set merupakan fitur **ES6 (ECMAScript 2015)** yang sudah didukung penuh oleh browser.|
| Browser |	Versi	| Waktu Dukungan |
| ------- | ----- | -------------- |
| Chrome	| 51	| Mei 2016 |
| Edge	| 15	| April 2017 |
| Firefox	| 54	| Juni 2017 |
| Safari	| 10	| September 2016 |
| Opera	| 38	| Juni 2016 |

## Reference 
W3Schools. (n.d.). _JavaScript Sets_. Retrieved December 27, 2026, from https://www.w3schools.com/js/js_sets.asp
