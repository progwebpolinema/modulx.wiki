Berikut ini merupakan contoh organisasi file yang mungkin dapat dicontoh. Pengorganisasian file dilakukan untuk mengelompokan berdasarkan jenis atau fungsinya. Hal ini lebih mudah untuk melakukan maintenance terhadap kode, terlebih lagi jika kita sudah mempelajari teknik MVC (Model-View-Controller). Setiap modul supplement akan dijelaskan satu per satu untuk bagian yang penting.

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
#### Constant.php
File Constant.php digunakan untuk menyimpan variabel konstan. Apa itu variabel konstan ? Variable konstan adalah variable yang nilainya tidak dapat dirubah meski telah di berikan nilai baru ([PHP Manual](http://php.net/manual/en/language.constants.php)). Mengapa kita menggunakan konstan ? Karena kita hanya perlu mendeklarsikan sekali sebuah variabel, dan dapat kita berulang-ulang. Cara ini lebih efektif untuk nilai-nilai yang kita tahu tidak akan berubah, seperti, URL database, dan username atau password database. Terdapat 2 cara untuk membuat variabel konstant, tapi dalam modul ini kita menggunakan fungsi ```define(key, value)```. Contoh
```php
<?php
// DB_URL merupakan nama variabel dan "localhost" merupakan isi atau value.
define("DB_URL", "localhost");
// Untuk memanggil variabel konstan tidak perlu menggunakan dollar sign ($)
echo DB_URL;
?>
```
#### dbConnection.php
File dbConnection.php digunakan untuk membuat koneksi ke database. Dalam modul ini kita menggunakan library mysqli untuk melakukan koneksi ke database. Perhatikan kode baris ke-4 file dbConnection.php dibawah ini.
```php
<?php
include 'Constant.php';
$con = mysqli_connect(DB_URL, DB_UNAME, DB_PASS, DB_NAME);
if(!$con) {
    die("Connection failed : " .mysqli_connect_error());
}
?>
```
Dengan penggunakan konstan, argumen dari ```mysqli_connect()``` dapat dituliskan dengan cara yang lebih "bersih" dah elegan.