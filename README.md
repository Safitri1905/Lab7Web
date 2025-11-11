# Praktikum 7 - PHP Dasar

Nama: Safitri Eka Ramadhani

NIM: 312410431

Kelas: TI.24.A.3

## Deskripsi
Program ini adalah contoh sederhana penggunaan **PHP dasar** untuk menampilkan data dari **form input**. Pengguna mengisi **nama**, **tanggal lahir**, dan **pekerjaan**, kemudian program akan menampilkan hasilnya dengan menghitung **umur** otomatis dan menentukan **gaji** sesuai pekerjaan yang dipilih.

## Kode Program (data.php)

```php
<!DOCTYPE html>
<html>
<head>
    <title>Data Diri</title>
</head>
<body>
    <h2>Formulir Data Diri</h2>
    <form method="post">
        Nama: <input type="text" name="nama"><br><br>
        Tanggal Lahir: <input type="date" name="tanggal_lahir"><br><br>
        Pekerjaan: 
        <select name="pekerjaan">
            <option value="Programmer">Programmer</option>
            <option value="Designer">Designer</option>
            <option value="Marketing">Marketing</option>
            <option value="Admin">Admin</option>
        </select><br><br>
        <input type="submit" value="Kirim">
    </form>

    <?php
    if ($_POST) {
        $nama = $_POST['nama'];
        $tanggal_lahir = $_POST['tanggal_lahir'];
        $pekerjaan = $_POST['pekerjaan'];
        
        $umur = date_diff(date_create($tanggal_lahir), date_create('today'))->y;
        
        if ($pekerjaan == "Programmer") {
            $gaji = 14000000;
        } elseif ($pekerjaan == "Designer") {
            $gaji = 10000000;
        } elseif ($pekerjaan == "Marketing") {
            $gaji = 7000000;
        } else {
            $gaji = 6000000;
        }
        
        echo "<h3>Hasil:</h3>";
        echo "Nama: $nama<br>";
        echo "Tanggal Lahir: $tanggal_lahir<br>";
        echo "Umur: $umur tahun<br>";
        echo "Pekerjaan: $pekerjaan<br>";
        echo "Gaji: Rp " . number_format($gaji, 0, ',', '.');
    }
    ?>
</body>
</html>
```

## Fitur Program
- Form input nama, tanggal lahir, dan pekerjaan
- Perhitungan umur otomatis dari tanggal lahir
- Penentuan gaji berdasarkan pekerjaan
- Format gaji dalam mata uang Rupiah
- Tampilan hasil yang jelas dan terstruktur

## Output

<img src="img/hasil.png" width="500">

