---
date: 2026-12-27
tittle: "Kotlin Enum"
Group: "Kotlin"
sorts: 1
terms: "programming"
owner: Maritza Rafaliandra Yudhistira
description: "Membahas Enum Classes dalam Kotlin yang digunakan untuk membuat kumpulan pilihan yang sudah ditentukan sebelumnya." 
---

## General 
### A. Kotlin Enum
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

### B. Menggunakan Enum (Use an Enum)
Setelah Enum Class, kita dapat menggunakan nilai yang tersedia dengan menuliskan nama kelas Enum, tanda titik(.), kemudian nama Enum.
```
enum class Level {
  LOW, 
  MEDIUM, 
  HIGH
}
fun main() {
  val myLevel = Level.MEDIUM
  println(myLevel)
}
```
Hasil yang akan ditampilkan adalah **MEDIUM**. 

Keuntungan penggunaan Enum adalah dapat memeriksa nilai yang digunakan tersedia dan apabila salah ketik nama nilai maka akan memberikan pesan kesalahan. 

### C. Enum dan When 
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
  println(text)
}
```
Hasil yang keluar adalah **Level sedang** karena variabel myLevel menyimpan nilai MEDIUM, sedangkan perintah ``when`` memeriksa nilai yang tersimpan di dalamvariabel tersebut. Karena seluruh Enum sudah dimasukkan ke dalam ``when`` maka tidak diperlukan lagi ``else``. Namun, jika masih ada nilai Enum yang masih belum diperiksa dan tidak terdapat ``else``, maka Kotlin akan menampilkan error.

### D. Perulangan pada Enum (Loop Through an Enum)
Kotlin menyediakan ``entries`` untuk mengambil seluruh nilai yang ada pada Enum Class. Nilai tersebut ditampilkan satu persatu menggunakan perulangan ``for`` sehingga tidak perlu menulis setiap nilai Enum secara manual. 
```
enum class Level {
  LOW, 
  MEDIUM, 
  HIGH
}
fun main() {
  for (level inLevel.entries) {
    printin(level)
  }
}
```
Hasil yang dikeluarkan adalah **LOW, MEDIUM, HIGH** karena `Level.entries`` digunakan untuk mengambil seluruh nilai yang ada pada Enum Class Level. Perulangan akan terus berjalan sampai seluruh nilai Enum selesai ditampilkan.

### E. Properti Name dan Ordinal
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
  println(myLevel.name)
  println(myLevel.ordinal)
}
```
Hasil yang akan keluar adalah **HIGH** dan **2**. `myLevel.name` digunakan untuk mengambil nilai Enum, yaitu **HIGH** dan `myLevel.ordinal` digunakan untuk mengambil posisi nilai dalam daftar, karena **HIGH** berada di urutan kedua, maka angka 2 akan keluar.

### F. Enum dengan Properti
Selain menyimpan daftar nilai, Enum Class juga dapat memiliki properti tambahan seperti kelas biasa. Properti memungkinkan setiap nilai Enum memiliki informasi masing-masing, untuk menambahkannya dapat menggunakan tanda kurung setelah nama kelas Enum. 
```
enum class Color(val hex:String) {
  RED("#FF0000"),
  GREEN("#00FF00"),
  BLUE("#0000FF")
}
fun main() {
  val myColor = Color.GREEN
  println(myColor.hex)
}
```
Hasil yang akan keluar dari kode tersebut adalah **#00FF00** karena `val hex: String` merupakan properti yang digunakan untuk menyimpan kode sedangkan `myColor.hex` digunakan untuk mengambil kode warna yang dimiliki oleh nilai tersebut.

## Attribute
### A. Elemen Enum
| Elemen	| Fungsi |
| ------- | ------ |
| enum class	| Keyword untuk membuat kelas Enum |
| Level	| Nama kelas Enum yang dibuat |
| LOW, MEDIUM, HIGH	| Nilai-nilai yang tersedia dalam Enum |
| entries	| Mengambil seluruh nilai yang terdapat dalam Enum Class |
| name	| Mengambil nama nilai Enum dalam bentuk String |
| ordinal	| Mengambil posisi nilai Enum, dimulai dari 0 |

### B. Perintah dan Propert
| Perintah / Properti | Kegunaan |
| ------------------- | -------- |
| when	| Menentukan hasil berdasarkan nilai Enum |
| for |	Melakukan perulangan untuk membaca seluruh nilai Enum |
| println()	| Menampilkan hasil ke layar dan berpindah ke baris berikutnya |
| val	| Membuat variabel yang nilainya tidak dapat ditetapkan ulang |
| Constructor property	| Menambahkan properti pada Enum Class agar setiap nilai  memiliki informasi masing-masing |

## Example
### Contoh 1. Keanggotaan
```
enum class Keanggotaan {
  REGULER,
  PREMIUM, 
  VIP
}
fun main() {
  val anggota = Keanggotaan.PREMIUM
  println("Jenis anggota: $anggota")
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
  println(keterangan) 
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
    println(hari)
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
  println("Nama warna: ${lampu_lalulintas.name}")
  println("Urutan warna: ${lampu_lalulintas.ordinal}")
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
  println("Layanan: ${layanan.name}")
  println("Biaya pengiriman: Rp${layanan.biaya}")
}
```
***Layanan: EXPRESS**
**Biaya pengiriman: Rp30000**

## Security and Privacy 
Bagian Security and Privacy tidak disertakan karena pada halaman tidak tersedia.

## Techncal Summary
Bagian Technical Summary tidak disertakan karena pada halaman tidak tersedia.

## Spesifications
Bagian Specificarion tidak disertakan karena pada halaman tidak tersedia.

## Compatibility 
Bagian Compatibility tidak disertakan karena pada halaman tidak tersedia.

## Reference
W3Schools. (n.d.). _Kotlin Enum Classes_. Retrieved December 27, 2026, from https://www.w3schools.com/kotlin/kotlin_enums.php
