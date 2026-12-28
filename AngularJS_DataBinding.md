---
date: 2026-12-27
tittle: "AngularJS Data Binding"
group: "AngularJS"
sorts: 5
terms: "programing"
owner: Maritza Rafaliandra Yudhistira
description: "Explanation of the Contents and Parts of AngularJS Data Binding"
---

## General 
### Pengertian
Data Binding pada AngularJS merupakan proses yang menghubungkan dan menyamakan data antara Model dan View agar data dalam aplikasi dapat ditampilkan pada halaman web. Sinkronisasi selalu dilakukan 2 arah, apabila data di Model berubah, maka tampilan View berubah, begitupun sebaliknya.
Ada 2 bagian utama Data Binding, yaitu:
1. Model, kumpulan data yang dipakai aplikasi
2. View, bagian antarmuka yang dilihat dan digunakan pengguna, dibuat pakai HTML.

### Data Model
Kumpulan data yang digunakan oleh aplikasi. Data tersebut kemudian dapat diakses dan ditampilkan pada View.
```
var app = angular.module('myApp', []);
app.controller('myCtrl', function($scope) {
  $scope.firstname = "Jay";
  $scope.lastname = "Park";
});
```
Data di `$scope` bisa ditampilkan di View, asalkan bagian View tersebut masih berada dalam cakupan Controller yang sama. Hasil yang akan dikeluarkan adalah **Jay** dan **Park** karena `$scope` digunakan untuk penghubung. Variabel `firstname` dan `lastname` di dalam $scope memberikan nilai sesuai yang sudah diisi. 

### HTML View
View menjadi bagian dari aplikasi yang akan menampilkan informasi pada pengguna, biasanya dibuat oleh HTML. View mengambil dan menampilkan data yang tersimpan dalam Model dan AngularJS menyediakan 2 cara untuk menampilkan kode. 
1. Menggunakan `ng-bind`, perintah yang digunakan untuk menghubungkan isi suatu elemen HTML dengan data pada Model.
```
<p ng-bind="firstname"></p>
```
2. Penggunaan `{{ }}` kurung kurawal double untuk menampilkan data dari Model.
```
<p>Nama depan: {{ firstname }}</p>
```

### Perintah `ng-model`
Perintah untuk menghubungkan data pada Model dengan elemen HTML yang dapat menerima input dari pengguna dengan 3 elemen:
1. `input` untuk memasukkan data
2. `select` untuk memilih salah satu
3. `textarea` untuk memasukkan teks yang lebih panjang
```
<input ng-model="firstname">
```
Dengan `ng-model` data yang dimasukkan dapat disimpan dan digunakan.

### Two-way Data Binding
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

### AngularJS Controller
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

## Attribute
| Atribut | Fungsi |
| ------- | ------ |
| `ng-app` | Menandai elemen utama dan permulaan aplikasi |
| `ng-controller` | Menghubungkan bagian View dengan Controller tertentu |
| `ng-bind` | Menghubungkan isi HTML dengan data dari Model |
| `ng-model` | Menghubungkan data di Model dengan elemen HTML |
| `ng-click` | Menjalankan fungsi ketika elemen di klik |
| `{{ }}` | Menampilkan hasil ekspresi dari model pada halaman HTML |

**Elemen HTML yang dapat menggunakan `ng-model`**
- `<input>` menerima masukan data dari pengguna
- `<select>` menyediakan pilihan pada pengguna
- `<textarea>` menerima masukan teks lebih panjang

## Example
### Contoh 1. Nama Pengguna
```
<div ng-app="">
  <p>Masukkan nama:</p>
  <input type="text" ng-model="nama">
  <p>Halo, {{nama}}!</p>
</div>
```
*Input:*
**Jay**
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

## Security and Privacy 
Bagian security and privacy tidak disertakan dalam halaman AngularJS Data Binding

## Technical Summary
Bagian Technical Summary tidak disertakan karena dalam halaman tidak tersedia.

## Specification
Bagian Specification tidak disertakan karena pada halaman tidak tersedia.

## Compatibility
Bagian Compatibility tidak disertakan karena pada halaman tidak tersedia.

## Reference
W3Schools. (n.d.). _AngularjS Data Binding._ Retrived Desember 27, 2026, from https://www.w3schools.com/angularjs/angularjs_databinding.asp
