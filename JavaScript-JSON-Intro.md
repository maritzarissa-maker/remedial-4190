---
date: 2026-12-27
tittle: "JavaScript JSON Intro"
Group: "JavaScript"
sorts: 201
terms: "programming"
owner: Maritza Rafaliandra Yudhistira
description: "An Introduction to JSON in JavaScript"
---

## General 
### A. Apa itu JSON
Singkatan dari *JavaScript Object Notation* yang merupakan format teks yang digunakan untuk menyimpan dan bertukar data. JSON mirip dengan objek JavaScript, dengan perbedaan bahwa JSON dapat digunakan oleh berbagai bahasa pemrograman lain. 

JSON digunakan untuk mengirim, menerima, dan emnyimpan data. Dalam JavaScript ada 2 metode untuk mengolh JSON:
1. `JSON.parse()` untuk mengubah teks JSON menjadi nilai JavaScript.
2. `JSON.stringify()` untuk mengubah nilai JavaScript menjadi JSON.

### B. Contoh JSON
Dapat digunakan untuk menggambarkan objek yang memiliki beberapa properti. 
```
{
  "name": "John",
  "age": 30,
  "city": "New York"
}
```
Menggambarkan objek seseorang yang memiliki 3 properti yang ditulis dalam bentuk berpasangan:
|Nama Properti | Nilai Properti |
| ------------ | -------------- |
| `name` | `Jay` |
| `age` | `24` |
| `city` | `Seattle` |

### C. Mengapa Menggunakan JSON
Komputer dan aplikasi perlu saling bertukar informasi, oleh karena itu diperlukan format data yang mudah dibaca dan digunakan oleh berbagai sistem. JSON memberikan pilihan format sederhana yang dapat dibuat dan dibaca oleh banyak bahasa. Biasanya digunakan untuk beberapa keperluan:
1. Mengirim data dari server web ke halaman web.
2. Mengirim data dari halaman web ke server.
3. Menyimpan data konfigurasi aplikasi.
4. Menyimpan data terstruktur dalam sebuah file.
5. Bertukar data antara satu aplikasi dengan aplikasi lainnya.

### D. JSON dan JavaScript
Cara penulisan JSON mirip dengan sintaks objek JavaScript, sehingga keduanya sering dikira sama. Padahal, JSON dan objek JavaScript adalah dua hal yang berbeda.
**Contoh JavaScript**
```
const person = {
  name: "Jay",
  age: 24,
  city: "Seattle"
};
```
**Contoh JSON**
```
{
  "name": "Jay",
  "age": 24,
  "city": "Seattle"
}
```
Perbedaan paling mencolok terdapat pada penulisan properti. JSON diapit tanda kutip (" "), sedangkan JavaScript tidak harus menggunakan tanda kutip. JSON merupakan format teks, bukan objek JavaScript, sehingga data perlu diubah sebelum bisa digunakan untuk nilai JavaScript. JavaScript menyediakan dua fungsi bawaan:
1. `JSON.parse()` untuk mengubah JSON menjadi nilai JavaScript
2. `JSON.stringify()` untuk mengubah nilai JavaScript ke JSON.

### E. Mengubah JSON menjadi JavaScript
Sebelum JavaScript dapat mengolah JSON, data harus diubah menjadi nilai JavaScript dahulu menggunakan `JSON.parse()`.
```
// Teks JSON
const text = '{"name":"Jay", "age":24, "city":"Seattle"}';
// Mengubah teks JSON menjadi objek JavaScript
const person = JSON.parse(text);
// Diakses dengan
console.log(person.name);
console.log(person.age.); 
console.log(person.city);
```
JSON.parse() tidak selalu menghasilkan objek karena hasil bergantung pada jenis nilai dalam JSON. 

### F. Mengubah JavaScript ke JSON 
Menggunakan metode `JSON.stringify()` untuk mengubah teks. 
```
const person = {
  name: "Jay",
  age: 24,
  city: "Seattle"
};
const text = JSON.stringify(person);
console.log(text);
//Disimpan pada variabel `text`
("name":"Jay","age":"24","city":"Seattle")
```

### G. JSON Round Trip 
Proses perubahan data dari teks JSON ke JavaScript, lalu dikembalikan lagi ke JSON.
```
JSON text -> JSON.parse() -> JavaScript value -> JSON.stringify() -> JSON text.
```

### H. Menyimpan Data
Diperlukan format tertentu agar dapat dibaca dan digunakan kembali. JSON mempermudah penyimpanan nilai JavaScript dalam bentuk teks. Terdapat beberapa hal yang harus dilakukan menggunakan JSON:
1. Menerima data teks dari server dan menggunakannya sebagai objek JavaScript.
2. Mengirim objek JavaScript ke server dalam bentuk teks.
3. Mengolah data sebagai objek JavaScript tanpa harus melakukan proses penerjemahan data yang rumit.

### I. File JSON
Data JSON dapat disimpan dalam bentuk file yang menggunakan ekstensi `.json`. MIME type untuk JSON adalah `application/json`.
```
{
  "id": 206,
  "name": "Jay Park",
  "city": "Seattle",
  "member": true
}
```

### J. JSON tidak bergantung pada Bahasa Pemrograman
Walau terinspirasi sintaks objek JavaScript, JSON tidak hanya bisa digunakan JavaScript. Banyak bahasa lain yang bisa membaca dan membuat data JSON. Terdapat 2 hal penting mengenai JSON:
1. JSON berbentuk teks dan tidak terikat bahasa pemrograman
2. JSON memudahkan pertukaran data antar komputer berbeda.

## Attribute
| Komponen |	Fungsi |
| -------- | ------- |
| JSON | format teks untuk menyimpan dan bertukar data |
| JSON.parse()	| mengubah teks JSON menjadi nilai JavaScript |
| JSON.stringify()	| mengubah nilai JavaScript menjadi teks JSON |
| name	| nama atau identitas suatu properti dalam JSON |
| value	| nilai yang dimiliki oleh suatu properti |
| const	| mendeklarasikan variabel yang tidak dapat diberi nilai ulang |
| console.log()	| menampilkan informasi pada console browser |
| id	| contoh properti yang digunakan untuk menyimpan identitas data |
| .json	| ekstensi file yang digunakan untuk menyimpan data JSON |
| application/json | MIME type untuk teks JSON |

## Example
### Contoh 1. Data Anggota dengan JSON.parse()
```
const text = '{"nama":"Jelita", "umur":20, "prodi":"Psikologi"}';
const anggota = JSON.parse(text);
console.log(anggota.nama);
console.log(anggota.umur);
console.log(anggota.prodi);
```
**Jelita**
**20**
**Psikologi**

### Contoh 2. Data Buku menjadi JSON
```
const buku = {
  judul: "Kembali ke Batavia",
  penulis: "Gigrey",
  tahun: 2025.
};
const dataJSON = JSON.stringify(buku);
console.log(dataJSON);
```
**{"judul":"Kembali ke Batavia","penulis":"Gigrey","tahun":2025}**

### Contoh 3. Informasi Peminjaman Buku
```
const text = '{"nama":"Baila", "judul":"The Little Prince", "status":"Dipinjam"}';
const peminjaman = JSON.parse(text);
console.log("Nama Peminjam: " + peminjaman.nama);
console.log("Judul Buku: " + peminjaman.judul);
console.log("Status: " + peminjaman.status);
```
**Nama peminjam: Baila**
**Judul buku: The Little Prince**
**Status: Dipinjam**

## Contoh 4. Data Mahasiswa menjadi JSON
```
const mahasiswa = {
  nama: "Maiko",
  kelas: "A",
  semester: 2
};
const data = JSON.stringify(mahasiswa);
console.log(data);
```
**{"nama":"Maiko","kelas":"A","semester":2}**

### Contoh 5. JSON Round Trip pada Data Koleksi Buku
```
const text = '{"judul":"Pesta Halloween", "penulis":"Agatha Christie"}';
const buku = JSON.parse(text);
const dataJSON = JSON.stringify(buku);
console.log(buku.judul);
console.log(dataJSON);
```
**Pesta Halloween**
**{"judul":"Pesta Halloween","penulis":"Agatha Christie"}**

## Security and Privacy 
Bagian Security and Privacy tidak disertakan karena pada halaman tidak tersedia.

## Techncal Summary
Bagian Technical Summary tidak disertakan karena pada halaman tidak tersedia.

## Spesifications
| Spesifikasi | Keterangan | 
| ----------- | ---------- |
| Format file	| JSON |
| Ekstensi file |	.json |
| MIME type |	application/json |
| Bentuk data |	Teks |
| Pengolahan dalam JavaScript |	JSON.parse() dan JSON.stringify() |

## Compatibility 
JSON tidak hanya bisa digunakan oleh JavaScript. Namun, bisa digunakan oleh bahasa pemrograman lainnya karena berbentuk teks dan sederhana. Berbagai bahasa pemrograman mampu membaca dan membuat data JSON, sehingga pertukaran data tetap bisa dilakukan meskipun aplikasi dan komputernya memakai teknologi yang berbeda.

## Reference 
W3Schools. (n.d.). _JavaScript JSON_. Retrieved December 27, 2026, from https://www.w3schools.com/js/js_json.asp
