---
date: 2026-12-27
tittle: "JavaScript Management Event"
Group: "JavaScript"
sorts: 1
terms: "programming"
owner: Maritza Rafaliandra Yudhistira
description: "Penjelesan mengenai cara mengelola kejadian atau events dalam JavaScript"
---

## General
Management Event adalah proses mengelola kejadian dalam JavaScript  yang mencakuo 3 hal utama **menambahkan, menghapus, dan mengendalikan**.

### A. Menambahkan Events (Adding Events)
Menambahkan menggunakan `addEventListener()` untuk HTML mendengar kejadian dan menjalankan fungsi.
```
<button id="btn">Click</button>
<p id="demo"></p>
<script>
const btn = document.getElementById("btn");
btn.addEventListener("click", myFunction);
function myFunction() {
  document.getElementById("demo").innerHTML = "Clicked!";
}
</script>
```
`getElementById()` digunakan untuk mengambil elemen HTML berdasar ID, `myFunction()` fungsi yang dijalankan ketika di klik, `innerHTML` untuk mengubah isi eleme HTML.

### B. Menghapus Event (Removing Events)
Menggunakan `removeEventListener()` yang digunakan untuk menghentikan elemen agar tidak menjalankan fungsi ketika suatu event terjadi. 
```
<button id="add">Add</button>
<button id="remove">Remove</button>
<button id="test">Test click</button>
<p id="demo"></p>
<script>
const test = document.getElementById("test");
const remove = document.getElementById("remove");
const add = document.getElementById("add");
function myFunction() {
  document.getElementById("demo").innerHTML += "Hello!";
}
add.addEventListener("click", function () {
  test.addEventListener("click", myFunction);
});
remove.addEventListener("click", function () {
  test.removeEventListener("click", myFunction);
});
</script>
```
Terdapat beberapa yang harus diperhatikan, programmer harus menggunakan fungsi bernama yang sama seperti fungsi yang digunakan saat menambahkan event listener.

### C. Memblokir Event (Blocking Event)
Menggunakan metode `preventDefault() untuk mencegah perilaku bawaan dari elemen HTML. 
```
<a href="https://www.w3schools.com" id="link">Go to W3Schools</a>
<p id="demo"></p>
<script>
const link = document.getElementById("link");
link.addEventListener("click", function (event) {
  event.preventDefault();
  document.getElementById("demo").innerHTML = "Link blocked!";
});
</script>
```
Tautan tetap dapat diklik tetapi tidak mengarahkan ke halaman tujuan.

## Attribute
| Komponen | Fungsi |
| -------- | ------ | 
| addEventListener()	| enambahkan event listener pada elemen HTML agar dapat merespons suatu kejadian |
| removeEventListener()	| menghapus event listener yang sebelumnya telah ditambahkan |
| preventDefault() | mencegah perilaku bawaan dari suatu event |
| getElementById() | mengambil elemen HTML berdasarkan nilai ID |
| innerHTML | mengubah atau memasukkan konten HTML ke dalam suatu elemen |
| function | mendefinisikan sekumpulan kode yang dapat dijalankan ketika dipanggil |
| event	| parameter yang memberikan informasi mengenai event yang sedang terjadi |
| click	| jenis event yang terjadi ketika pengguna mengeklik suatu elemen |

## Example
### Contoh 1. Tampilan ketika Tombol diklik
```
<button id="tombol">Klik Saya</button>
<p id="hasil"></p>
<script>
const tombol = document.getElementById("tombol");
tombol.addEventListener("click", function() {
  document.getElementById("hasil").innerHTML = "Selamat datang!";
});
</script>
```
*Sebelum di klik* => **Klik saya**
*Setelah di klik* => **Klik saya**
                     **Selamat datang!**

### Contoh 2. Menghapus Event klik
```
<button id="aktif">Aktifkan</button>
<button id="nonaktif">Nonaktifkan</button>
<button id="pesan">Tampilkan Pesan</button>
<p id="hasil"></p>
<script>
const pesan = document.getElementById("pesan");
function tampilkan() {
  document.getElementById("hasil").innerHTML += "Halo! ";
}
document.getElementById("aktif").addEventListener("click", function() {
  pesan.addEventListener("click", tampilkan);
});
document.getElementById("nonaktif").addEventListener("click", function() {
  pesan.removeEventListener("click", tampilkan);
});
</script>
```
Saat memencet Aktifkan maka akan muncul **Halo!**, sedangkan saat memencet Nonaktif maka tidak ada perubahan atau tidak akan muncul apapun. 

### Contoh 3. Mencegah Tautan Ke Halaman lain
```
<a href="https://www.google.com" id="tautan">Buka Google</a>
<p id="hasil"></p>
<script>
const tautan = document.getElementById("tautan");
tautan.addEventListener("click", function(event) {
  event.preventDefault();
  document.getElementById("hasil").innerHTML = "Tautan berhasil diblokir!";
});
</script>
```
**Buka Google**
**Tautan berhasil diblokir!**

### Contoh 4. Mengubah Warna Tulisan
```
<p id="teks">Try Out</p>
<script>
const teks = document.getElementById("teks");
teks.addEventListener("click", function() {
  teks.style.color = "blue";
});
</script>
```
Tulisan **Try Out** yang sebelumnya berwarna hitam akan berubah menjadi biru setelah di klik.

### Contoh 5. Peringatan ketika diklik
```
<button id="simpan">Simpan Data</button>
<script>
const simpan = document.getElementById("simpan");
simpan.addEventListener("click", function() {
  alert("Data berhasil disimpan!");
});
</script>
```
Muncul **Data berhasil disimpan** ketika tombol di klik. 

## Security and Privacy 
Bagian Security and Privacy tidak disertakan karena pada halaman tidak tersedia.

## Techncal Summary
Bagian Technical Summary tidak disertakan karena pada halaman tidak tersedia.

## Spesifications
Bagian Specificarion tidak disertakan karena pada halaman tidak tersedia.

## Compatibility 
Bagian Compatibility tidak disertakan karena pada halaman tidak tersedia.

## Reference
W3Schools. (n.d.). _JavaScript Event Management_. Retrieved December 27, 2026, from https://www.w3schools.com/js/js_events_management.asp
