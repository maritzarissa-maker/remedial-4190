---
date: 2026-12-27
tittle: "JavaScript Advanced Object this"
Group: "JavaScript"
sorts: 284
terms: "programming"
owner: Maritza Rafaliandra Yudhistira
description: "Explanation of the Use of the this Keyword, Especially for Accessing Object" 
---

## General
### A. `this` dalam Object Method
`this` dalam JavaScript adalah kata kunci yang digunakan untuk menunjuk ke objek tempat method berada. 
```
const person = {
    firstName: "Harmoni",
    lastName: "Bumi",
    id: 5566,
    fullName: function() {
        return this.firstName + " " + this.lastName;
    }
};
```
Pada contoh `this` merujuk pada `person` karena `this.fullName` dan `this.lastName` mengambil nilai properti milik `person`.

### B. Object Method Binding 
Bagian ini `this` tetap merujuk pada objek yang memiliki method tersebut. 
```
const person = {
    firstName: "Harmoni",
    lastName: "Bumi",
    id: 5566,
    myFunction: function() {
        return this;
    }
};
```
`this` merujuk pada keseluruhan objek `person`

### C. Explicit Function Binding
JavaScript punya 2 method bawaan, yaitu `call()` dan `apply()` yang dapat dipakai untuk memanggil method dengan objek lain sebagai acuan. Sehingga bisa dapat menentukan sendiri objek mana yang dirujuk oleh `this` walau method punya objek berbeda. 
```
const person1 = {
    fullName: function() {
        return this.firstName + " " + this.lastName;
    }
};
const person2 = {
    firstName: "Harmoni",
    lastName: "Bumi"
};
person1.fullName.call(person2);
```
Method `fullName()` berasal dari `person1` namun dipanggil menggunakan `call(person2)`. Sehingga `this` dalam `fullName()` merujuk pada `person2` yang hasilnya adalah `"Harmoni Bumi"`.

### D. Function Borrowing
Method `bind()` memungkinkan sebuah objek menggunakan method milik objek lain. Method ini membuat fungsi baru dengan nilai `this` yang sudah ditentukan.
```
const person = {
    firstName: "Viviana",
    lastName: "Fillmore",
    fullName: function() {
        return this.firstName + " " + this.lastName;
    }
};
const member = {
    firstName: "Fiona",
    lastName: "Kamaniya"
};
let fullName = person.fullName.bind(member);
```
Dalam contoh, objek `member` mengambil method `fullName()` milik objek `person` lewat `bind(member` yang `this`-nya mengacu pada `member`. Sehingga saat fungsi `fullName()` hasil `bind` dipanggil, maka hasilnya adalah `"Fiona Kamaniya"`.

### E. Apa itu `this`?
Pada JavaScript, `this` dipakai untuk merujuk sebuah objek. Objek yang dirunjuk tergantung pada cara dan tempat `this` digunakan, seperti:
1. Jika dipakai **sendirian**, `this` mengacu pada objek global
2. Dalam **function biasa**, `this` mengacu pada objek global
3. Dalam **function strict mode**, `this` bernilai `undefined`
4. Dalam **object method**, `this` mengacu pada objek pemilik method
5. Dalam **event handler**, `this` mengacu pada elemen yag menerima event

### F. Urutan Prioritas
| Urutan | Penggunaan | Keterangan |
| ------ | ---------- | ---------- |
| 1	| bind()	| this ditentukan melalui fungsi yang menggunakan bind() |
| 2	| apply()	| this ditentukan melalui pemanggilan apply() |
| 2	| call()	| this ditentukan melalui pemanggilan call() |
| 3	| Object method	| this merujuk pada objek yang memiliki method |
| 4	| Global scope	| this merujuk pada objek global |

## Attribute 
### A. Mengatur Acuan `this` 
| Method	| Fungsi |
| ------- | ------ |
| call()	| memanggil fungsi dengan menentukan objek yang menjadi acuan this. Argumen diberikan satu per satu | 
| apply()	| memanggil fungsi dengan menentukan objek yang menjadi acuan this. Argumen diberikan dalam bentuk array |
| bind()	| membuat fungsi baru dengan acuan this yang sudah ditentukan. Fungsi tersebut dapat dipanggil kemudian |

### B. Objek Global 
Jika dipakai sendirian atau di dalam function biasa, `this` mengacu pada objek global, yang di browser berupa window. Lain halnya kalau function tersebut berjalan dalam strict mode, karena nilai this di dalamnya menjadi `undefined`.

## Example
### Contoh 1. mengakses Properti objek 
```
const mahasiswa = {
    nama: "Ivy",
    jurusan: "Kriminologi",
    
    perkenalan: function() {
        return "Nama saya " + this.nama +
               ", jurusan " + this.jurusan;
    }
};
console.log(mahasiswa.perkenalan());
```
**Nama saya ivy, jurusan Kriminologi**

### Contoh 2. Mengembalikan Objek
```
const buku = {
    judul: "Surat dari Pram",
    penulis: "Gigrey",

    tampilkan: function() {
        return this;
    }
};
console.log(buku.tampilkan().judul);
console.log(buku.tampilkan().penulis);
```
**Surat dari Pram**
**Gigrey***

### Contoh 3. Mengubah Acuan
```
const mahasiswa1 = {
    perkenalan: function() {
        return "Halo, nama saya " + this.nama;
    }
};
const mahasiswa2 = {
    nama: "Raden"
};
console.log(mahasiswa1.perkenalan.call(mahasiswa2));
```
**Halo, nama saya Raden**

### Contoh 4. memanggil Method dengan Objek Lain
```
const buku = {
    informasi: function(penerbit, tahun) {
        return this.judul + " diterbitkan oleh " +
               penerbit + " pada tahun " + tahun;
    }
};
const koleksi = {
    judul: "Bumi Manusia"
};
console.log(buku.informasi.apply(koleksi, ["Hasta Mitra", 1980]));
```
**Bumi Manusia diterbitkan oleh Hasta Mitra pada tahun 1980**

### Contoh 5. Meminjam Method 
```
const perpustakaan = {
    nama: "Perpustakaan Pusat",

    tampilkanNama: function() {
        return "Selamat datang di " + this.nama;
    }
};
const kampus = {
    nama: "UIN Jakarta"
};
const informasi = perpustakaan.tampilkanNama.bind(kampus);
console.log(informasi());
```
**Selamat datang di UIN Jakarta**

## Security and Privacy 
Bagian Security and Privacy tidak disertakan karena pada halaman tidak tersedia.

## Techncal Summary
Bagian Technical Summary tidak disertakan karena pada halaman tidak tersedia.

## Spesifications
Bagian Specification tidak disertakan karena pada halaman tidak tersedia.

## Compatibility 
Bagian Compatibility tidak disertakan karena pada halaman tidak tersedia.

## Reference
W3Schools. (n.d.). JavaScript this in Objects. Retrieved December 27, 2026, from https://www.w3schools.com/js/js_this.asp
