---
date: 2026-12-27
tittle: "JavaScript Version 2020"
Group: "JavaScript"
sorts: 186
terms: "programing"
owner: Maritza Rafaliandra Yudhistira
description: "Explanation of the Contents of JavaScript 2020 and Its New Features"
---

## General 
### Fitur Baru 
JavaScript 2020 atau ECMAScript 2020 memperkenalkan fitur-fitur baru yang berguna untuk pengembangan JavaScript dalam menulis kode agar lebih praktis. 
1. `BigInt`
2. `String matchAll()`
3. `Promise.allSettled()`
4. `Dynamic Import`
5. `globalThis`
6. `import.meta`
7. `Namespace Exports`

Selain itu terdapat lima operator baru, yaitu: `??, ?., &&=, ||=, ??=` 

### JavaScript BigInt
Tipe data yang digunakan untuk menyimpan bilangan bulat berukuran sangat besar, yang tidak bisa ditampilkan secara akurat menggunakan tipe data `Number`. JavaScript hanya dapat menyimpan bilangan bulat sekitar 15 digit menggunakan `Number`. Jika jumlah digit melebihi batas tersebut, hasilnya tidak akurat. Terdapat 2 cara membuat BigInt:
1. Menggunakan `n` dibagian akhir `let x = 4725796083904687284627n;`
2. Menggunakan fungsi `BigInt()` seperti `let y = BigInt(9857250920357375092)

Untuk mengetahui tipe data dari Bigint dapat menggunakan `typeof` yang nanti hasilnya adalah `bigint`
```
let x = BigInt(340527590894802958473593);
let type = typeof x;
```

### JavaScript String matchAll()
Sebelum ES2020, tidak ada metode khusus untuk mencari semua kecocokan teks beserta detailnya sekaligus. ES2020 lalu menghadirkan `matchAll()` untuk menemukan seluruh bagian string yang sesuai dengan pola pencarian.
```
const iterator = text.matchAll("Tikus");
```
Jika memakai regular expression, `g` (global) wajib dimasukkan. Tanpanya, JavaScript akan memunculkan `TypeError`.
```
const iterator = text.matchAll(/Tikus/g);
```
Jika pencarian tidak membedakan kapital dan nonkapital, gunakan tanda `i` (insensitive). 
```
const iterator = text.matchAll(/Tikus/gi);
```

### Nullish Coalescing operator (??)
Operator `??` berguna untuk menentukan nilai yang dipakai, tergantung tersedia atau tidak nilainya. Jika nilai pertama bukan `null` maka nilai itu yang digunakan. Lalu sebaliknya, jika nilai pertama `null` maka akan memakai nilai kedua. Cocok untuk menetapkan nilai default atau cadangan. Berbeda dengan `||`, operator `??` menganggap `null` sebagai nilai kosong sehingga 0 dan string kosong tetap valid. 
```
let name = null;
let text = "missing";
let result = name ?? text;
```
Nilai `name` adalah `null` sehingga yang akan muncul di `result` berisi `missing`.

### Operator Optional Chaining (?.)
Digunakan untuk mengakses properti objek dengan lebih aman. Jika objek bernilai `null` JS akan memberikan hasil `undefined`, bukan `error`.
```
const car = {
  type: "Fiat",
  model: "500",
  color: "white"
};
let name = car?.name;
```
Karena `car` tidak memiliki properti `name` maka hasilnya `undefined`. Optional chaining tidak hanya dapat digunakan untuk properti objek, bisa dipakai juga untuk fungsi dan akses array. 
1. Pada fungsi
  - `obj.method?.()` untuk menjalankan metode jika tersedia, jika tidak maka `undefined`
  - `let x = fn?.()` untuk menjalankan fungsi jika tersedia, jika tidak ada nilai `x` maka `undefined`.
2. Pada array
  - `arr?.[2]` untuk mengankses elemen indeks 2 dengan aman
  - `arr?.[1]?.name` untuk akses `name` pada indeks 1 dengan aman
  - `arr?.map(fn)` untuk manggil metode `map()` jika ada array
  - `arr?.[0] ?? "N/A"` untuk ambil elemen pertama atau gunakan "N/A" jika data tidak ada

### Logical AND Assignment (&&=)
Disebut Logical AND Assignment, digunakan untuk memberi nilai baru ke variabel jika nilai variabel sebelumnya dianggap true. Jika nilai pertama true maka nilai kedua diberikan. Jika nilai pertama false, maka variabel berubah. 
```
let x = 22;
x &&= 27;
```
Karena nilai `x` 22 dianggap benar maka nilai `x` akan berubah menjadi 27. 

### Logical OR Assignment (||=)
Disebut Logical OR Assignment, digunakan untuk memberi nilai baru pada variabel jika nilai dianggap false. Jika nilai pertama false, maka nilai kedua akan diberikan. Jika nilai pertama true maka variabel tidak berubah. 
```
let x = 24;
x ||= 18;
```
Karena `x` adalah 24 dianggap true maka nilai tetep 24.

### Nullish Coalescing Assignment (??=)
Disebut Nullish Coalescing Assignment, digunakan untuk memberikan nilai baru kepada variabel jika nilai sebelumnya adalah `null`. Jika variabel sudah memiliki nilai selain kondisi tersebut, nilainya tidak akan berubah.
```
let x;
x ??= 10;
```
karena `x` belum ada nilai maka nilai `x` diisi 10.

### JavaScript Promise.allSettled()
Metode ini dipakai untuk menjalankan beberapa Promise secara bersamaan, lalu menunggu sampai semuanya selesai. Metode malporkan status setiap Promise, baik yang berhasil maupun yang gagal. Tidak seperti `Promise.all()` yang langsung gagal begitu ada satu Promise yang ditolak, `Promise.allSettled()` tetap menunggu sampai semua proses selesai.
```
// Membuat Promise pertama
const myPromise1 = new Promise((resolve, reject) => {
  setTimeout(resolve, 200, "King");
});

// Membuat Promise kedua
const myPromise2 = new Promise((resolve, reject) => {
  setTimeout(resolve, 100, "Queen");
});

// Menunggu seluruh Promise selesai
Promise.allSettled([myPromise1, myPromise2]).then((results) =>
  results.forEach((x) => console.log(x.status))
);
```
`Promise,allSettled()` digunakan ketika ingin menjalankan semua Promise tanpa harus menghentikan proses hanya karena ada yang gagal. 

### JavaScript Dynamic Import
Dynamic Import adalah fitur yang memungkinkan modul JavaScript dimuat hanya saat dibutuhkan, jadi tidak harus langsung dimuat sejak program pertama kali berjalan. Untuk menggunakannya, kita memakai `import()`.
```
import("./module.js");
```
Ketentuan: `import()` harus berupa string atau yang menghasilkan lokasi modul. Dynamic Import harus dijalankan dalam script bertipe module menggunakan `<script type="module">`.
| Jenis Import | Contoh | Waktu memuat |
| ------------ | ------ | ------------ |
| Static | import { add } from './math.js'; | Saat Program dimulai |
| Dynamic | const math = await import('./math.js'); | Ketika modul dibutuhkan |

### JavaScript globalThis
Cara standar untuk mengakses objek global JavaScript, di lingkungan mana pun program tersebut dijalankan. Objek global adalah objek utama yang tersedia di sebuah lingkungan JavaScript. Namanya bisa berbeda, tergantung tempat kode dijalankan:
1. Di browser, namanya windows
2. Di Node.js, namanya global
3. Di Web Workers, namanya self

Perbedaan ini dulu bisa menimbulkan masalah saat kode yang sama dijalankan di lingkungan lain. Karena itu, ES2020 menghadirkan `globalThis` sebagai satu cara seragam untuk mengakses objek global di mana saja.
```
globalThis === window; // true di browser
globalThis === global; // true di Node.js
```
`globalThis` digunakan untuk membuat variabel global.
```
globalThis.appName = "W3Schools Demo";
```
Dulu, sebelum ada `globalThis`, pengembang perlu menulis beberapa pengecekan untuk mengetahui lingkungan tempat kode berjalan, lalu memilih objek global yang sesuai. Sekarang cara itu tidak diperlukan lagi.

### JavaScript import.meta
Fitur ini menghasilkan sebuah objek yang memuat informasi tentang modul yang sedang dipakai. Informasi yang dapat diperoleh adalah URL. Fitur ini digunakan untuk mendapatkan informasi mengenai modul. 
```
const myObject = import.meta;
```

### Module Namespace Exports
Memungkinkan mengekspor ulang isi sebuah modul di bawah `namespace`. jadi tiap bagian tidak perlu diimpor atau diekspor satu per satu. Seluruh bagian modul dapat dikelompokkan dalam satu nama, `utils`. 
**Sebelum Namespace Exports**
```
// Mengekspor seluruh bagian secara langsung
export * from "./utils.js";
// Menggunakan bagian yang diekspor
import { add } from "./math.js";
```
**Setelah Namespace Exports**
```
// Mengekspor seluruh isi sebagai namespace
export * as utils from "./utils.js";
// Mengimpor namespace
import { utils } from "./math.js";
```

## Attribute 
### Operator Baru
| Operator | Nama | Kegunaan |
| -------- | ---- | -------- | 
| ?? | Nullish Coalescing | mengambil nilai pertama jika bukan `null` atau `undefined`, jika tidak menggunakan nilai kedua |
| ?. | Optional Chaining | mengakses properti objek, fungsi, atau array dengan aman |
| &&= | Logical AND Assignment | memberikan nilai kedua jika nilai pertama true |
| ||= | Logical OR Assignment | memberikan nilai kedua jika nilai pertama false |
| ??= | Nullish Coalescing Assignment | memberikan nilai kedua jika nilai pertama `null` atau `undefined` | 

### Metode dan Sintaks 
| Sintaks | Keterangan | 
| ------- | ---------- | 
| BigInt() | membuat nilai dengan tipe data BigInt | 
| typeof | memeriksa tipe data suatu nilai |
| matchAll() | mencari seluruh kecocokan pola teks dalam string |
| Promise.allSettled() | menunggu seluruh Promise selesai dan mengembalikan statusnya |
| import() | memuat modul JavaScript secara dinamis |
| globalThis | mengakses objek global JavaScript |
| import.meta | mengakses informasi mengenai modul yang sedang digunakan |
| export * as	| mengekspor seluruh isi modul sebagai namespace |

## Example
### Contoh 1. Menghitung Jumlah Pengunjung dengan BigInt
```
let pengunjung = 12345678901234567890n;
let tambahan = 1000n;
let total = pengunjung + tambahan;
console.log(total);
```
**12345678901234568890n**

### Contoh 2. Kemunculan Kata di Buku dengan matchAll()
```
const data = "Buku Fiksi, buku pelajaran, buku tulis";
const hasil = data.matchAll(/buku/gi);
for (const x of hasil) {
  console.log(x[0]);
}
```
**Buku, buku, buku**

### Contoh 3. Informasi Anggota dengan Nullish Coalescing & Optional Chaining
```
const anggota = {
  nama: "Jay",
  alamat: null
};
let nama = anggota?.nama ?? "Tidak diketahui";
let alamat = anggota?.alamat ?? "Belum diisi";
console.log(nama);
console.log(alamat);
```
**Jay**
**Belum diisi**

### Contoh 4. Jumlah Stok Buku dengan Operator Assignment
```
let stokBuku = 10;
let stokTambahan = 5;
stokBuku &&= stokTambahan;
console.log(stokBuku);

let stokCadangan = 0;
stokCadangan ||= 3;
console.log(stokCadangan);

let stokBaru;
stokBaru ??= 7;
console.log(stokBaru);
```
**5, 3, 7**

### Contoh 5. Proses Peminjaman dengan Promise.allSettled()
```
const proses1 = Promise.resolve("Peminjaman berhasil");
const proses2 = Promise.reject("Buku tidak tersedia");
Promise.allSettled([proses1, proses2]).then((hasil) => {
  hasil.forEach((data) => {
    console.log(data.status);
  });
});
```
**fulfilled**
**rejected**

## Security and Privacy 
Bagian Security and Privacy tidak disertakan karena pada halaman tidak tersedia. 

## Technical Summary
Bagian Technical Summary tidak disertakan karena pada halaman tidak tersedia. 

## Spesification
Bagian Specification tidak disertakan karena pada halaman tidak tersedia.

## Compatibility 
| Browser | Versi Minimum | Tanggal Rilis |
| ------- | ------------- | ------------- |
| Chrome | 80	| Februari 2020
| Edge	| 80	| Februari 2020
| Firefox	| 80	| Agustus 2020
| Safari	| 14.1	| April 2021
| Opera	| 67	| Maret 2020

## Reference
W3Schools. (n.d.). _JavaScript 2020_. Retrieved December 27, 2026, from https://www.w3schools.com/js/js_2020.asp
