---
date: 2026-12-27
tittle: "PHP MYSQL Database MYSQL Where"
Group: "PHP"
sorts: 125
terms: "programming"
owner: Maritza Rafaliandra Yudhistira
description: "Explanation of Using SQL Clauses in PHP"
---

## General
`Where` pada SQL digunakan untuk menyaring data berdasarkan kondisi tertentu karena kita bisa mengambil data yang memenuhi kriteria yang ditentukan. 
```
SELECT id, firstname, lastname
FROM MyGuests
WHERE lastname = 'Gautama';
```
Perintah tersebut digunakan untuk mengambil `id`, `firstname`, dan `lastname` dari tabel `MyGuest`, tetapi hanya mengambil baris yang memiliki `lastname` berupa **Gautama**. 

## Attribute
### A. MySQLi Object-Oriented
Object-Oriented dibuat menggunakan objek mysqli untuk menghubungkan PHP dengan database MySQL.
| Fungsi atau metode | Kegunaan |
| ------------------ | -------- |
| new mysqli()	| Membuat koneksi ke database MySQL |
| $conn->connect_error	| Memeriksa apakah terjadi kesalahan koneksi |
| $conn->query($sql)	| Menjalankan perintah SQL |
| $result->num_rows	| Memeriksa jumlah baris hasil query |
| $result->fetch_assoc()	| Mengambil hasil query dalam bentuk array asosiatif |
| $conn->close()	| Menutup koneksi database |

### B. MySQLi Procedural
Pada metode ini, fungsi MySQLi dapat digunakan secara langsung untuk menghubungkan database, menjalankan query, dan mengambil hasilnya.
| Fungsi |	Kegunaan |
| ------ | --------- |
| mysqli_connect()	| Membuat koneksi ke database MySQL |
| mysqli_connect_error()	| Menampilkan informasi kesalahan koneksi |
| mysqli_query()	| Menjalankan perintah SQL |
| mysqli_num_rows()	| Memeriksa jumlah baris hasil query |
| mysqli_fetch_assoc()	| Mengambil hasil query dalam bentuk array asosiatif |
| mysqli_close()	| Menutup koneksi database |

### C. Perbedaan Object-Oriented dan Procedural
| Object-oriented | Procedural |
| --------------- | ---------- |
| Menggunakan objek mysqli | Menggunakan fungsi mysqli_ |
| `new mysqli()` | `mysqli_connect()` |
| `$conn->query()` | `mysqli_query()` |
| `$result->num_rows` | `mysqli_num_rows()` |
| `$result->fetch_assoc()`| `mysqli_fetch_assoc()` |
| `$conn->close()` | `mysqli_close()` |

### D. Put Result in HTML Table
Data yang sudah diambil dari database tidak harus ditampilkan sebagai teks biasa, dapat juga disajikan dalam bentuk tabel HTML agar terstruktur dan mudah dibaca. 
| Tag HTML	| Kegunaan |
| --------- | -------- |
| <table>	| Membuat tabel |
| <tr>	| Membuat baris tabel |
| <th>	| Membuat sel judul kolom |
| <td>	| Membuat sel yang berisi data |

### E. Memilih dan Menyaring Data Menggunakan PDO
PDO atau PHP Data Object merupakan metode yang digunakan PHP untuk terhubung dan berkomunikasi dengan database. PDO menyediakan cara untuk membuat koneksi, menjalankan query SQL, dan mengambil hasil data.
| Fungsi atau metode | Kegunaan |
| ------------------ | -------- |
| new PDO()	| Membuat koneksi ke database |
| setAttribute()	| Mengatur atribut koneksi PDO |
| PDO::ATTR_ERRMODE	| Menentukan pengaturan pelaporan kesalahan |
| PDO::ERRMODE_EXCEPTION	| Mengatur agar kesalahan ditangani melalui exception |
| $conn->query()	| Menjalankan perintah SQL |
| $result->rowCount()	| Memeriksa jumlah baris hasil query |
| $result->fetch()	| Mengambil baris hasil query |

## Example
### Contoh 1. Buku Berdasarkan Kategori
```
<?php
$conn = new mysqli("localhost", "root", "", "perpustakaan");

if ($conn->connect_error) {
    die("Koneksi gagal: " . $conn->connect_error);
}

$sql = "SELECT * FROM buku
        WHERE kategori='Novel'";

$result = $conn->query($sql);

if ($result->num_rows > 0) {
    while ($row = $result->fetch_assoc()) {
        echo "Judul: " . $row["judul"] . "<br>";
        echo "Penulis: " . $row["penulis"] . "<br>";
        echo "Kategori: " . $row["kategori"] . "<br><br>";
    }
} else {
    echo "Buku tidak ditemukan.";
}

$conn->close();
?>
```
**Output**
```
Judul: Hello, Cello
Penulis: Nadia Ristivani
Kategori: Novel

Judul: Before May
Penulis: KIL
Kategori: Novel
```

### Contoh 2. Berdasarkan Nama Penulis
```
<?php
$conn = mysqli_connect("localhost", "root", "", "perpustakaan");

if (!$conn) {
    die("Koneksi gagal: " . mysqli_connect_error());
}

$sql = "SELECT * FROM buku
        WHERE penulis='Gigrey'";

$result = mysqli_query($conn, $sql);

if (mysqli_num_rows($result) > 0) {
    while ($row = mysqli_fetch_assoc($result)) {
        echo "Judul: " . $row["judul"] . "<br>";
        echo "Penulis: " . $row["penulis"] . "<br><br>";
    }
} else {
    echo "Buku tidak ditemukan.";
}

mysqli_close($conn);
?>
```
**Output**
```
Judul: Surat untuk Jenaka
Penulis: Gigrey

Judul: Kembali ke Batavia
Penulis: Gigrey
```

### Contoh 3. Berdasarkan Tahun Terbit
```
<?php
$conn = new mysqli("localhost", "root", "", "perpustakaan");

if ($conn->connect_error) {
    die("Koneksi gagal: " . $conn->connect_error);
}

$sql = "SELECT * FROM buku
        WHERE tahun=2022";

$result = $conn->query($sql);

if ($result->num_rows > 0) {
    echo "<table border='1'>";
    echo "<tr><th>Judul</th><th>Tahun</th></tr>";

    while ($row = $result->fetch_assoc()) {
        echo "<tr>";
        echo "<td>" . $row["judul"] . "</td>";
        echo "<td>" . $row["tahun"] . "</td>";
        echo "</tr>";
    }

    echo "</table>";
} else {
    echo "Buku tidak ditemukan.";
}

$conn->close();
?>
```
**Output**
```
Judul: Hello, Cello
Tahun Terbit: 2022

Judul: Before May
Tahun Terbit: 2022
```

### Contoh 4. Buku dengan Stok Lebih dari 5
```
<?php
$servername = "localhost";
$username = "root";
$password = "";
$dbname = "perpustakaan";

try {
    $conn = new PDO(
        "mysql:host=$servername;dbname=$dbname",
        $username,
        $password
    );

    $conn->setAttribute(
        PDO::ATTR_ERRMODE,
        PDO::ERRMODE_EXCEPTION
    );

    $sql = "SELECT * FROM buku
            WHERE judul='Hello, Cello'";

    $result = $conn->query($sql);

    if ($result->rowCount() > 0) {
        while ($row = $result->fetch()) {
            echo "Judul: " . $row["judul"] . "<br>";
            echo "Penulis: " . $row["penulis"] . "<br>";
            echo "Tahun: " . $row["tahun"] . "<br>";
        }
    } else {
        echo "Buku tidak ditemukan.";
    }

} catch (PDOException $e) {
    echo "Error: " . $e->getMessage();
}

$conn = null;
?>
```
**Output**
```
Judul: Hello, Cello
Penulis: Nadia Ristivani
Tahun: 2022
```

### Contoh 5. Berdasarkan Jumlah Stok
```
<?php
$conn = new mysqli("localhost", "root", "", "perpustakaan");

if ($conn->connect_error) {
    die("Koneksi gagal: " . $conn->connect_error);
}

$sql = "SELECT * FROM buku
        WHERE stok=5";

$result = $conn->query($sql);

if ($result->num_rows > 0) {
    while ($row = $result->fetch_assoc()) {
        echo "Judul: " . $row["judul"] . "<br>";
        echo "Stok: " . $row["stok"] . "<br>";
    }
} else {
    echo "Buku tidak ditemukan.";
}

$conn->close();
?>
```
**Output**
```
Judul: Surat untuk Jenaka
Stok: 5
```

## Security and Privacy 
Bagian Security and Privacy tidak disertakan karena pada halaman tidak tersedia.

## Techncal Summary
Bagian Technical Summary tidak disertakan karena pada halaman tidak tersedia.

## Spesifications
Bagian Specification tidak disertakan karena pada halaman tidak tersedia.

## Compatibility 
Bagian Compatibility tidak disertakan karena pada halaman tidak tersedia.

## Reference
W3Schools. (n.d.). PHP MySQL The WHERE Clause. Retrieved December 28, 2026, from https://www.w3schools.com/php/php_mysql_select_where.asp
