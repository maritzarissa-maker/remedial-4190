---
date: 2026-12-27
tittle: "PHP RegEx Functions"
Group: "PHP"
sorts: 1
terms: "programming"
owner: Maritza Rafaliandra Yudhistira
description: "Penjelesan mengenai fungsi Regular Expression dalam PHP."
---

## General 
PHP menyediakan berbagai fungsi Regular Expression (RegEx) yang digunakan untuk mencari, mencocokkan, mengganti, dan memisahkan pola tertentu di dalam teks. RegEx membantu proses pengolahan teks berdasarkan pola yang sudah ditentukan. Terdapat 5 fungsi yaitu `preg_match()`, `preg_match_all()`, `preg_replace()`, `preg_split()`, `preg_grep()`.

### A. PHP `preg_match()` Function
Digunakan untuk memeriksa apakah suatu pola ditemuka dalam teks. **1** jika pola ditemukan dan **0** jika pola tidak ditemukan. 
```
<?php
$str = "Visit W3Schools";
$pattern = "/w3schools/i";
echo preg_match($pattern, $str);
?>
```
Hasil yang keluar adalah **1** karena w3schools yang ingin dicari ditemukan dalam teks yang akan diperiksa.

### B. PHP `preg_match_all()` Function
Digunakan untuk menghitung jumlah kemunculan suatu pola dalam teks. 
```
<?php
$str = "The rain in SPAIN falls mainly on the plains.";
$pattern = "/ain/i";
echo preg_match_all($pattern, $str);
?>
```
Hasil yang dihasilkan adalah **4** karena pola kemunculan kata `ain` yang ingin dicari muncul 4 kali. 

### C. PHP `preg_replace()` Function
Digunakan untuk mengganti seluruh bagian teks yang cocok dengan pola tertentu menggunakan teks pengganti. 
```
<?php
$str = "Visit Microsoft!";
$pattern = "/microsoft/i";
echo preg_replace($pattern, "W3Schools", $str);
?>
```
Hasil yang muncul menjadi **Visit W3Schools!** karena kata Microsoft diganti menggunakan `preg_replace()`.

### D. PHP `preg_split()` Function
Digunakan untuk memisahkan teks menjadi beberapa bagian dalam bentuk array, pemisahan dilakukan berdasarkan pola yang ditemukan. 
```
<?php
$str = "This is a text";
$pattern = "/[\s:]/";
$components = preg_split($pattern, $str);
print_r($components);
?>
```
**Output**
```
Array
(
  [0] => This
  [1] => is
  [2] => a
  [3] => text
)
```
Teks dipisahkan berdasarkan spasi sehingga menghasilkan array.

### E. PHP `preg_grep()` Function
Digunakan untuk mencari elemen dalam sebuah array yang sesuai dengan pola tersebut. Fungsi ini menghasilkan array baru yang hanya berisi elemen yang cocok dengan pola pencarian. 
```
<?php
$input = [
    "Red",
    "Pink",
    "Green",
    "Blue",
    "Purple"
];

$result = preg_grep("/^p/i", $input);

print_r($result);
?>
```
**Output**
```
Array
(
  [1] => Pink
  [4] => Purple
)
```
Menampilkan Myanmar dan Malaysia karena keduanya diawali huruf M.

### F. Menggunakan PREG_GREP_INVERT
`preg_grep()` juga memiliki parameter ketiga, yaitu PREG_GREP_INVERT yang digunakan untuk membalik hasil pencarian. Antara lain array yang dihasilkan berisi elemen yang tidak cocok dengan pola.
```
<?php
$input = [
    "Red",
    "Pink",
    "Green",
    "Blue",
    "Purple"
];

$result = preg_grep("/^p/i", $input, PREG_GREP_INVERT);

print_r($result);
?>
```
**Output**
```
Array
(
  [0] => Red
  [2] => Green
  [3] => Blue
)
```
Hasilnya menampilkan warna yang tidak diawali dengan huruf P.

### G. Grouping
Teknik dalam Reguler Expression yang menggunakan tanda kurung () untuk mengelompokkan pola tertentu. Grouping memiliki 2 kegunaan:
1. Menggabungkan beberapa bagian pola agar dapat dikenai aturan tertentu secara bersamaa.
2. Mengambil bagian tertentu dari teks yang sesuai dengan pola pencarian.
```
<?php
$str = "Apples and bananas.";
$pattern = "/ba(na){2}/i";
echo preg_match($pattern, $str);
?>
```
Output yang keluar adalah **1** karena yang dicari adalah pola `ba(na){2}`, yaitu kata yang memiliki susunan `ba` diikuti oleh `na` sebanyak 2 kali yaitu banana.

## Attribute 
| Fungsi | Kegunaan |
| ------ | -------- |
| `preg_match()` | Memeriksa apakah pola ditemukan dalam teks. Jika menemukan maka akan menghasilkan **1**,sedangkan jika tidak ditemukan menghasilkan **0**. |
| `preg_match_all()` | Menghitung berapa kali pola tertentu muncul di teks |
| `preg_replace()` | Mengganti bagian teks yang sesuai dengan pola menggunakan teks baru |
| `preg_split()` | Memisahkan teks menjadi beberapa bagian dalam bentuk array berdasar pola tertentu |
| `preg_grep()` | Memilih elemen array yang sesuai dengan pola yang ditentukan |

## H. 5 Contoh
### Contoh 1. Memeriksa Nama
```
<?php
$username = "Jay2002";
$pattern = "/^[a-zA-Z0-9]+$/";
if (preg_match($pattern, $username)) {
    echo "Nama pengguna valid.";
} else {
    echo "Nama pengguna tidak valid.";
}
?>
```
Output yang dihasilkan adalah **Nama pengguna valid** karena nama pengguna yang berupa `Jay2002` hanya menggunakan huruf dan angka seperti karakter yang diperbolehkan `[a-zA-Z0-9]`.

### Contoh 2. Menghitung Jumlah Kata
```
<?php
$kalimat = "Saya membaca buku. 
Buku itu menarik dan buku tersebut cukup tebal.";
$pattern = "/buku/i";
$jumlah = preg_match_all($pattern, $kalimat);
echo "Kata buku muncul sebanyak " . $jumlah . " kali.";
?>
```
**Kata buku muncul sebanyak 3 kali**

### Contoh 3. Mengganti Kata 
```
<?php
$kalimat = "Saya suka jalan.";
$pattern = "/jalan/i";
$hasil = preg_replace($pattern, "tidur", $kalimat);
echo $hasil;
?>
```
**Saya suka tidur**

### Contoh 4. Memisahkan Data
```
<?php
$data = "Ersya, Viviana, George, Vijendra";
$pattern = "/,\s*/";
$hasil = preg_split($pattern, $data);
print_r($hasil);
?>
```
**Output**
```
Array
(
  [0] => Ersya
  [1] => Viviana
  [2] => George
  [3] => Vijendra
)
```

### Contoh 5. Memfilter Data Array
```
<?php
$mahasiswa = [
    "Kalila",
    "Viviana",
    "Ivy",
    "Keysa",
    "Harmoni",
    "Kayden"
];
$hasil = preg_grep("/^m/i", $mahasiswa);
print_r($hasil);
?>
```
**Output**
```
Array
(
  [0] => Kalila
  [3] => Keysa
  [5] => Kayden
)
```
## Security and Privacy 
Bagian Security and Privacy tidak disertakan karena pada halaman tidak tersedia.

## Techncal Summary
Bagian Technical Summary tidak disertakan karena pada halaman tidak tersedia.

## Spesifications
Bagian Specificarion tidak disertakan karena pada halaman tidak tersedia.

## Compatibility 
Bagian Compatibility tidak disertakan karena pada halaman tidak tersedia.

## Reference
W3Schools. (n.d.). PHP Regular Expression Functions. Retrieved December 28, 2026, from https://www.w3schools.com/php/php_regex_functions.asp
