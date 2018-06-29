Berikut ini merupakan contoh organisasi file yang mungkin dapat dicontoh. Pengorganisasian file dilakukan untuk mengelompokan berdasarkan jenis atau fungsinya. Hal ini lebih mudah untuk melakukan maintenance terhadap kode, terlebih lagi jika kita sudah mempelajari teknik MVC (Model-View-Controller). Setiap modul supplement akan dijelaskan satu per satu.

### CRUD
Organisasi File Modul Supplement CRUD
```
crud
    ├── Constant.php
    ├── README.md
    ├── controller
    │   ├── deleteMhs.php
    │   ├── tambahMhs.php
    │   └── updateMhs.php
    ├── css
    │   └── customIndex.css
    ├── dbConnection.php
    ├── img
    │   └── logo_poltek.png
    ├── index.php
    ├── js
    ├── lib
    │   ├── bootstrap
    │   │   ├── css
    │   │   │   ├── bootstrap-grid.css
    │   │   │   ├── bootstrap-grid.css.map
    │   │   │   ├── bootstrap-grid.min.css
    │   │   │   ├── bootstrap-grid.min.css.map
    │   │   │   ├── bootstrap-reboot.css
    │   │   │   ├── bootstrap-reboot.css.map
    │   │   │   ├── bootstrap-reboot.min.css
    │   │   │   ├── bootstrap-reboot.min.css.map
    │   │   │   ├── bootstrap.css
    │   │   │   ├── bootstrap.css.map
    │   │   │   ├── bootstrap.min.css
    │   │   │   └── bootstrap.min.css.map
    │   │   └── js
    │   │       ├── bootstrap.bundle.js
    │   │       ├── bootstrap.bundle.js.map
    │   │       ├── bootstrap.bundle.min.js
    │   │       ├── bootstrap.bundle.min.js.map
    │   │       ├── bootstrap.js
    │   │       ├── bootstrap.js.map
    │   │       ├── bootstrap.min.js
    │   │       └── bootstrap.min.js.map
    │   └── jquery
    │       └── jquery-3.3.1.min.js
    ├── tambahMhsForm.php
    └── updateMhsForm.php
```
Penjelasan setiap file akan dibahas pada bagian selanjutnya