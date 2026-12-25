---
title: "JS Object this"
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

## A. `this` dalam Object Method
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

## B. Object Method Binding 
Bagian ini `this` tetap merujuk pada objek yang memiliki method tersebut. 
```
const person = {
    firstName: "John",
    lastName: "Doe",
    id: 5566,
    myFunction: function() {
        return this;
    }
};
```
`this` merujuk pada keseluruhan objek `person`

## C. Explicit Function Binding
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

## D. Function Borrowing
Method `bind()` membuat kita bisa menggunakan method milik suatu objek untuk mengakses properti objek berbeda. 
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

## E. Apa itu `this`?
Pada JavaScript, `this` dipakai untuk merujuk sebuah objek. Objek yang dirunjuk tergantung pada cara dan tempat `this` digunakan, seperti:
1. Jika dipakai **sendirian**, `this` mengacu pada objek global
2. Dalam **function biasa**, `this` mengacu pada objek global
3. Dalam **function strict mode**, `this` bernilai `undefined`
4. Dalam **object method**, `this` mengacu pada objek pemilik method
5. Dalam **event handler**, `this` mengacu pada elemen yag menerima event

## F. 5 Contoh 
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
