---
title: "Kotlin Enum"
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

## A. Kotlin Enum
Enum merupakan singkatan dari *Enumeration* yang berarti daftar yang sudah ditentukan. Enum Class digunakan untuk membuat daftar nilai yang pilihannya sudah ditetapkan sedari awal, artinya hanya bisa diisi dengan nilai yang sudah tersedia.

Contohnya seperti sebuah tingkat kesulitan:
- LOW (rendah)
- MEDIUM (sedang)
- HIGH (tinggi)
```
enum class Level {
  LOW, 
  MEDIUM, 
  HIGH
}
```
- *enum class* digunakan untuk mmebuat daftar nilai Enum
- *Level* merupakan nama kelompok Enum
- *LOW, MEDIUM, HIGH* merupakan daftar nilai
- Penulisan nilai Enum biasanya menggunakan kapital agar mudah dibedakan dengan variabel lain.

## B. Menggunakan Enum (Use an Enum)
Setelah Enum Class, kita dapat menggunakan nilai yang tersedia dengan menuliskan nama kelas Enum, tanda titik(.), kemudian nama Enum.
```
enum class Level {
  LOW, 
  MEDIUM, 
  HIGH
}
fun main() {
  val myLevel = Level.MEDIUM
  printIn(myLevel)
}
```
Hasil yang akan ditampilkan adalah **MEDIUM**. 

Keuntungan penggunaan Enum adalah dapat memeriksa nilai yang digunakan tersedia dan apabila salah ketik nama nilai maka akan memberikan pesan kesalahan. 

## C. Enum dan When 
Enum sering digunakan bersamaan dengan perintah ``when``. Perintah tersebut digunakan untuyk menentukan hasil berdasarkan nilai yang dimiliki suatu variabel. Ketika menggunakan Enum dan ``when``, maka Kotlin akan mengenali seluruh pilihan nilai, dan jika semua nilai Enum sudah diperiksa, maka tidak perlu lagi menggunakan ``else``.
```
enum class Level {
  LOW, 
  MEDIUM, 
  HIGH
}
fun main() {
  val myLevel = Level.MEDIUM
  val text = when (myLevel) {
    Level.LOW -> "Level rendah"
    Level.MEDIUM -> "Level sedang"
    Level.HIGH -> "Level tinggi"
  }
  printIn(text)
}
```
Hasil yang keluar adalah **Level sedang** karena variabel myLevel menyimpan nilai MEDIUM, sedangkan perintah ``when`` memeriksa nilai yang tersimpan di dalamvariabel tersebut. Karena seluruh Enum sudah dimasukkan ke dalam ``when`` maka tidak diperlukan lagi ``else``. Namun, jika masih ada nilai Enum yang masih belum diperiksa dan tidak terdapat ``else``, maka Kotlin akan menampilkan error.

## D. Perulangan pada Enum (Loop Through an Enum)
Kotlin menyediakan ``entries`` untuk mengambil seluruh nilai yang ada pada Enum Class. Nilai tersebut ditampilkan satu persatu menggunakan perulangan ``for`` sehingga tidak perlu menulis setiap nilai Enum secara manual. 
```
enum class Level {
  LOW, 
  MEDIUM, 
  HIGH
}
fun main() {
  for (level inLevel.entries) {
    printIn(level)
  }
}
```
Hasil yang dikeluarkan adalah **LOW, MEDIUM, HIGH** karena `Level.entries`` digunakan untuk mengambil seluruh nilai yang ada pada Enum Class Level. Perulangan akan terus berjalan sampai seluruh nilai Enum selesai ditampilkan.

## E. Properti Name dan Ordinal
Pada setiap nilai yang ada dalam Enum memiliki 2 properti bawaan, yaitu `name` dan `ordinal`. Kedua ini dapat digunakan untuk mendapatkan informasi mengenai nilai Enum. 
Properti | Fungsi |
---------| ------ |
`name` | Mengambil nama nilai Enum dalam bentuk String |
`ordinal` | Mengambil urutan nilai Enum, dimulai dari 0 |

```
enum class Level {
  LOW, 
  MEDIUM, 
  HIGH
}
fun main() {
  val myLevel =Level.HIGH
  printIn(myLevel.name)
  printIn(myLevel.ordinal)
}
```
Hasil yang akan keluar adalah **HIGH** dan **2**. `myLevel.name` digunakan untuk mengambil nilai Enum, yaitu **HIGH** dan `myLevel.ordinal` digunakan untuk mengambil posisi nilai dalam daftar, karena **HIGH** berada di urutan kedua, maka angka 2 akan keluar.

## F. Enum dengan Properti
Selain menyimpan daftar nilai, Enum Class juga dapat memiliki properti tambahan seperti kelas biasa. Properti memungkinkan setiap nilai Enum memiliki informasi masing-masing, untuk menambahkannya dapat menggunakan tanda kurung setelah nama kelas Enum. 
```
enum class Color(val hex:String) {
  RED("#FF0000"),
  GREEN("#00FF00"),
  BLUE("#0000FF")
}
fun main() {
  val myColor = Color.GREEN
  printIn(myColor.hex)
}
```
Hasil yang akan keluar dari kode tersebut adalah **#00FF00** karena `val hex: String` merupakan properti yang digunakan untuk menyimpan kode sedangkan `myColor.hex` digunakan untuk mengambil kode warna yang dimiliki oleh nilai tersebut.

## G. 5 Contoh Penerapan
### Contoh 1. Keanggotaan
```
enum class Keanggotaan {
  REGULER,
  PREMIUM, 
  VIP
}
fun main() {
  val anggota = Keanggotaan.PREMIUM
  printIn("Jenis anggota: $anggota")
}
```
**Jenis anggota: PREMIUM** 

### Contoh 2. Status pesanan
```
enum class Status {
  DIPROSES,
  DIKIRIM, 
  SELESAI
}
fun main() {
  val pesanan = Status.DIPROSES
  vak keterangan = when (pesanan) {
      Status.DIPROSES -> "Pesanan sedang diproses"
      Status.DIKIRIM -> "Pesanan sedang dikirim"
      Status.SELESAI -> "Pesanan telah tiba"
  }
  printIn(keterangan) 
}
```
**Pesanan sedang diproses**

### Contoh 3. Nama hari
```
enum class Hari {
  SENIN, 
  SELASA, 
  RABU,
  KAMIS,
  JUMAT,
  SABTU, 
  MINGGU
}
fun main() {
  for (hari in Hari.entries) {
    printIn(hari)
  }
}
```
**SENIN**
**SELASA**
**RABU**
**KAMIS**
**JUMAT**
**SABTU**
**MINGGU**

### Contoh 4. Nama dan urutan warna
```
enum class Warna {
  MERAH, 
  KUNING, 
  HIJAU
}
fun main() {
  val lampu_lalulintas = Warna.HIJAU
  printIn("Nama warna: ${lampu_lalulintas.name}")
  printIn("Urutan warna: ${lampu_lalulintas.ordinal}")
}
```
**Nama warna: HIJAU**
**Urutan warna: 3**

### Contoh 5. Biaya pengiriman
```
enum class Pengiriman(val biaya: Int) {
  REGULER(10000),
  EXPRESS(20000), 
  SAME_DAY(30000)
}
fun main() {
  val layanan = Pengiriman.SAME_DAY
  printIn("Layanan: ${layanan.name}")
  printIn("Biaya pengiriman: Rp${layanan.biaya}")
}
```
***Layanan: EXPRESS**
**Biaya pengiriman: Rp30000**

