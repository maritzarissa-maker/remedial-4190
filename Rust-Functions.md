---
date: 2026-12-27
tittle: "Rust Function"
Group: "Rust"
sorts: 12
terms: "programming"
owner: Maritza Rafaliandra Yudhistira
description: "Explanation of Functions in Rust"
---

## General
### A. Functions
Fungsi diartikan sebagai kumpulan kode yang punya tugas khusus. Kode di dalamnya tidak langsung berjalan, tetapi baru bisa dieksekusi saat fungsinya dipanggil. Functions membuat program menjadi lebih rapih dan tidak perlu menulis kode yang sama berkali-kali. Programmer juga dapat lebih mudah memahami dan mengembangkan program. 

### B. Membuat Functions 
Dalam Rust, functions dibuat dengan menulis `fn`, lalu diikuti oleh nama functions dan tanda kurung (). Perintah yang ingin dijalankan ditaruh kedalam kurung kurawal {}.
```
fn nama_functions() {
  //kode yang ingin dijalankan
}
```

### C. Memanggil Functions 
Fungsi yang sudah ada perlu dipanggil agar dapat dijalankan. Caranya dengan menuliskan nama functions lalu diikuti oleh tanda kurung () agar kode dapat dieksekusi. Jika functions tidak dipanggil, kode tidak akan bisa dijalankan. 
```
fn say_hello() {
  println!("Hello Semua!!!");
}
fn main() {
  say_hello();
}
```
Hasil yang akan keluar jika program dijalankan adalah **Hello Semua!!!**. `say_hello()` berisi perintah untuk menampilkan tulisan, ketika dipanggil kedalam `main()`, maka program akan menjalankan perintah dan menampilkan ke layar.

### D. Functions dengan Parameter
Functions bida menerima data dari luar lewat parameter, yang harus ditulis dalam tanda kurung () ketika fungsi dibuat. Hal tersebut dapat membuat satu fungsi dapat dipakai untuk mengolah data yang berbeda dan tidak perlu membuat fungsi baru setiap data. 
```
fn salam(nama: &str) {
  println!(Hii, {}<3", nama);
}
fn main() {
  salam("Jay");
}
```
Hasil yang akan muncul adalah **Hii, Jay<3**. `nama` merupakan parameter untuk menerima data teks, `&str`menunjukkan parameter menggunakan string, dan "Jay" merupakan nilai yang dikirmkan. Sehingga ketika salam("Jay") dijalankan akan diterima dan ditampilkan. 

### E. Functions dengan Nilai Kembali
Function juga menghasilkan nilai dan mengirimkannya ke program yang memanggilnya lagi, bukan hanya menjalankan perintah. Dalam Rust, tipe data dari nilai ditentukan dengan tanda panah `->` yang ditulis setelah nama fungsi dan parameter. Sedangkan untuk mengembalikan hasilnya, bisa menggunakan `return`. 
```
fn tambah(a: i32, b:i32) -> i32 {
  return a + b;
}
fn main() {
  let sum = tambah(3, 4);
  println!("Sum is: {}", sum);
}
```
Hasil yang akan keluar adalah **Sum is: 7** dengan keterangan `a` dan `b` merupakan parameter yang berisi bilangan bulat, `i32` tipe data bilangan bulat 32-bit, `-> i32` memberi informasi bahwa fungsi akan mengembalikan nilai tipe `i32`, `return a + b` digunakan untuk mengembalikan nilai penjumlahan, dan `let sum` untuk menyimpan nilai yang dikembalikan oleh functions.

Terdapat cara lain mengembalikan nilai dalam Rust, karena `return` tidak terlalu diperlukan. Jika ingin tanpa `return`, bisa langsung menulis hasil perhitungan pada baris akhir tanpa penggunaan titik koma (;).
```
fn tambah(a: i32, b:i32) -> i32 {
  a + b
}
fn main() {
  let sum = tambah(3, 4); 
  println!("Sum is: {}", sum);
}
```
Hasil yang akan keluar tetap sama seperti cara sebelumnya, hanya berbeda pada cara penulisan nilai yang dikembalikan. 

## F. Alasan Menggunakan Functions
1. **Merapikan struktur kode** membantu agar beberapa bagian lebih terorganisir
2. **Mengurangi pengulangan kode** perintah cukup ditulis satu kali dalam functions dan jika ingin digunakan kembali maka harus dipanggil.
3. **Mempermudah pembacaan dan perubahan kode** agar kode mudah dipahami, diperiksa, dan diperbaiki.

## Attribute
| Elemen |	Kegunaan |
| ------ | --------- |
| fn |	Kata kunci untuk membuat fungsi |
| main()	| Fungsi utama yang menjadi titik awal eksekusi program Rust |
| ()	| Digunakan untuk menuliskan parameter atau memanggil fungsi |
| {}	| Menandai bagian isi atau perintah di dalam fungsi |
| Parameter	| Variabel yang menerima informasi ketika fungsi dipanggil |
| Argumen	| Nilai yang dikirimkan kepada parameter ketika fungsi dipanggil |
| &str	| Tipe data string slice yang dapat digunakan sebagai parameter teks |
| i32	| Tipe data bilangan bulat 32-bit |
| ->	| Menunjukkan tipe data nilai yang dikembalikan fungsi |
| return	| Mengembalikan nilai dari fungsi |
| println!()	| Macro untuk menampilkan teks dan nilai ke layar |
| ;	| Mengakhiri sebuah pernyataan. Pada ekspresi terakhir fungsi yang mengembalikan nilai, titik koma tidak digunakan jika nilai tersebut ingin dikembalikan secara otomatis |

## G. Contoh Penerapan
### Contoh 1. Identitas Mahasiswa
```
fn identitas(nama: &str, prodi: &str) {
  println!("Nama: {}", nama);
  println!("Program studi: {}", prodi);
}
fn main() {
  identitas("Jay", "Manajemen");
}
```
**Nama: Jay**
**Program Studi: Manajemen**

### Contoh 2. Luas Persegi Panjang
```
fn luas_persegi(panjang: i32, lebar: i32) -> i32 {
    panjang * lebar
}
fn main() {
    let hasil = luas_persegi(10, 5);
    println!("Luas persegi panjang: {}", hasil);
}
```
**Luas persegi panjang: 50**

### Contoh 3. Kelulusan Mahasiswa
```
fn cek_kelulusan(nilai: i32) {
    if nilai >= 75 {
        println!("Mahasiswa dinyatakan lulus.");
    } else {
        println!("Mahasiswa belum lulus.");
    }
}
fn main() {
    cek_kelulusan(85);
}
```
**Mahasiswa dinyatakan lulus**

### Contoh 4. Total Harga Buku 
```
fn total_harga(harga: i32, jumlah: i32) -> i32 {
    harga * jumlah
}
fn main() {
    let total = total_harga(25000, 3);
    println!("Total pembelian: Rp{}", total);
}
```
**Total pembelian: Rp75000**

### Contoh 5. Rata-rata Nilai
```
fn rata_rata(a: f64, b: f64, c: f64) -> f64 {
    (a + b + c) / 3.0
}
fn main() {
    let hasil = rata_rata(80.0, 90.0, 85.0);
    println!("Rata-rata nilai: {}", hasil);
}
```
**Rata-rata nilai: 85**

## Security and Privacy 
Bagian Security and Privacy tidak disertakan karena pada halaman tidak tersedia.

## Techncal Summary
Bagian Technical Summary tidak disertakan karena pada halaman tidak tersedia.

## Spesifications
Bagian Specification tidak disertakan karena pada halaman tidak tersedia.

## Compatibility 
Bagian Compatibility tidak disertakan karena pada halaman tidak tersedia.

## Reference
W3Schools. (n.d.). Rust Functions. Retrieved December 28, 2026, from https://www.w3schools.com/rust/rust_functions.php
