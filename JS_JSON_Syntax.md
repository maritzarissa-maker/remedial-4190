---
title: "JS JSON Syntax"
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

## A. JSON Syntax
Aturan penulisan sederhana JSON untuk menggambarka data terstruktur. Satu dokumen berisi satu nilai JSON, dapat berupa:
1. Object
2. Array
3. String
4. Number
5. Boolean
6. Null

## B. JSON Object Literals
JSON Object ditulis di dalam kurung kurawal { } dan berisi properti berupa pasangan nama (key) dan nilai (value). Nama dan nilainya dipisahkan dengan titik dua (:), sedangkan antarpasangan dipisahkan dengan koma. Nama propertinya juga wajib diapit tanda kutip ganda.
```
{
  "name": "Tara",
  "age": 18,
  "car": null
}
```
`"name"` adalah nama properti dengan nilai `"Tara"`. `"age"` nama properti dengan nilai `"18"`. `"car"` nama properti dengan nilai `null`.
| Jenis nilai | Contoh |
| ----------- | ------ |
| String | `"Tara"` |
| Number | `20` |
| Boolean | `true` |
| Null | `null` | 
| Object | `{"name":"Tara"} |
| Array | [1, 2, 3} |

JSON pada dasarnya hanyalah format teks, bukan objek JavaScript. Setelah teks JSON berbentuk objek dikonversi dan disimpan ke dalam variabel, barulah ia menjadi objek JavaScript.

## C. JSON Array Literals
Kumpulan nilai yang ditulis menggunakan kurung siku [], array dapat berisi nol atau lebih nilai yang tiap nilai dipisahkan tanda koma. 
```
["Le Mineral", "Aqua", "Cleo"]
[
  "Daging ayam",
  "Daging sapi",
  "Daging kambing"
]
[A, B, C, D, E]
```
JSON Array juga dapat menggunakan 6 jenis data JSON.

## D. Aturan Dasar Penulisan JSON
Sintaks JSON terinspirasi dari penulisan objek javaScript, dengan JSON yang memiliki aturan lebih ketat. Beberapa aturan dasar JSON:
1. Kurung kurawal { } digunakan untuk menuliskan Object.
2. Properti ditulis dalam bentuk pasangan nama dan nilai.
3. Setiap properti dipisahkan menggunakan tanda koma.
4. Kurung siku [ ] digunakan untuk menuliskan Array.
5. String harus menggunakan tanda kutip ganda.

## E. Hal Tidak Diperbolehkan di JSON
Terdapat beberapa fitur yang tidak diperbolehkan di JSON walau di JavaScript diperbolehkan. Seperti nama program tanpa tanda kutip, string menggunakan kutip satu, koma setelah elemen terakhir, komentar. Penulisan JSON harus mengikuti aturan khusus agar dapat di baca. 

## F. JSON Property Names
Nama properti JSON harus berupa String dan ditulis menggunakan tanda kutip ganda, jika tidak maka tidak akan terbaca. 
```
{
  "name": "Kalila"
}
```

## G. JSON Strings
String menggunakan tanda kutip ganda.
```
{
  "city": "Amsterdam"
}
```
Penggunaan tanda kutip satu tidak diperbolehkan untuk menulis Strings

## H. Spasi Kosong
Whitespace adalah karakter kosong, misalnya spasi, tab, dan baris baru. Di JSON, whitespace yang berada di luar String tidak mengubah isi atau nilai data. Jadi, kita bebas memakai spasi dan baris baru supaya susunan JSON lebih enak dibaca.
```
{"name":"Karelio", "age":26}
```
```
{
  "name": "Karelio",
  "age": 26
}
```

## I. Koma di Akhir
Pada JSON, koma tidak boleh diletakkan setelah properti terakhir pada Objek maupun nilai akhir Array. Berfungsi hanya untuk memisahkan satu properti atau nilai dengan yang berikutnya. 
```
{
  "name": "Amara",
  "age": 15
}
```

## J. Komentar Tidak Diperbolehkan
Komentar tidak bisa ditulis di dalam JSON. Kalau di JavaScript kita bisa memakai // atau /* ... */, di JSON kedua bentuk komentar tersebut tidak diperbolehkan. Contoh penulisan yang salah:
```
{
  // Nama pelanggan
  "name": "John"
}
```
`// Nama pelanggan` menyebabkan penulisan tidak valid di JSON. 

## K. 5 Contoh
### Contoh 1. Data Anggota GYM
```
const text = `{
  "nama": "Attar",
  "umur": 28,
  "member": "1 Tahun"
}`;
const anggota = JSON.parse(text);
console.log(anggota.nama);
console.log(anggota.umur);
console.log(anggota.member);
```
**Attar**
**28**
**1 Tahun**

### Contoh 2. Daftar Menu Hidangan
```
const text = `[
  "Rendang",
  "Telur dadar",
  "Ikan tongkol",
  "Tunjang"
]`;
const menu = JSON.parse(text);
console.log(menu);
```
**["Rendang", "Telur dadar", "Ikan tongkol", "Tunjang"]**

### Contoh 3. Menyimpan Jenis Nilai JSON
```
const text = `{
  "nama": "Ella",
  "umur": 22,
  "pekerja": true,
  "alamat": null,
  "hobi": ["Membaca", "Tidur"]
}`;
const data = JSON.parse(text);
console.log(data.nama);
console.log(data.umur);
console.log(data.pekerja);
console.log(data.alamat);
console.log(data.hobi);
```
**Ella**
**22**
**true**
**null**
**["Membaca", "Tidur"]**

### Contoh 4. Nyimpan Data dengan Whitespace
```
const text = `{
  "judul": "Before May",
  "penulis": "KIL",
  "tahun": 2022
}`;
const buku = JSON.parse(text);
console.log(buku);
```
**{judul: "Before May". penulis: "KIL", tahun: 2022}**

### Contoh 5. Data Peminjaman Buku
```
const text = `{
  "nama": "Ersya",
  "judul": "Pesta Halloween",
  "status": "Dipinjam",
  "denda": null
}`;
const peminjaman = JSON.parse(text);
console.log("Nama: " + peminjaman.nama);
console.log("Buku: " + peminjaman.judul);
console.log("Status: " + peminjaman.status);
console.log("Denda: " + peminjaman.denda);
```
**Nama: Ersya**
**Buku: Pesta Halloween**
**Status: Dipinjam**
**Denda: null**
