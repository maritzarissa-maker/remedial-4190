---
title: "AngularJS DataBinding"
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

## A. AngularJS Data Binding
Proses menghubungkan dan menyamakan data antara *Model* dan *View* dalam AngularJS. Sederhananya, ini memungkinkan data yang tersimpan di program akan ditampilkan di web.
- Model adalah tempat menyimpan data yang digunakan aplikasi
- Vies adalah tampilan yang akan dilihat dan digunakan di halaman web

## B. Data Model
Data Model, kumpulan data yang dipakai oleh aplikasi. Pada AngularJS data disimpan di `$scope` yang ada di controller lalu diakses dan ditampilkan di View.
```
var app = angular.module('myApp', []);
app.controller('myCtrl', function($scope) {
  $scope.firstname = "Jay";
  $scope.lastname = "Park";
});
```
Hasil yang akan dikeluarkan adalah **Jay** dan **Park** karena `$scope` digunakan untuk penghubung. Variabel `firstname` dan `lastname` di dalam $scope memberikan nilai sesuai yang sudah diisi. 

## C. HTML View 
View menjadi bagian dari aplikasi yang akan menampilkan informasi pada pengguna, biasanya dibuat oleh HTML. View mengambil dan menampilkan data yang tersimpan dalam Model dan AngularJS menyediakan 2 cara untuk menampilkan kode. 
1. Menggunakan `ng-bind`, perintah yang digunakan untuk menghubungkan isi suatu elemen HTML dengan data pada Model.
```
<p ng-bind="firstname"></p>
```
2. Penggunaan `{{ }}` kurung kurawal double untuk menampilkan data dari Model.
```
<p>Nama depan: {{ firstname }}</p>
```

## D. Perintah ng-model
Perintah untuk menghubungkan data pada Model dengan elemen HTML yang dapat menerima input dari pengguna dengan 3 elemen:
1. `input` untuk memasukkan data
2. `select` untuk memilih salah satu
3. `textarea` untuk memasukkan teks yang lebih panjang
```
<input ng-model="firstname">
```
Dengan `ng-model` data yang dimasukkan dapat disimpan dan digunakana

## E. Two-way Data Binding
Proses menghubungkan data antar Model dan View yang berjalan dua arah. Semua perubahan pada Model akan langsung ditampilkan di View dan sebaliknya. Proses akan berlangsung otomatis sehingga tidak perlu diubah secara manual. 
```
<div ng-app="myApp" ng-controller="myCtrl">
  Name: <input ng-model="firstname">
  <h1>{{firstname}}</h1>
</div>

<script>
var app = angular.module('myApp', []);
app.controller('myCtrl', function($scope) {
  $scope.firstname = "Jay";
  $scope.lastname = "Park";
});
</script>
```

## F. AngularJS Controller
Bertugas mengatur data dan fungsi yang digunakan dalam aplikasi yang biasanya dibuat menggunakan `app.controller()` dan menggunakan `$scope` untuk menghubungkan dengan View. Dengan Data Binding, Controller tidak perlu mengatur tampilan halaman secara langsung dan hanya perlu mengelola data, sedangkan AngularJS menyesuaikan tampilan ketika berubah. 
```
<div ng-app="myApp" ng-controller="myCtrl">
  <h1 ng-click="changeName()">{{firstname}}</h1>
</div>

<script>
var app = angular.module('myApp', []);
app.controller('myCtrl', function($scope) {
  $scope.firstname = "Jay";
  $scope.changeName = function() {
    $scope.firstname = "Yunjin";
  }
});
</script>
```

## G. 5 Contoh
### Contoh 1. Nama Pengguna
```
<div ng-app="">
  <p>Masukkan nama:</p>
  <input type="text" ng-model="nama">
  <p>Halo, {{nama}}!</p>
</div>
```
*Input:*
**Mara**
*Output*
**Hi, Jay!**

### Contoh 2. Total Belanja
```
<div ng-app="">
  <p>Harga barang:</p>
  <input type="number" ng-model="harga">
  <p>Jumlah barang:</p>
  <input type="number" ng-model="jumlah">
  <p>Total harga: {{harga * jumlah}}</p>
</div>
```
*Input*
**Harga barang: 15000**
**Jumlah barang: 3**
*Output*
**Total harga: 45000**

### Contoh 3. Kategori Buku
```
<div ng-app="">
  <p>Pilih kategori buku:</p>
  <select ng-model="kategori">
    <option value="Novel">Novel</option>
    <option value="Sejarah">Sejarah</option>
    <option value="Pendidikan">Pendidikan</option>
  </select>
  <p>Kategori yang dipilih: {{kategori}}</p>
</div>
```
*Input*
**Novel**
*Output*
**Kategori yang dipilih: Novel**

### Contoh 4. Status Peminjaman Buku
```
<div ng-app="myApp" ng-controller="myCtrl">
  <p>Status peminjaman: {{status}}</p>
  <button ng-click="ubahStatus()">Ubah Status</button>
</div>
<script>
var app = angular.module('myApp', []);
app.controller('myCtrl', function($scope) {
  $scope.status = "Belum Dikembalikan";
  $scope.ubahStatus = function() {
    $scope.status = "Sudah Dikembalikan";
  };
});
</script>
```
*Output awal*
**Status peminjaman: Belum dikembalikan**
*Setelah menekan tombol*
**Status pengembalian: Sudah dikembalikan**

### Contoh 5. Deskripsi Buku
```
<div ng-app="">
  <p>Masukkan deskripsi buku:</p>
  <textarea ng-model="deskripsi"></textarea>
  <h3>Deskripsi Buku:</h3>
  <p>{{deskripsi}}</p>
</div>
```
*Input*
**Buku ini membahas sejarah perkembangan perpustakaan di Indonesia**
*Output*
**Deskripsi buku: Buku ini membahas sejarah perkembangan perpustakaan di Indonesia**
