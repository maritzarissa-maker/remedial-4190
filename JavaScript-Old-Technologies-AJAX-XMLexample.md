---
date: 2026-12-27
tittle: "JavaScript Old Technologies AJAX XML File"
Group: "JavaScript"
sorts: 321
terms: "programming"
owner: Maritza Rafaliandra Yudhistira
description: "Explanation of an AJAX XML File Example"
---

## General 
AJAX digunakan untuk melakukan komunikasi secara interaktif menggunakan file XML. Melalui AJAX halaman web dapat mengambil data dari file XML tanpa memuat ulang seluruh halaman dan kemudian dapat ditampilkan ke web.

Dokumentasi W3Schools memberi contoh pengambilan informasi koleksi CD dari file `cd_catalog.xml`. Saat tombol Get CD info ditekan, fungsi `loadDoc()` akan berjalan untuk meminta data XML tersebut ke server. Setelah responsnya diterima, data XML diolah menjadi tabel HTML lalu ditampilkan di halaman web.

### Fungsi `loadDoc()
Ketika menekan tombol **Get CD info** maka fungsi `loadDoc()` akan dijalankan. Fungsi `loadDoc()` memiliki tugas yaitu:
1. Membuat objek `XMLHttpRequest` digunakan untuk mengirim permintaan data ke server.
2. Menentukan fungsi yang akan dijalankan ketika respons dari server tersedia.
3. mengirim permintaan ke server untuk mengambil file XML.
```
function loadDoc() {
    const xhttp = new XMLHttpRequest();
    xhttp.onload = function() {
        myFunction(this);
    };
    xhttp.open("GET", "cd_catalog.xml");
    xhttp.send();
}
```
- `new XMLHttpRequest()` membuat objek melakukan komunikasi dengan server
- `xttp.onload` menentukan fungsi yang dijalankan ketika respon diterima
- `myFunction(this)` memanggil fungsi `myFunction()` dan mengirim objek `XMLHttpRequest` sebagai argumen
- `xhttp.open("GET", "cd_caralog.xml")` menentukan metode permintaan GET dan file XML yang diambil
- `xhttp.send()` mengirim permintaan ke server

### Fungsi `myFunction()`
Ketika respon server diterima, fungsi `myFunction()` akan dijalankan dan berfungsi mengambil data dari file XML, menyusun menjadi tabel HTML, lalu menampilkan di halaman web.
```
function myFunction(xml) {
    const xmlDoc = xml.responseXML;
    const x = xmlDoc.getElementsByTagName("CD");

    let table = "<tr><th>Artist</th><th>Title</th></tr>";

    for (let i = 0; i < x.length; i++) {
        table += "<tr><td>" +
        x[i].getElementsByTagName("ARTIST")[0].childNodes[0].nodeValue +
        "</td><td>" +
        x[i].getElementsByTagName("TITLE")[0].childNodes[0].nodeValue +
        "</td></tr>";
    }

    document.getElementById("demo").innerHTML = table;
}
```
- `xml.responseXML` mengambil respons server dalam dok XML
- `getElementsByTagName("CD")` mengambil elemen yang memiliki tag CD
- `let table` membuat tabel HTML dengan dua kolom Artist dan Title
- `for` untuk mengulang setiap CD yang ditemukan
- `getElementsByTagName("ARTIST")` mengambil nama artis dari tiap CD
- `getElementsByTagName("TITLE")` mengambil jduul CD
- `childNodes[0].nodeValue` mengambil nilai teks dari elemen XML
- `document.getElementById("demo").innerHTML = table` memasukkan tabel ke dalam elemen HTML dengan ID `demo`

## Attribute
| Komponen | Fungsi |
| -------- | ------ |
| XMLHttpRequest() | membuat objek untuk mengirim permintaan dan menerima respons dari server |
| onload | menentukan fungsi yang dijalankan ketika proses pemuatan respons selesai |
| "open(""GET"", ""cd_catalog.xml"")" | menentukan metode permintaan dan lokasi file XML yang ingin diambil |
| send() | mengirim permintaan ke server |
| responseXML | mengambil respons server dalam bentuk dokumen XML |
| getElementsByTagName() | mengambil elemen XML berdasarkan nama tag |
| childNodes[0]	| mengakses node anak pertama dari suatu elemen |
| nodeValue	| mengambil nilai teks dari node |
| document.getElementById()	| mengakses elemen HTML berdasarkan ID |
| innerHTML	| mengatur atau memasukkan konten HTML ke dalam suatu elemen |
| for | melakukan perulangan untuk membaca setiap data XML yang ditemukan |

## Example
### Contoh 1. Data Buku
**File XML**
```
<perpustakaan>
    <buku>
        <judul>Pesta Halloween</judul>
        <penulis>Agatha Christie</penulis>
    </buku>
    <buku>
        <judul>Kembali ke Batavia</judul>
        <penulis>Gigrey</penulis>
    </buku>
</perpustakaan>
```
**File HTML**
```
<!DOCTYPE html>
<html>
<body>

<h2>Daftar Buku</h2>
<button onclick="loadDoc()">Tampilkan Buku</button>

<table border="1" id="demo"></table>

<script>
function loadDoc() {
    const xhttp = new XMLHttpRequest();

    xhttp.onload = function() {
        const xmlDoc = this.responseXML;
        const data = xmlDoc.getElementsByTagName("buku");

        let tabel = "<tr><th>Judul</th><th>Penulis</th></tr>";

        for (let i = 0; i < data.length; i++) {
            tabel += "<tr><td>" +
            data[i].getElementsByTagName("judul")[0].childNodes[0].nodeValue +
            "</td><td>" +
            data[i].getElementsByTagName("penulis")[0].childNodes[0].nodeValue +
            "</td></tr>";
        }

        document.getElementById("demo").innerHTML = tabel;
    };
    
    xhttp.open("GET", "buku.xml");
    xhttp.send();
}
</script>

</body>
</html>
```
**Output**
| Judul | Penulis |
| ----- | ------- |
| Pesta Halloween | Agatha Christie |
| Kembali ke Batavia | Gigrey |

### Contoh 2. Data Mahasiswa
**File XML**
```
<mahasiswa>
    <data>
        <nama>Viviana</nama>
        <nim>2251570056</nim>
    </data>
    <data>
        <nama>Orion</nama>
        <nim>2251570241</nim>
    </data>
</mahasiswa>
```
**File HTML**
```
<!DOCTYPE html>
<html>
<body>

<h2>Data Mahasiswa</h2>
<button onclick="loadDoc()">Tampilkan Data</button>

<div id="demo"></div>

<script>
function loadDoc() {
    const xhttp = new XMLHttpRequest();

    xhttp.onload = function() {
        const xmlDoc = this.responseXML;
        const data = xmlDoc.getElementsByTagName("data");

        let hasil = "";

        for (let i = 0; i < data.length; i++) {
            let nama = data[i].getElementsByTagName("nama")[0].childNodes[0].nodeValue;
            let nim = data[i].getElementsByTagName("nim")[0].childNodes[0].nodeValue;

            hasil += "Nama: " + nama + "<br>";
            hasil += "NIM: " + nim + "<br><br>";
        }

        document.getElementById("demo").innerHTML = hasil;
    };

    xhttp.open("GET", "mahasiswa.xml");
    xhttp.send();
}
</script>

</body>
</html>
```
**Output**
```
Nama: Viviana
NIM: 2251570056

Nama: Orion
NIM: 2251570241
```

### Contoh 3. Data Film
**File XML**
```
<film>
    <data>
        <judul>Doomsday</judul>
        <genre>Action</genre>
    </data>
    <data>
        <judul>The Odyssey</judul>
        <genre>Adventure</genre>
    </data>
</film>
```
**File HTML**
```
<!DOCTYPE html>
<html>
<body>

<h2>Daftar Film</h2>
<button onclick="loadDoc()">Tampilkan Film</button>

<table border="1" id="demo"></table>

<script>
function loadDoc() {
    const xhttp = new XMLHttpRequest();

    xhttp.onload = function() {
        const xmlDoc = this.responseXML;
        const data = xmlDoc.getElementsByTagName("data");

        let tabel = "<tr><th>Judul</th><th>Genre</th></tr>";

        for (let i = 0; i < data.length; i++) {
            tabel += "<tr><td>" +
            data[i].getElementsByTagName("judul")[0].childNodes[0].nodeValue +
            "</td><td>" +
            data[i].getElementsByTagName("genre")[0].childNodes[0].nodeValue +
            "</td></tr>";
        }

        document.getElementById("demo").innerHTML = tabel;
    };

    xhttp.open("GET", "film.xml");
    xhttp.send();
}
</script>

</body>
</html>
```
**Output**
| Judul | Genre |
| ----- | ----- |
| Doomsday | Action | 
| The Odyssey | Adventure |

### Contoh 4. Data Karyawan
**File XML**
```
<karyawan>
    <data>
        <nama>Vijendra</nama>
        <jabatan>Manager</jabatan>
    </data>
    <data>
        <nama>Arqilla</nama>
        <jabatan>HR</jabatan>
    </data>
</karyawan>
```
**File HTML**
```
<!DOCTYPE html>
<html>
<body>

<h2>Data Karyawan</h2>
<button onclick="loadDoc()">Tampilkan Karyawan</button>

<div id="demo"></div>

<script>
function loadDoc() {
    const xhttp = new XMLHttpRequest();

    xhttp.onload = function() {
        const xmlDoc = this.responseXML;
        const data = xmlDoc.getElementsByTagName("data");

        let hasil = "";

        for (let i = 0; i < data.length; i++) {
            let nama = data[i].getElementsByTagName("nama")[0].childNodes[0].nodeValue;
            let jabatan = data[i].getElementsByTagName("jabatan")[0].childNodes[0].nodeValue;

            hasil += nama + " - " + jabatan + "<br>";
        }

        document.getElementById("demo").innerHTML = hasil;
    };

    xhttp.open("GET", "karyawan.xml");
    xhttp.send();
}
</script>

</body>
</html>
```
**Output**
```
Vijendra - Manager
Arqilla - HR
```

### Contoh 5. Data Produk
**File XML**
```
<produk>
    <data>
        <nama>Sosis kanzler</nama>
        <harga>8500</harga>
    </data>
    <data>
        <nama>Taro</nama>
        <harga>6000</harga>
    </data>
</produk>
```
**File HTML**
```
<!DOCTYPE html>
<html>
<body>

<h2>Daftar Produk</h2>
<button onclick="loadDoc()">Tampilkan Produk</button>

<table border="1" id="demo"></table>

<script>
function loadDoc() {
    const xhttp = new XMLHttpRequest();

    xhttp.onload = function() {
        const xmlDoc = this.responseXML;
        const data = xmlDoc.getElementsByTagName("data");

        let tabel = "<tr><th>Nama Produk</th><th>Harga</th></tr>";

        for (let i = 0; i < data.length; i++) {
            tabel += "<tr><td>" +
            data[i].getElementsByTagName("nama")[0].childNodes[0].nodeValue +
            "</td><td>Rp" +
            data[i].getElementsByTagName("harga")[0].childNodes[0].nodeValue +
            "</td></tr>";
        }

        document.getElementById("demo").innerHTML = tabel;
    };

    xhttp.open("GET", "produk.xml");
    xhttp.send();
}
</script>

</body>
</html>
```
**Output**
| Nama Produk | Harga |
| ----------- | ----- |
| Sosis Kenzler | 8500 |
| Taro | 6000 |

## Security and Privacy 
Bagian Security and Privacy tidak disertakan karena pada halaman tidak tersedia.

## Techncal Summary
Bagian Technical Summary tidak disertakan karena pada halaman tidak tersedia.

## Spesifications
Bagian Specification tidak disertakan karena pada halaman tidak tersedia.

## Compatibility 
Bagian Compatibility tidak disertakan karena pada halaman tidak tersedia. 

## Reference
W3Schools. (n.d.). _JavaScript AJAX XML file_. Retrieved December 27, 2026, from https://www.w3schools.com/js/js_ajax_xmlfile.asp
