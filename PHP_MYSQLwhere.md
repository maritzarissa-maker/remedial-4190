---
title: "PHP  MYSQL where"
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

## A. Memilih dan Menyaring Data dari Database MySQL
`Where` pada SQL digunakan untuk menyaring data berdasarkan kondisi tertentu karena kita bisa mengambil data yang memenuhi kriteria yang ditentukan. 
```
SELECT id, firstname, lastname
FROM MyGuests
WHERE lastname = 'Gautama';
```
Perintah tersebut digunakan untuk mengambil `id`, `firstname`, dan `lastname` dari tabel `MyGuest`, tetapi hanya mengambil baris yang memiliki `lastname` berupa **Gautama**. 

## B. Memilih dan Menyaring data Menggunakan MySQLi
MySQLi merupakan salah satu cara PHP untuk berkomunikasi dengan database MySQL. MySQLi dapat menjalankan perintah SQl termasuk mengambil data `Where`. Terdapat 2 cara penggunaan MySQLi, yaitu:
### 1. MySQLi Object-Oriented
Object-Oriented dibuat menggunakan objek mysqli. 
```
<?php
$servername = "localhost";
$username = "username";
$password = "password";
$dbname = "myDB";

// Membuat koneksi
$conn = new mysqli($servername, $username, $password, $dbname);

// Memeriksa koneksi
if ($conn->connect_error) {
    die("Connection failed: " . $conn->connect_error);
}

// Membuat query SQL
$sql = "SELECT id, firstname, lastname
        FROM MyGuests
        WHERE lastname='Doe'";

// Menjalankan query
$result = $conn->query($sql);

// Memeriksa hasil query
if ($result->num_rows > 0) {

    // Menampilkan setiap baris data
    while($row = $result->fetch_assoc()) {
        echo "id: " . $row["id"] .
             " - Name: " . $row["firstname"] .
             " " . $row["lastname"] . "<br>";
    }

} else {
    echo "0 results";
}

// Menutup koneksi
$conn->close();
?>
```
### 2. MySQLi Procedural
Pada metode ini, fungsi MySQLi dapat digunakan secara langsung untuk menghubungkan database, menjalankan query, dan mengambil hasilnya.
```
<?php
$servername = "localhost";
$username = "username";
$password = "password";
$dbname = "myDB";

// Membuat koneksi
$conn = mysqli_connect($servername, $username, $password, $dbname);

// Memeriksa koneksi
if (!$conn) {
    die("Connection failed: " . mysqli_connect_error());
}

// Membuat query SQL
$sql = "SELECT id, firstname, lastname
        FROM MyGuests
        WHERE lastname='Doe'";

// Menjalankan query
$result = mysqli_query($conn, $sql);

// Memeriksa hasil query
if (mysqli_num_rows($result) > 0) {

    // Menampilkan setiap baris data
    while($row = mysqli_fetch_assoc($result)) {
        echo "id: " . $row["id"] .
             " - Name: " . $row["firstname"] .
             " " . $row["lastname"] . "<br>";
    }

} else {
    echo "0 results";
}

// Menutup koneksi
mysqli_close($conn);
?>
```
### Perbedaan Object-Oriented dan Procedural
| Object-oriented | Procedural |
| --------------- | ---------- |
| Menggunakan objek mysqli | Menggunakan fungsi mysqli_ |
| `new mysqli()` | `mysqli_connect()` |
| `$conn->query()` | `mysqli_query()` |
| `$result->num_rows` | `mysqli_num_rows()` |
| `$result->fetch_assoc()`| `mysqli_fetch_assoc()` |
| `$conn->close()` | `mysqli_close()` |

## C. Put Result in HTML Table
Data yang sudah diambil dari database tidak harus ditampilkan sebagai teks biasa, dapat juga disajikan dalam bentuk tabel HTML agar terstruktur dan mudah dibaca. 
```
<?php
$servername = "localhost";
$username = "username";
$password = "password";
$dbname = "myDB";

// Membuat koneksi
$conn = new mysqli($servername, $username, $password, $dbname);

// Memeriksa koneksi
if ($conn->connect_error) {
    die("Connection failed: " . $conn->connect_error);
}

// Membuat query
$sql = "SELECT id, firstname, lastname
        FROM MyGuests
        WHERE lastname='Doe'";

$result = $conn->query($sql);

// Memeriksa hasil query
if ($result->num_rows > 0) {

    echo "<table border='1'>
          <tr>
          <th>ID</th>
          <th>Name</th>
          </tr>";

    // Menampilkan data
    while($row = $result->fetch_assoc()) {
        echo "<tr>
              <td>" . $row["id"] . "</td>
              <td>" . $row["firstname"] . " " .
              $row["lastname"] . "</td>
              </tr>";
    }

    echo "</table>";

} else {
    echo "0 results";
}

// Menutup koneksi
$conn->close();
?>
```
`<table>` digunakan untuk membuat table, `<tr>`, digunakan untuk membuat garis tebal, `<th>`, diguanakan untuk membuat judul kolom, `<td>` digunakan untuk menampilkan isi data.

## D. Memilih dan Menyaring Data Menggunakan PDO
PDO atau PHP Data Object merupakan metode yang digunakan PHP untuk terhubung dan berkomunikasi dengan database. PDO menyediakan cara untuk membuat koleksi, menjalankan query SQL, dan mengambil hasil data.
```
<?php
$servername = "localhost";
$username = "username";
$password = "password";
$dbname = "myDB";

try {
    // Membuat koneksi
    $conn = new PDO(
        "mysql:host=$servername;dbname=$dbname",
        $username,
        $password
    );

    // Mengatur mode kesalahan PDO
    $conn->setAttribute(
        PDO::ATTR_ERRMODE,
        PDO::ERRMODE_EXCEPTION
    );

} catch(PDOException $e) {
    die("Could not connect. " . $e->getMessage());
}

try {
    // Membuat query
    $sql = "SELECT id, firstname, lastname
            FROM MyGuests
            WHERE lastname='Doe'";

    // Menjalankan query
    $result = $conn->query($sql);

    // Memeriksa hasil query
    if ($result->rowCount() > 0) {

        echo "<table border='1'>
              <tr>
              <th>ID</th>
              <th>Firstname</th>
              <th>Lastname</th>
              </tr>";

        // Menampilkan data
        while($row = $result->fetch()) {
            echo "<tr>";
            echo "<td>" . $row['id'] . "</td>";
            echo "<td>" . $row['firstname'] . "</td>";
            echo "<td>" . $row['lastname'] . "</td>";
            echo "</tr>";
        }

        echo "</table>";

        unset($result);

    } else {
        echo "No records found.";
    }

} catch(PDOException $e) {
    echo "Error: " . $e->getMessage();
}

// Menutup koneksi
$conn = null;
?>
```

## E. 5 Contoh 
**Database**
*SQL untuk tabel dan mengisi data:*
```
CREATE DATABASE perpustakaan;

USE perpustakaan;

CREATE TABLE buku (
    id INT AUTO_INCREMENT PRIMARY KEY,
    judul VARCHAR(100),
    penulis VARCHAR(100),
    kategori VARCHAR(50),
    tahun INT,
    stok INT
);

INSERT INTO buku (judul, penulis, kategori, tahun, stok)
VALUES
('Surat Untuk Jenaka', 'Gigrey', 'Fantasi', 2024, 5),
('Pesta Halloween', 'Agatha Christie', 'Misteri', 1969, 8),
('Hello, Cello', 'Nadia Ristivani', 'Novel', 2022, 3),
('Before May', 'KIL', 'Novel', 2022, 6),
('Kembali ke Batavia', 'Gigrey', 'Petualangan', 2025, 10);
```

### Contoh 1. Buku Berdasarkan Kategori
```
<?php
$conn = new mysqli("localhost", "root", "", "perpustakaan");

if ($conn->connect_error) {
    die("Koneksi gagal: " . $conn->connect_error);
}

$sql = "SELECT * FROM buku WHERE kategori='Novel'";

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
$conn = new mysqli("localhost", "root", "", "perpustakaan");

if ($conn->connect_error) {
    die("Koneksi gagal: " . $conn->connect_error);
}

$sql = "SELECT * FROM buku WHERE penulis='Gigrey'";

$result = $conn->query($sql);

if ($result->num_rows > 0) {
    while ($row = $result->fetch_assoc()) {
        echo "Judul: " . $row["judul"] . "<br>";
        echo "Penulis: " . $row["penulis"] . "<br><br>";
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

$sql = "SELECT * FROM buku WHERE tahun=2022";

$result = $conn->query($sql);

if ($result->num_rows > 0) {
    while ($row = $result->fetch_assoc()) {
        echo "Judul: " . $row["judul"] . "<br>";
        echo "Tahun Terbit: " . $row["tahun"] . "<br><br>";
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
Tahun Terbit: 2022

Judul: Before May
Tahun Terbit: 2022
```

### Contoh 4. Buku dengan Stok Lebih dari 5
```
<?php
$conn = new mysqli("localhost", "root", "", "perpustakaan");

if ($conn->connect_error) {
    die("Koneksi gagal: " . $conn->connect_error);
}

$sql = "SELECT * FROM buku WHERE stok > 5";

$result = $conn->query($sql);

if ($result->num_rows > 0) {
    while ($row = $result->fetch_assoc()) {
        echo "Judul: " . $row["judul"] . "<br>";
        echo "Stok: " . $row["stok"] . "<br><br>";
    }
} else {
    echo "Tidak ada buku dengan stok lebih dari 5.";
}

$conn->close();
?>
```
**Output**
```
Judul: Pesta Halloween
Stok: 8

Judul: Before May 
Stok: 6

Judul: Kembali ke Batavia
Stok: 10
```

### Contoh 5. Berdasarkan 2 Kondisi
```
<?php
$conn = new mysqli("localhost", "root", "", "perpustakaan");

if ($conn->connect_error) {
    die("Koneksi gagal: " . $conn->connect_error);
}

$sql = "SELECT * FROM buku
        WHERE kategori='Novel' AND stok > 3";

$result = $conn->query($sql);

if ($result->num_rows > 0) {
    while ($row = $result->fetch_assoc()) {
        echo "Judul: " . $row["judul"] . "<br>";
        echo "Kategori: " . $row["kategori"] . "<br>";
        echo "Stok: " . $row["stok"] . "<br><br>";
    }
} else {
    echo "Buku tidak ditemukan.";
}

$conn->close();
?>
```
**Output**
```
Judul: Before May
Kategori: Novel
Stok: 6
```
