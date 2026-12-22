---
title: "Kotlin Precedence"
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

## A. Kotlin Operator Precedence 
Operator Precendence atau bisa diartikan sebagai prioritas operator adalah aturan yang menentukan urutan pengerjaan operator dalam sebuah perhitungan. Jika dalam satu baris terdapat beberapa operator, Kotlin akan menentukan operator mana yang harus dikerjakan duluan. Contohnya terdapat dalam Matematika.
 ```
 val result = 2 + 3 * 4
 printIn(result)
 ```
 Hasilnya adalah **14** karena perkalian dan pembagian dikerjakan lebih dulu, lalu mengerjakan penjumlahan dan pengurangan.

## B. Parentheses Come First (Tanda Kurung lebih dulu)
Tanda kurung () digunakan untuk menentukan urutan pengerjaan operasi yang akan dihitung lebih dulu. Dengantanda kurung, program akan tau bagian mana dahulu yang harus dikerjakan, meskipun memiliki prioritas lebih rendah.
```
val result = (2 + 3) * 4
printIn(result)
```
Hasilnya adalah **20** karena **(2 + 3)** dikerjakan lebih dahulu lalu hasilnya baru dikali dengan **4**.

## C. Order of Operations (urutan prioritas operator)
Bahasa ini memiliki urutan prioritas yang digunakan sebagai pedoman ketika terdapat beberapa operator dalam satu baris.
Prioritas | Operator | Keterangan |
--------- | -------- | ---------- |
1 | ( ) | Tanda kurung|
2 | ++, --, ! | Menambah nilai, mengurangi nilai, membalikan hasil logika |
3 | *, /, % | Perkalian, Pembagian, sisa pembagian dua bilangan bulat |
4 | +, - | Penjumlahan dan pengurangan |
5 | <, >, <=, >= | Perbandingan |
6 | ==, != | Sama dengan dan tidak sama dengan |
7 | && | AND (dan) |
8 | \|\| |OR (atau) |
9 | =, +=, -=, *=, /= | Operator penugasan |

Jika terdapat dua operator dengan tingkat prioritas yang sama maka akan dikerjakan dari kiri ke kanan. Operasi perhitungan dikerjakan sebelum operasi perbandingan.

## D. AND (&&) Before OR (||)
AND (&&) memiliki prioritas lebih tinggi dibanding OR (||). Jika kedua operator tersebut digunakan dalam satu baris, AND (&&) akan dioperasikan lebih dulu. 

## E. Contoh 
### Contoh 1
```
fun main () {
  val a = 10
  val b = 5
  val c = 2 
  val hasil = a + b * c
  printIn("Hasil perhitungan: $hasil")
}
```
```
 **Hasil: 20** 
```
### Contoh 2
```
fun main () {
  val harga_barang = 10000
  val jumlah_barang = 3
  val diskon = 5000
  val total = (harga_barang * jumlah_barang) - diskon
  printIn("Total pembayaran: %total")
}
```
```
**Total pembayaran; 25000**
```
### Contoh 3
```
fun main () {
  val nilai_pertama = 75
  val nilai_kedua = 15 
  val batasNilai = 80 
  val hasil = nilai_pertama + nilai_kedua >= batasNilai
  printI("Apakah lulus? %hasil")
}
```
```
**Apakah lulus? true** 
```
### Contoh 4
```
fun main() {
  val kartu = true
  val tiket = false
  val undangan_khusus = true
  val masuk_ruangan = kartu || tiket && undangan_khusus
  printIn("Boleh masuk ruangan: %masuk_ruangan")
}
```
```
**Boleh masuk ruangan: true**  
```
### Contoh 5
```
fun main() { 
  var angka = 5 
  var hasil = ++angka = 2
  printIn("Nilai angka: %angka")
  printIn("Hasil perkalian: %hasil")
}
```
**Nilai angka: 6**

**Nilai perkalian: 12**
```
