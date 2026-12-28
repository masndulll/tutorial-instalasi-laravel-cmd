<div align="center">

<h1>Tutorial Instalasi Laravel di Windows menggunakan perintah CMD</h1>

<p><strong>Panduan Lengkap dari Nol • XAMPP • Cek PHP & Ekstensi • Composer • Multi-Versi Laravel</strong></p>

<p>
  <img src="https://img.shields.io/badge/Platform-Windows-0078D6?style=for-the-badge" alt="Windows">
  <img src="https://img.shields.io/badge/Terminal-CMD-1E1E1E?style=for-the-badge" alt="CMD">
  <img src="https://img.shields.io/badge/Dependency-Composer-885630?style=for-the-badge" alt="Composer">
  <img src="https://img.shields.io/badge/Framework-Laravel-FF2D20?style=for-the-badge" alt="Laravel">
</p>

</div>

---

## Prasyarat

* **XAMPP (disarankan PHP 8.2+):** [Download XAMPP](https://www.apachefriends.org/)
* **Composer:** [Download Composer](https://getcomposer.org/download/)
* **Koneksi internet** saat mengunduh package Laravel melalui Composer.

---

## 1. Cek Folder PHP di XAMPP

Pastikan folder `C:\xampp\php` sudah ada di laptop. Tekan **`Win + R`**, ketik `cmd`, lalu tekan **Enter**, dan jalankan:

```cmd
dir C:\xampp\php
```

Jika folder belum ada (atau belum install XAMPP):
1. Download & install XAMPP dari link di atas (pilih **PHP 8.2+**) di lokasi default `C:\xampp`.
2. Daftarkan folder `C:\xampp\php` ke **Environment Variables → Path** Windows, lalu tutup dan buka ulang CMD.
3. **Lokasi folder project:** Laravel tidak wajib ditaruh di `C:\xampp\htdocs` karena punya server bawaan sendiri (`php artisan serve`). Lebih aman taruh di folder terpisah (misal `D:\proyek-laravel`) supaya tidak ikut terhapus saat XAMPP bermasalah/install ulang. *(Di XAMPP, **MySQL** wajib nyala untuk database, sedangkan **Apache** cukup nyala saat membuka phpMyAdmin.)*

---

## 2. Cek Versi & Lokasi PHP

Jalankan perintah berikut satu per satu:

```cmd
php -v
```

```cmd
where php
```

### Jika Versi PHP Masih Lama (di bawah 8.2)
* **Upgrade XAMPP (Rekomendasi):** Backup database di phpMyAdmin & file di `htdocs`, rename `C:\xampp` menjadi `C:\xampp-old`, lalu install XAMPP baru (PHP 8.2+). *(Alternatif: gunakan **Laragon** agar mudah gonta-ganti versi PHP.)*
* **Sudah install baru tapi masih kebaca lama:** Cek output `where php`, buka **Environment Variables → Path**, pindah folder PHP terbaru ke urutan paling atas (atau hapus path lama), lalu buka ulang CMD.
* **Tidak mau upgrade PHP:** Lanjut ke Langkah 3 untuk menyesuaikan versi Laravel dengan PHP yang terpasang.

---

## 3. Tabel Kecocokan Versi PHP ke Laravel

Cocokkan angka depan dari hasil `php -v` dengan tabel ini sebelum menentukan versi project:

<table>
  <thead>
    <tr>
      <th><small>Versi PHP</small></th>
      <th><small>Laravel yang Bisa Dipakai</small></th>
      <th><small>Rekomendasi</small></th>
      <th><small>Constraint Versi (<code>composer</code>)</small></th>
      <th><small>Catatan</small></th>
    </tr>
  </thead>
  <tbody>
    <tr><td><small><strong>PHP 7.2.x</strong></small></td><td><small>Laravel 6 (<em>7.2.5+ bisa 7</em>)</small></td><td><small>Laravel 6</small></td><td><small><code>^6.0</code></small></td><td><small>Sudah EOL, wajib upgrade PHP</small></td></tr>
    <tr><td><small><strong>PHP 7.3.x</strong></small></td><td><small>Laravel 6, 7, 8</small></td><td><small>Laravel 8</small></td><td><small><code>^8.0</code></small></td><td><small>Sudah EOL, wajib upgrade PHP</small></td></tr>
    <tr><td><small><strong>PHP 7.4.x</strong></small></td><td><small>Laravel 6, 7, 8</small></td><td><small>Laravel 8</small></td><td><small><code>^8.0</code></small></td><td><small>Umum di XAMPP lama, disarankan upgrade</small></td></tr>
    <tr><td><small><strong>PHP 8.0.x</strong></small></td><td><small>Laravel 6, 7, 8, 9 (<em>9 butuh 8.0.2+</em>)</small></td><td><small>Laravel 9</small></td><td><small><code>^9.0</code></small></td><td><small>Sudah EOL, disarankan upgrade</small></td></tr>
    <tr><td><small><strong>PHP 8.1.x</strong></small></td><td><small>Laravel 8, 9, 10</small></td><td><small>Laravel 10</small></td><td><small><code>^10.0</code></small></td><td><small>Mentok di Laravel 10</small></td></tr>
    <tr><td><small><strong>PHP 8.2.x</strong></small></td><td><small>Laravel 9, 10, 11, 12</small></td><td><small>Laravel 12 (<em>atau 11</em>)</small></td><td><small><code>^12.0</code></small></td><td><small>Aman untuk belajar & project modern</small></td></tr>
    <tr><td><small><strong>PHP 8.3.x</strong></small></td><td><small>Laravel 10, 11, 12 (<em>cek docs untuk 13+</em>)</small></td><td><small>Laravel 12 / terbaru</small></td><td><small><code>^12.0</code></small></td><td><small>Fleksibel untuk rilis terbaru</small></td></tr>
    <tr><td><small><strong>PHP 8.4+</strong></small></td><td><small>Laravel 11, 12 (<em>patch baru</em>) / terbaru</small></td><td><small>Versi terbaru</small></td><td><small>Tanpa constraint</small></td><td><small>Cek docs resmi untuk Laravel 13+</small></td></tr>
  </tbody>
</table>

> Untuk **Laravel 13 ke atas** dan status dukungan/EOL terbaru, cek langsung di [dokumentasi resmi Laravel](https://laravel.com/docs).

---

## 4. Aktifkan Ekstensi PHP (`php.ini`)

Sebelum install Composer dan Laravel, pastikan ekstensi penting sudah aktif agar proses download/extract package tidak error.

1. Cek lokasi file `php.ini` yang sedang digunakan PHP:
```cmd
php --ini
```

2. Buka file tersebut (sesuaikan path dari baris `Loaded Configuration File`, atau lewat **XAMPP Control Panel → Config (Apache) → PHP (php.ini)**):
```cmd
notepad C:\xampp\php\php.ini
```

3. Tekan **`Ctrl + F`**, cari ekstensi berikut, lalu **hapus tanda titik koma (`;`) di depannya** jika masih ada:
   * **Wajib:** `extension=curl`, `extension=fileinfo`, `extension=mbstring`, `extension=openssl`, `extension=pdo_mysql`, `extension=zip`
   * **Opsional (disarankan):** `extension=gd`, `extension=intl`, `extension=sodium`

   Contoh perubahan:
   ```ini
   ;extension=zip   <-- nonaktif
   extension=zip    <-- aktif
   ```
   *(Pada XAMPP/PHP versi lama, formatnya bisa berupa `;extension=php_zip.dll`.)*

4. Tekan **`Ctrl + S`** untuk menyimpan. Jika Apache sedang berjalan di XAMPP, klik **Stop** lalu **Start** ulang.

5. Verifikasi ekstensi aktif lewat CMD:
```cmd
php -m | findstr /i "curl fileinfo gd intl mbstring openssl pdo_mysql zip"
```

---

## 5. Install & Cek Composer

Jika Composer belum terpasang, pilih salah satu opsi di bawah:

### Opsi 1: Installer Windows (Rekomendasi)
1. Download dan jalankan **`Composer-Setup.exe`** dari [getcomposer.org](https://getcomposer.org/download/).
2. Arahkan PHP path ke `C:\xampp\php\php.exe`, lalu klik **Next** sampai selesai (`PATH` otomatis terdaftar).
3. **Buka CMD baru**, lalu lanjut ke langkah cek versi di bawah.

### Opsi 2: Via CMD Saja (menghasilkan `composer.phar`)
Download file installer:
```cmd
curl -o composer-setup.php https://getcomposer.org/installer
```
Jalankan installer:
```cmd
php composer-setup.php
```
Hapus file setup setelah selesai:
```cmd
del composer-setup.php
```
> *Catatan:* Opsi 2 membuat file `composer.phar` di folder aktif dan tidak otomatis terdaftar global. Pada langkah-langkah berikutnya, ganti kata `composer` menjadi `php composer.phar`.

### Cek Versi Composer
```cmd
composer -V
```

---

## 6. Buat Folder & Install Project Laravel

*(Opsional)* Jika ingin menyimpan project selain di drive `C:`, pindah drive dulu (contoh ke `D:`):
```cmd
D:
```

Buat folder induk:
```cmd
mkdir proyek-laravel
```

Masuk ke folder induk:
```cmd
cd proyek-laravel
```

### Pilihan A: Install Versi Terbaru (Otomatis Sesuai PHP)
Composer akan otomatis memilih versi Laravel terbaru yang cocok dengan PHP terpasang:
```cmd
composer create-project laravel/laravel nama-project
```

### Pilihan B: Install Versi Tertentu (Sesuai Tabel Langkah 3)
> **Penting di CMD Windows:** Wajib pakai tanda kutip `"..."` saat memakai simbol `^`, karena `^` dianggap karakter *escape* oleh CMD (alternatif: tulis versi di akhir, misalnya `"10.*"`).

Contoh install **Laravel 10**:
```cmd
composer create-project "laravel/laravel:^10.0" nama-project
```

Contoh install **sub-versi spesifik**:
```cmd
composer create-project "laravel/laravel:10.2.*" nama-project
```

Ganti `nama-project` (contoh: `crud-mahasiswa`) dan ganti angka versi sesuai tabel di Langkah 3. Tunggu proses selesai sampai muncul pesan **`Application key set successfully.`**

---

## 7. Cek Versi & Jalankan Server Lokal

Masuk ke folder project:
```cmd
cd nama-project
```

Pastikan versi Laravel yang terpasang sudah sesuai:
```cmd
php artisan --version
```

Jalankan server lokal:
```cmd
php artisan serve
```

Buka browser lalu akses alamat berikut:
```text
http://127.0.0.1:8000
```

Jika halaman awal Laravel tampil, berarti instalasi berhasil. Untuk menghentikan server di CMD, tekan **`Ctrl + C`**.

---

## Opsional: Laravel Installer Global

Agar perintah `laravel` bisa langsung dipakai tanpa mengetik `create-project`:

```cmd
composer global require laravel/installer
```

Cek versi installer:
```cmd
laravel --version
```

Buat project baru dengan perintah singkat:
```cmd
laravel new nama-project
```

---

## Troubleshooting Singkat

* **`'php'` atau `'composer' is not recognized`:** Pastikan `C:\xampp\php` dan path Composer sudah masuk ke Environment Variables (`PATH`), lalu buka ulang CMD.
* **Error saat `create-project`:** Cek koneksi internet, proxy/antivirus, atau pastikan ekstensi `zip` & `fileinfo` di Langkah 4 sudah aktif. Jalankan diagnosa Composer dengan:
```cmd
composer diagnose
```
* **`Could not open input file: artisan`:** Kamu masih berada di luar folder project — jalankan `cd nama-project` terlebih dahulu.
