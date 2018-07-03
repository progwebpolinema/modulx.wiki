Modul Suppelement CRUD-AJAX ini merupakan pengembangan dari modul suppelement CRUD yang telah dijelaskan sebelumnya. Dari code base supplement CRUD, kita akan mengubah fungsi CRUD dengan menggunakan Javascript (JS) Ajax, sehingga proses CRUD dapat dilakukan dengan cara asynchronous. Sama seperti supplement CRUD, pada penjelasan  modul supplement CRUD-AJA ini akan satu per satu bagian yang dirasa penting.

#### Organisasi File Modul Supplement CRUD-AJAX
```bash
├── Constant.php
├── README.md
├── controller
│   ├── deleteMhs.php
│   ├── readMhs.php
│   ├── tambahMhs.php
│   ├── updateMhs.php
│   └── updateMhsForm.php
├── css
│   └── customIndex.css
├── dbConnection.php
├── img
│   └── logo_poltek.png
├── index.php
├── js
│   └── script.js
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
Berubahan yang ada pada modul supplement CRUD-AJAX adalah terdapat penambahan script javascript ```script.js``` pada direktori ```js```. Selain itu kita membutuhakan kontroler baru, diantara,

1. ```readMhs``` : untuk membaca data mahasiswa dengan melakukan query SELECT
2. ```updateMhsForm``` : untuk mempopulasi data pada form update

***

#### index.php
Dalam file ```index.php``` kita akan menggunakan modal untuk kebutuhan **tambah** mahasiswa dan **update** mahasiswa. Modal form tambah mahasiswa diimplementasikan dalam kode baris ke-39 sampai ke-82. Sedangkan modal form update mahasiswa diimplementasikan dalam kode baris ke-84 sampai ke-134. Karena dalam modul ini kita akan menggunakan script JS, maka kita perlu dimasukkan script JS dalam file ```index.php```. Script JS akan dipanggil pada kode baris ke-137.

Perhatikan baris ke-35. Kita memiliki element ```div``` dengan ```id="dataMhs"```. Element ```div``` ini akan menjadi wadah bagi table data mahasiswa yang akan kita tambahkan dengan menggunakan javascript.

***

#### Table Data Mahasiswa
Dalam bagian ini akan dibahas bagaimana cara menampilkan data mahasiswa pada table dalam halaman ```index.php```. Telah dijelaskan sebelumnya, bahwa table data mahasiswa akan ditambahkan kedalam element ```div``` dengan ```id=dataMhs```, akan di proses oleh JS. Perhatikan baris ke-1 sampai ke-6 pada file ```js/script.js```. Fungsi ```readRecord()``` digunakan untuk mengalankan file php ```readMhs.php``` pada direktori ```controller``` dengan metode GET. Baris ke-4 digunakan untuk menampilkan hasil dari ```readMhs.php``` ke element ```div```. Kunci proses modul ini tetap ada pada file ```readMhs.php```. Proses query SELECT dan pembuatan table dilakukan di ```readMhs.php```. Berikut merupakan kode dari ```readMhs.php```.
```php
<?php
include '../dbConnection.php';

// Kerangka awal table yang akan ditampilkan. Kita buat header terlabih dahulu
$data = '
<table class="table mt-2" id="records">
  <thead>
    <tr>
      <th>NIM</th>
      <th>Nama</th>
      <th>Tempat Lahir</th>
      <th>Tanggal Lahir</th>
      <th>Alamat</th>
      <th>Wali</th>
      <th>SPP</th>
      <th></th>
    </tr>
  </thead>
';

$query = "SELECT * FROM " .DB_TABLE_MHS;
$result = mysqli_query($con, $query);

if(mysqli_num_rows($result) > 0){
    while($row = mysqli_fetch_assoc($result)){
        // Isian table berisi data dari database. Kita masukkan langsung kedalam baris <tr> dan kolom <td>
        $data .= '<tbody><tr>
        <td>'. $row["nim_mhs"] . '</td>
        <td>' . $row["nama_mhs"] . '</td>
        <td>' . $row["tempat_lahir_mhs"] . '</td>
        <td>' . $row["tgl_lahir_mhs"] . '</td>
        <td>' . $row["alamat_mhs"] . '</td>
        <td>' . $row["wali_mhs"] . '</td>
        <td>' . $row["spp_mhs"] . '</td>
        <td>
            <button class="btn btn-warning mr-2" onclick=updateMhsForm('.$row["id_mhs"].')>Update</button>
            <button class="btn btn-danger" onclick=deleteMhs('.$row["id_mhs"].')>Hapus</button>
        </td>
        </tr></tbody>';
    }
} else {
    $data .= '<tbody><tr><td colspan="9">Tidak Ada Data Mahasiswa</td></tr></tbody>';
}
  
$data .= '</table>';
echo $data;
mysqli_close($con);
?>
```
Perhatikan baris ke-36. Untuk tombol update, sekarang kita menggunakan element button dengan tambahan atribute ```onclick```. Atribut ```onclick``` akan menjalankan fungsi JS ```updateMhsForm()```. Fungsi ```updateMhsForm``` memerulukan 1 paramter yaitu ```id_mhs``` sehingga dituliskan sebagai ```updateMhsForm(.$row["id_mhs"])```. Paramater diperlukan untuk kebutuhan query dengan filter. Fungsi ```updateMhsForm``` akan dibahas selanjutnya.
Pada baris ke-37 kita juga menggunakan element button dengan atribut ```onclick```. Karena button digunakan untuk fungsi delete, maka fungsi yang digunakan berbeda yaitu ```deleteMhs()```. Sama seperti ```updateMhsForm()``` fungsi ```deleteMhs()``` juga memerlukan paramter id_mhs sehingga dituliskan sebagai ```deleteMhs(.$row["id_mhs"].)```. Penjelesan mengenai fungsi ```deleteMhs()``` akan dijelaskan pada bagian selanjutnya.

***

#### Tambah Mahasiswa
Pertahatikan baris ke-35 file ```index.php```. Button tambah akan mentrigger modal tambah mahasiswa. Modal form tambah mahasiswa diimplementasikan pada baris ke-39 sampai ke-82. Pada baris ke-78 terdapat button dengan atribut ```onclick=tambahMhs()``` yang berarti jika tombol tersebut mendapatkan aksi klik, maka akan menjalankan fungsi JS ```tambahMhs()```. Fungsi ```tambahMhs()``` terdapat pada file ```js/script.js``` baris ke-8 sampaki ke-47.
```js
// Fungsi untuk menambahkan data mahasiswa ke database
function tambahMhs(){
    // Mendapatkan nilai dari form
    var nim = $("#nim").val();
    var nama_mhs = $("#nama_mhs").val();
    var tempat_lahir = $("#tempat_lahir").val();
    var tgl_lahir = $("#tgl_lahir").val();
    var alamat = $("#alamat").val();
    var wali = $("#wali").val();
    var spp = $("#spp").val();

    // Lakukan metode POST
    $.post("controller/tambahMhs.php", {
        nim_mhs: nim,
        nama_mhs: nama_mhs,
        tempat_lahir_mhs: tempat_lahir,
        tgl_lahir_mhs: tgl_lahir,
        alamat_mhs: alamat,
        wali_mhs: wali,
        spp_mhs: spp
    }, function (data, status) {
        if (data == 0) {
            alert("Mahasiswa dengan NIM : "+nim+" sudah ada!");
            readRecords();
        } else {
            // Tutup popup modal
            $("#tambahMhsForm").modal("hide");
            // muat ulang table data mahasiswa
            readRecords();
            // Hapus semua input di dalam popup modal
            $("#nim").val("");
            $("#nama_mhs").val("");
            $("#tempat_lahir").val("");
            $("#tgl_lahir").val("");
            $("#alamat").val("");
            $("#wali").val("");
            $("#spp").val("");
        }
    });
}
```
Urutan proses kerja dari fungsi ```tambahMhs()``` adalah,
1. Mengambil nilai dari modal form tambah mahasiswa
2. Melakukan pengiriman data dengan metode POST ke file ```tambahMhs.php``. Proses INSERT ke database akan dilakukan oleh ```tambahMhs.php```. Penjelasan mengenai file ```tambahMhs.php``` akan dibahas selanjutnya.
3. Fungsi akan memenerima respons dari ```tambahMhs.php``` dan melakukan pengecekan nilai 0 dan 1. Jika 0 maka proses insert gagal kemudian tampilkan alert(). Jika 1 maka fungsi akan menutup modal form tambah mahasiswa dan mereset isian form menjadi kosong.

Untuk file ```tambahMhs.php``` terdapat pada direktori ```controller```. Berikut merupakan kode dari ```tambahMhs.php```.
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

$queryCheck = "SELECT * FROM " .DB_TABLE_MHS. "WHERE id_mhs=$nim";
$resultCheck = mysqli_query($con, $queryCheck);

$queryInsert = "INSERT INTO " .DB_TABLE_MHS. " (nim_mhs, nama_mhs, tempat_lahir_mhs, tgl_lahir_mhs, alamat_mhs, wali_mhs, spp_mhs) VALUES ('$nim', '$nama', '$tmp_lahir', '$tgl_lahir', '$alamat', '$wali', '$spp')";

// Check apakah data sudah ada tau belum berdasarkan NIM
// Nilai return echo akan dibaca oleh fungsi tambahMhs() pada js/script.gs
if(mysqli_num_rows($resultCheck) > 0){
    // return 0 jika sudah ada
    echo 0;
} else {
    // Lakukan insert ke database dan return 1
    mysqli_query($con, $queryInsert);
    echo 1;
}

mysqli_close($con);

?>
```
Perhatikan baris ke-20 sampai ke-27 file ```tambahMhs.php```. Dalam kondisi **if** kita menggunakan ```echo``` sebagai nilai kembalian yang akan dibaca oleh fungsi ```tambahMhs()``` di ```script.js```. Nilai kembalian ini menentukan respon halaman form, apakah insert gagal atau berhasil.

***

#### Hapus Data Mahasiswa (delete)
Sebelumnya perhatikan baris ke-37 file ```readMhs.php```. Tedapat button dengan atribut ```onclick=deleteMhs(.$row["id_mhs"].)```. Atribute tersebut akan menjalankan fungsi ```deleteMhs()``` yang terdapat pada ```js/script.js```. Sekarang perhatikan baris ke-49 sampai ke-64 yaitu fungsi ```deleteMhs()```. Fungsi ```deleteMhs()``` memerlukan satu parameter yaitu id. Id disini adalah ```id_mhs``` yang akan digunakan untuk query DELETE. Eksekusi proses delete akan dilakukan oleh file ```deleteMhs.php``` pada direktori ```controller```. Dari fungsi ```deleteMhs()``` akan mengirimkan data ```id_mhss``` dengan metode POST ke ```deleteMhs.php```.

***

#### Update Data Mahasiswa
Silahkan belajar sendiri! Hint belajar,
1. Baris ke-36 file ```readMhs.php```
2. Perhatikan baris ke-66 sampai ke-94 file ```js/script.js```
3. Perhatikan file ```updateMhsForm.php```
4. Implementasi modal update data mahasiswa pada file ```index.php``` baris ke-84 sampai baris ke-134. Perhatikan baris ke 129 pada atribute ```onclick=updateMhs()```.
5. Perhatikan baris ke-96 sampai ke-138 file ```js/script.js```
6. Perhatikan file ```updateMhs.php```