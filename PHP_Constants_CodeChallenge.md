---
date: 2026-12-27
tittle: "PHP Constants Code Challenge"
Group: "PHP"
sorts: 1
terms: "programming"
owner: Maritza Rafaliandra Yudhistira
description: "Mmeberikan contoh code challenge"
---

## Code Challenge

### Permasalahan
Di dalam editor PHP, selesaikan tiga instruksi berikut:
1. Gunakan define() untuk membuat konstanta bernama GREETING dengan nilai Hello.
2. Gunakan keyword const untuk membuat konstanta bernama COLOR dengan nilai red.
3. Tampilkan kedua konstanta, masing-masing pada baris yang berbeda.
Agar menghasilkan
```
Hello
red
```

### Solusi
```
<?php
define("GREETING", "Hello");

const COLOR = "red";

echo GREETING . "\n";
echo COLOR . "\n"
?>
```

### Output
```
Hello
red
```
