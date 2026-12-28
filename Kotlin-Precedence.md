---
date: 2026-12-27
tittle: "Kotln Operator Precedence"
Group: "Kotln"
sorts: 32
terms: "programming"
owner: Maritza Rafaliandra Yudhistira
description: "A Discussion of Operator Precedence in Kotlin for Determining the Order of Operations"
---

## General
### A. Kotlin Operator Precedence 
Operator Precendence atau bisa diartikan sebagai prioritas operator adalah aturan yang menentukan urutan pengerjaan operator dalam sebuah perhitungan. Jika dalam satu baris terdapat beberapa operator, Kotlin akan menentukan operator mana yang harus dikerjakan duluan. Contohnya terdapat dalam Matematika.
 ```
 val result = 2 + 3 * 4
 println(result)
 ```
 Hasilnya adalah **14** karena perkalian dan pembagian dikerjakan lebih dulu, lalu mengerjakan penjumlahan dan pengurangan.

### B. Parentheses Come First (Tanda Kurung lebih dulu)
Tanda kurung () digunakan untuk menentukan urutan pengerjaan operasi yang akan dihitung lebih dulu. Dengantanda kurung, program akan tau bagian mana dahulu yang harus dikerjakan, meskipun memiliki prioritas lebih rendah.
```
val result = (2 + 3) * 4
println(result)
```
Hasilnya adalah **20** karena **(2 + 3)** dikerjakan lebih dahulu lalu hasilnya baru dikali dengan **4**.

### C. Order of Operations (urutan prioritas operator)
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

### D. AND (&&) Before OR (||)
AND (&&) memiliki prioritas lebih tinggi dibanding OR (||). Jika kedua operator tersebut digunakan dalam satu baris, AND (&&) akan dioperasikan lebih dulu. 

## Attribute
| Jenis Operator | Operator | Fungsi |
|----------------|----------|--------|
| Tanda kurung | ( ) | Menentukan operasi yang harus dikerjakan terlebih dahulu. |
| Increment | ++ | Menambah nilai sebanyak 1. |
| Decrement | -- | Mengurangi nilai sebanyak 1. |
| Logical NOT | ! | Membalikkan nilai logika true menjadi false, atau sebaliknya. |
| Perkalian | * | Mengalikan dua nilai. |
| Pembagian | / | Membagi suatu nilai dengan nilai lainnya. |
| Modulus | % | Menghasilkan sisa pembagian. |
| Penjumlahan | + | Menjumlahkan dua nilai. |
| Pengurangan | - | Mengurangi suatu nilai dengan nilai lainnya. |
| Perbandingan | <, >, <=, >= | Membandingkan dua nilai. |
| Kesetaraan | ==, != | Memeriksa apakah dua nilai sama atau berbeda. |
| Logical AND | && | Menghasilkan true jika kedua kondisi bernilai benar. |
| Logical OR | || | Menghasilkan true jika setidaknya satu kondisi bernilai benar. |
| Penugasan | =, +=, -=, *=, /= | Memberikan atau memperbarui nilai variabel. |

## Example
### Contoh 1
```
fun main () {
  val a = 10
  val b = 5
  val c = 2 
  val hasil = a + b * c
  println("Hasil perhitungan: $hasil")
}
```
 **Hasil: 20** 

### Contoh 2
```
fun main () {
  val harga_barang = 10000
  val jumlah_barang = 3
  val diskon = 5000
  val total = (harga_barang * jumlah_barang) - diskon
  println("Total pembayaran: $total")
}
```
**Total pembayaran; 25000**

### Contoh 3
```
fun main () {
  val nilai_pertama = 75
  val nilai_kedua = 15 
  val batasNilai = 80 
  val hasil = nilai_pertama + nilai_kedua >= batasNilai
  println("Apakah lulus? $hasil")
}
```
**Apakah lulus? true** 

### Contoh 4
```
fun main() {
  val kartu = true
  val tiket = false
  val undangan_khusus = true
  val masuk_ruangan = kartu || tiket && undangan_khusus
  println("Boleh masuk ruangan: $masukRuangan")
}
```
**Boleh masuk ruangan: true**  

### Contoh 5
```
fun main() { 
  var angka = 5 
  var hasil = ++angka * 2
  println("Nilai angka: $angka")
  println("Hasil perkalian: $hasil")
}
```
**Nilai angka: 6**

**Nilai perkalian: 12**

## Security and Privacy 
Bagian Security and Privacy tidak disertakan karena pada halaman tidak tersedia.

## Techncal Summary
Bagian Technical Summary tidak disertakan karena pada halaman tidak tersedia.

## Spesifications
Bagian Specification tidak disertakan karena pada halaman tidak tersedia.

## Compatibility 
Bagian Compatibility tidak disertakan karena pada halaman tidak tersedia.

## Reference
W3Schools. (n.d.). Kotlin Operator Precedence. Retrieved December 27, 2026, from https://www.w3schools.com/kotlin/kotlin_operators_precedence.php
