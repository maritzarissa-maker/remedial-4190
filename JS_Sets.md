---
title: "JavaScript Sets"
desc: "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Duis elit erat, bibendum quis eleifend id."
thumbnail: "asset/thumbnail.webp"
author: 
  - name: "Maritza Rafaliandra Yudhistira"
    role: "writer"
  - name: "John Doe"
    role: "tester"
published: "2026-12-08"
modified: "2026-12-08"
category:
  - "linux"
  - "package"
  - "tech"
tags:
  - "noctalia"
  - "wayland"
  - "linux desktop"
---

## A. JavaScript Set
Set, ukuran data yang digunakan untuk menyimpulkan kumpulan nilai unik yang tidak akan disimpan lebih dari satu kali. Dalam satu Set bisa berbagai jenis data, baik itu angka, huruf, atau objek. 

## B. Cara membuat Set
Dapat dibuat dengan 2 cara:
1. Masukkan array sebagai isi awal saat Set dibuat `new Set()`.
2. Membuat Set yang masih kosong, lalu mengisi dengan data lewat `add()`.

## C. The new Set() Method
### Array ke dalam `new Set()`
```
const angka = new Set([1, 2, 3, 4, 5]};
```
Kode membuat Set yang isinya angka 1, 2, 3, 4, 5. 
### Set kosong dan menambahkan nilai
```
const buah = new Set();
buah.add("Mangga");
buah.add("Durian");
buah.add("Anggur");
```
Set dalam keadaan kosong kemudian diisi menggunakan `add()`.
### Menambah nilai melalui variabel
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

## D. The Add() 
Metode `add()` digunakan untuk menambah nilai baru dalam Set.
```
const warna = new Set();
warna.add("Abu-abu);
warna.add("Coklat);
warna.add("Pink);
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

## E. Menampilkan isi Set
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

## F. Set Bagian Objek
Set termasuk dalam tipe data Objek dan ada 2 cara memeriksanya.
### Menggunakan typeof
```
typeof buah;
```
hasilnya **objek**
### Menggunakan instanceof
```
buah instanceof Set;
```
hasilnya **true** artinya `buah` adalah objek yang dibuat Set.

## G. 5 Contoh Penerapan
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
