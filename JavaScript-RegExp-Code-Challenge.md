---
date: 2026-12-28
tittle: "JavaScript RegExp Code Challenge"
Group: "JavaScript"
sorts: 136
terms: "programming"
owner: Maritza Rafaliandra Yudhistira
description: "Explanation of HTML Basics and Writing Examples"
---

## Code Challenge

### Permasalahan
Kerjakan empat langkah berikut di dalam elemen <script>:
1. Buat pola bernama phone untuk mencocokkan nomor telepon berformat 3 digit, tanda strip (-), lalu 4 digit, dengan flag g (global).
2. Ambil semua nomor telepon memakai match(), lalu simpan ke variabel numbers.
3. Periksa dengan test() apakah text diawali kata "call", tanpa membedakan huruf besar dan kecil. Simpan hasilnya di startsWithCall.
4. Ganti setiap angka dalam teks dengan "#" memakai replace(), lalu simpan hasilnya ke variabel hidden.

### Solusi Kode
```
<!DOCTYPE html>
<html>
<body>

<h2>Find the Phone Numbers</h2>
<p id="demo"></p>

<script>
const text = "Call 666-2227 or 666-2022 today.";

const phone = /\d{3}-\d{4}/g;
  
const numbers = text.match(phone);

const startsWithCall = /^call/i.test(text);

const hidden = text.replace(/\d/g, "#");

document.getElementById("demo").innerHTML =
    numbers + "<br>" +
    startsWithCall + "<br>" +
    hidden;

</script>

</body>
</html>
```

### Output
```
666-2227, 666-2022
true
Call ###-#### or ###-#### today.
```

## Reference
W3Schools. (n.d.). JavaScript RegExp challenges. Retrieved December 28, 2026, from https://www.w3schools.com/js/js_challenges_regexp.asp
