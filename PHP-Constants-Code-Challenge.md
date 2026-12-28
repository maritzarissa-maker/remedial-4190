---
date: 2026-12-27
tittle: "PHP Constants Code Challenge"
Group: "PHP"
sorts: 18
terms: "programming"
owner: Maritza Rafaliandra Yudhistira
description: "Providing an Example of a PHP Constants Code Challenge"
---

## Code Challenge

### Permasalahan
Di dalam editor PHP, selesaikan tiga instruksi berikut:
1. Gunakan define() untuk membuat konstanta bernama GREETING dengan nilai Hello.
2. Gunakan keyword const untuk membuat konstanta bernama COLOR dengan nilai red.
3. Tampilkan kedua konstanta, masing-masing pada baris yang berbeda.
Agar menghasilkan
```
Hi!
ivory
```

### Solusi
```
<?php
define("GREETING", "Hi!");

const COLOR = "ivory";

echo GREETING . "\n";
echo COLOR . "\n"
?>
```

### Output
```
Hi!
ivory
```
