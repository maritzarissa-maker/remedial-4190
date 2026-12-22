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
Hasil yang dikeluarkan adalah LOW, MEDIUM, HIGH karena `Level.entries`` digunakan untuk mengambil seluruh nilai yang ada pada Enum Class Level. Perulangan akan terus berjalan sampai seluruh nilai Enum selesai ditampilkan.

