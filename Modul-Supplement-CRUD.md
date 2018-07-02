Berikut ini merupakan contoh organisasi file yang dapat dicontoh. Pengorganisasian file dilakukan untuk mengelompokan berdasarkan jenis atau fungsinya. Hal ini dapat memudahkan proses maintenance terhadap kode, terlebih lagi jika kita sudah mempelajari teknik MVC (Model-View-Controller). Pada bagian ini akan dijelaskan satu per satu untuk bagian yang penting.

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

***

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

***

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

***

#### index.php
File ```index.php``` merupakan halaman utama dalam modul ini. File ini akan menampilkan tabel data mahasiswa yang didapatkan dari database. Perhatikan baris ke-2
```php
include 'dbConnection.php';
```
Pada baris ke-2 terdapat perintah ```include``` yang dalam PHP berfungsi untuk memasukkan satu file kedalam file yang lain. Sehingga dalam kasus file ```index.php``` terdapat juga kode dari file ```dbConnection.php``` dan kita dapat memanfaatkan fungsi atupun variabel dari ```dbConnection.php```.

Selanjutnya, perhatikan baris ke-53 sampai ke-86. Kode tersebut digunakan untuk menampilkan data dari database dengan metode query ***SELECT***. Penulisan query select dilakukan pada baris ke-54. Pada baris tersebut terdapat keyword ```DB_TABLE_MHS```. Keyword ```DB_TABLE_MHS``` merupakan variabel konstan yang telah dideklarasikan pada file ```Constant.php```. Pertanyaan yang mungkin muncul adalah, "mengapa Constant.php tidak di-include-an kedalam file ```index.php``` ? Jawabannya adalah, file ```Constant.php``` sudah ter-include kedalam file ```dbConnection.php``` (perhatikan file ```dbConnection.php```), sehingga kita tidak perlu lagi meng-include-kan file ```Constant.php```
```php
<?php
$query = "SELECT * FROM ". DB_TABLE_MHS;
$result = mysqli_query($con, $query); // digunakan untuk melakukan query

// mysqli_num_rows($result) > 0 digunakan untuk melakukan
// pengecekan jumlah records hasil query lebih dari 0,
// atau dengan kata lain, ada data didalam tabel database
if(mysqli_num_rows($result) > 0){
    // mysqli_fetch_assoc($result) digunakan untuk mendapatkan nilai hasil query
    // dan disimpan kedalam variable $row
    while($row = mysqli_fetch_assoc($result)){
    echo "<tr>";
    echo "<td>" . $row["nim_mhs"] . "</td>"; // mengambil nilai dari kolom "nim_mhs"
    echo "<td>" . $row["nama_mhs"] . "</td>";
    echo "<td>" . $row["tempat_lahir_mhs"] . "</td>";
    echo "<td>" . $row["tgl_lahir_mhs"] . "</td>";
    echo "<td>" . $row["alamat_mhs"] . "</td>";
    echo "<td>" . $row["wali_mhs"] . "</td>";
    echo "<td>" . $row["spp_mhs"] . "</td>";
    
    // Kolom untuk tempat tombol edit dan delete
    // Pada href kita harus mengirimkan id untuk kebutuhan filtering
    // pada sat melakukan query
    echo "<td>";
    echo "<a class='btn btn-warning mr-2' href='updateMhsForm.php?id=".$row["id_mhs"]."'>Update</a>";
    echo "<a class='btn btn-danger' href='controller/deleteMhs.php?id=".$row["id_mhs"]."'>Hapus</a>";
    echo "</td>";
    // 
    
    echo "</tr>";
    }
}
mysqli_close($con); // Tutup koneksi ke database
?>
```
Baris ke-77 digunakan untuk melakukan update data mahasiswa, sedangkankan baris ke-78 digunakan untuk menghapus data mahasiswa. Mengapa menggunakan format href **?id=[data]**. Karena kita akan mengirimkan data **id** dengan metode GET. Hal ini dikarenakan dalam format table tidak dimungkinkan mengirimkan data dengan metode POST. Penjelasan mengenai update dan detele akan dijelaskan pada bagian selanjutnya.

***

#### tambahMhsForm.php
File ```tambahMhsForm.php``` merupakan file yang digunakan untuk menampilkan form penambahan mahasiswa. Form ini akan ditambil jika ada aksi klik pada button **Tambah** pada tampilan file ```index.php``` (baris ke-34 file ```index.php```). Perhatikan baris ke-31 file ```tambahMhsForm.php```
```php
...
<form action="controller/tambahMhs.php" method="POST"> 
...
</form>
```
Kita akan menggunakan metode POST untuk mengirimkan data ke dalam database. File PHP yang akan melakukan fungsi ***INSERT*** pada database terdapat dalam direktor ```controller```, yaitu ```tambahMhs.php```. Sehingga pada atribut action dituliskan ```controller/tambahMhs.php```. Fungsi INSERT dalam file ```tambahMhs.php``` akan dibahas pada bagian selanjutnya.

***

#### controller/tambahMhs.php
Perhatikan kode baris ke-4 sampai ke-11 file ```tambahMhs.php```. Baris tersebut gunakan untuk mengambil nilai dari element HTML form pada ```tambahMhsForm.php```. Penulisan query ***INSERT*** dilakukan pada baris ke-13. Eksekusi query dilakukan pada baris ke-15 sampai ke-19 dengan memanfaatkan fungsi kondisi **if**. Hal ini dilakukan memberikan penanganan atau *handling* jika kita gagal melakukan insert kedalam database.
```php
<?php
include '../dbConnection.php';

// Dapatkan value dari tambahMhsForm.php
$nim = $_POST["nim_mhs"];
$nama = $_POST["nama_mhs"];
$tmp_lahir = $_POST["tempat_lahir_mhs"];
$tgl_lahir = $_POST["tgl_lahir_mhs"];
$alamat = $_POST["alamat_mhs"];
$wali = $_POST["wali_mhs"];
$spp = $_POST["spp_mhs"];

$query = "INSERT INTO " .DB_TABLE_MHS. " (nim_mhs, nama_mhs, tempat_lahir_mhs, tgl_lahir_mhs, alamat_mhs, wali_mhs, spp_mhs) VALUES ('$nim', '$nama', '$tmp_lahir', '$tgl_lahir', '$alamat', '$wali', '$spp')";

if(mysqli_query($con,$query)) {
    header("location: ../index.php");
} else {
    echo "Gagal";
}
?>
```

***

#### updateMhsForm.php
Secara tampilan, tidak ada yang berbeda dengan ```tambahMhsForm.php```, namun karena dalam form update kita harus menampilkan data yang akan kita update dari database, maka kita harus melakukan query. Sebelumnya, perhatikan lagi baris ke-77 dari file ```index.php```
```php
echo "<a class='btn btn-warning mr-2' href='updateMhsForm.php?id=".$row["id_mhs"]."'>Update</a>";
```
Dalam baris tersebut kita mengirimkan data **"id_mhs"** sebagai variabel **id** dengan metode GET ke ```updateMhsForm.php```. Id ini akan kita digunakan sebagai filter ***WHERE*** dalam query ***UPDATE***. Perhatikan beris ke-34 sampai ke-87 file ```tambahMhsForm.php``` dibawah ini.
```php
// Query data sesuai dengan id mahasiswa yang ingin di update
$id = $_GET["id"];
$query = "SELECT * FROM " . DB_TABLE_MHS . " WHERE id_mhs=$id";
$result = mysqli_query($con, $query);

if(mysqli_num_rows($result) == 1) {
    $row = mysqli_fetch_assoc($result);
?>
<form action="controller/updateMhs.php" method="POST">
    <!-- 
        ID mahasiswa tidak perlu ditampilkan, namun tetap kita butuhkan untuk
        keperluan query update, sehingga tipe input menggunakan "hidden"
        Tips :
        Element dengan atribut hidden tetap akan muncul jika kita melakukan 
        inspect element melalui browser
        -->
    <input type="hidden" name="id_mhs" value="<?php echo $row["id_mhs"]; ?>">
    <div class="form-group">
        <label>NIM</label>
        <input type="text" class="form-control" name="nim_mhs" value="<?php echo $row["nim_mhs"]; ?>">
    </div>
    <div class="form-group">
        <label>NAMA</label>
        <input type="text" class="form-control" name="nama_mhs" value="<?php echo $row["nama_mhs"]; ?>">
    </div>
    <div class="form-group">
        <label>Tempat Lahir</label>
        <input type="text" class="form-control" name="tempat_lahir_mhs" value="<?php echo $row["tempat_lahir_mhs"]; ?>">
    </div>
    <div class="form-group">
        <label>Tanggal Lahir</label>
        <input type="date" class="form-control" name="tgl_lahir_mhs" value="<?php echo $row["tgl_lahir_mhs"]; ?>">
    </div>
    <div class="form-group">
        <label>Alamat</label>
        <textarea rows="3" class="form-control" name="alamat_mhs"><?php echo $row["alamat_mhs"]; ?></textarea>
    </div>
    <div class="form-group">
        <label>Wali</label>
        <input type="text" class="form-control" name="wali_mhs" value="<?php echo $row["wali_mhs"]; ?>">
    </div>
    <div class="form-group">
        <label>SPP</label>
        <input type="number" class="form-control" name="spp_mhs" value="<?php echo $row["spp_mhs"]; ?>">
    </div>
    <div class="form-group">
        <input type="submit" class="btn btn-warning" name="btn-update" value="Update">
    </div>
</form>
<?php
} // Kurung kurawal tutup dari if
mysqli_close($con);
?>
```
Dari file ```updateMhsForm.php``` data baru akan diproses oleh fungsi ***SET*** pada file ```updateMhs.php``` pada direktori ```controller```. Perhatikan baris ke-43.

```php
<form action="controller/updateMhs.php" method="POST">
```

Pada baris ke-51, terdapat kode digunakan untuk menyimpan data "id_mhs" dalam type input hidden. Mengapa kita menggunakan type input hidden ? Karena kita tetap membutuhkan informasi yang ada namun tidak perlu ditampilkan ke user. Data "id_mhs" akan digunakan sebagai filter WHERE saat melakukan query SET.
```php
<input type="hidden" name="id_mhs" value="<?php echo $row["id_mhs"]; ?>">
```

***

#### controller/updateMhs.php
Kode dibawah ini merupakan kode dari ```updateMhs.php```. Kode tersebut serupa dengan kode ```tambahMhs.php``` kecuali pada bagian query, yaitu baris ke-14.
```php
<?php
include '../dbConnection.php';

// Dapatkan value dari updateMhsForm.php
$nim = $_POST["nim_mhs"];
$id = $_POST["id_mhs"];
$nama = $_POST["nama_mhs"];
$tmp_lahir = $_POST["tempat_lahir_mhs"];
$tgl_lahir = $_POST["tgl_lahir_mhs"];
$alamat = $_POST["alamat_mhs"];
$wali = $_POST["wali_mhs"];
$spp = $_POST["spp_mhs"];

$query = "UPDATE " .DB_TABLE_MHS. " SET nim_mhs='$nim', nama_mhs='$nama', tempat_lahir_mhs='$tmp_lahir', tgl_lahir_mhs='$tgl_lahir', alamat_mhs='$alamat', wali_mhs='$wali', spp_mhs='$spp' WHERE id_mhs=$id";

if(mysqli_query($con,$query)) {
    header("location: ../index.php");
} else {
    echo "Gagal";
}
?>
```

***

#### controller/deleteMhs.php
Perhatikan kembali baris ke-78 pada kode dalam file ```inde.php```. Dalam kode tersebut kita juga mengambil data "id_mhs" yang disimpan dalam variabel "id". Data tersebut kemudian kita kirim ke ```deleteMhs.php``` dengan menggunakan metode GET. Data "id" akan digunakan sebagai filter dalam query ***DELETE*** 
```php
echo "<a class='btn btn-danger' href='controller/deleteMhs.php?id=".$row["id_mhs"]."'>Hapus</a>";
```
Berikut merupakan kode lengkap dari file ```deleteMhs.php```
```php
<?php
include '../dbConnection.php';

// Dapatkan id dari index.php
$id = $_GET["id"];

$query = "DELETE FROM " . DB_TABLE_MHS . " WHERE id_mhs=$id";

if(mysqli_query($con,$query)) {
    header("location: ../index.php");
} else {
    echo "Gagal";
}
?>
```