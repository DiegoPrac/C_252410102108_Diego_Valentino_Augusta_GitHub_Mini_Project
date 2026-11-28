
# GarudaHub - Platform Lelang Proyek IT

## Pengumpulan Mini Project Pemrograman Website

**Nama:** Diego Valentino Augusta  
**NIM:** 252410102108  
**Kelas:** C  
**Program Studi:** Teknologi Informasi  
**Fakultas:** Ilmu Komputer  
**Universitas:** Universitas Jember

Repository ini digunakan untuk pengumpulan **Mini Project Pemrograman Website** dengan memanfaatkan aplikasi GarudaHub yang dikembangkan dari tugas **[1] The Spaghetti Code Incident** sesuai ketentuan asisten praktikum.

Repository ini merupakan salinan khusus untuk pengumpulan praktikum. Dokumentasi proyek asal, kontribusi pengembangan, dan riwayat commit tetap dipertahankan.

**Video Demonstrasi:**  
https://youtu.be/9-lb7UZj9KY

**Website Demonstrasi:**  
https://garudahub-demo.my.id

**Repository Mini Project:**  
https://github.com/DiegoPrac/C_252410102108_Diego_Valentino_Augusta_GitHub_Mini_Project

---

## Deskripsi Aplikasi

GarudaHub merupakan aplikasi berbasis web yang dikembangkan menggunakan framework Laravel untuk mempertemukan klien yang membutuhkan jasa pengembangan teknologi informasi dengan developer yang menawarkan keahlian mereka.

Melalui GarudaHub, klien dapat membuat dan mengelola proyek, sedangkan developer dapat mengajukan penawaran berdasarkan harga, durasi pengerjaan, dan proposal.

Klien kemudian dapat memilih developer sebagai pemenang lelang serta memberikan rating setelah proses pemilihan pemenang.

Proyek ini dikembangkan sebagai bagian dari pembelajaran mata kuliah Pemrograman Berbasis Web (KSTI407) di Universitas Jember.

Aplikasi telah diimplementasikan pada hosting untuk demonstrasi melalui domain GarudaHub.

## Fitur Utama

### 1. Autentikasi Pengguna

- Registrasi akun sebagai Klien atau Developer.
- Login dan logout pengguna.
- Password disimpan menggunakan hashing.
- Pembatasan percobaan login.
- Hak akses berdasarkan peran pengguna.

### 2. Manajemen Proyek

- Klien dapat membuat proyek baru.
- Klien dapat mengubah informasi proyek miliknya.
- Klien dapat menghapus proyek miliknya.
- Pengguna dapat melihat daftar dan detail proyek.
- Informasi proyek meliputi judul, kategori, deskripsi, budget, batas lelang, dan status.

### 3. Sistem Bidding

- Developer dapat mengirim penawaran proyek.
- Penawaran berisi harga, durasi pengerjaan, dan proposal.
- Satu developer hanya dapat mengirim satu penawaran pada setiap proyek.
- Penawaran diterima ketika proyek masih terbuka dan batas lelang belum berakhir.
- Developer dapat melihat ringkasan dan status penawarannya.

### 4. Pemilihan Pemenang

- Klien pemilik proyek dapat melihat daftar penawaran yang masuk.
- Klien dapat memilih penawaran sebagai pemenang.
- Satu proyek hanya dapat memiliki satu pemenang melalui alur aplikasi.
- Status proyek berubah menjadi ditutup setelah pemenang dipilih.
- Proyek yang sudah ditutup tidak menerima penawaran baru.

### 5. Rating Developer

- Klien dapat memberikan rating kepada developer pemenang.
- Rating menggunakan nilai 1 sampai 5.
- Klien dapat menyertakan komentar penilaian.
- Rating ditampilkan pada halaman detail proyek.
- Sistem membatasi pemberian rating agar tidak terjadi penilaian ganda untuk proyek yang sama.

### 6. Keamanan Aplikasi

- Pembatasan hak akses menggunakan Laravel Policy.
- Validasi data pada sisi server.
- Perlindungan CSRF pada formulir.
- Pembatasan akses berdasarkan peran dan kepemilikan proyek.
- Transaksi database pada proses bidding dan pemilihan pemenang.
- Akses yang tidak memiliki izin ditolak oleh Laravel.

### 7. Antarmuka Responsif

- Tampilan halaman utama GarudaHub.
- Navigasi berdasarkan peran pengguna.
- Dashboard Klien dan Developer.
- Halaman daftar proyek dan detail proyek.
- Form tambah dan edit proyek.
- Tampilan penawaran dan rating developer.

## Teknologi yang Digunakan

| Teknologi | Kegunaan |
|---|---|
| PHP | Bahasa pemrograman backend |
| Laravel 13 | Framework aplikasi web |
| MySQL | Database utama aplikasi |
| Eloquent ORM | Pengelolaan data dan relasi database |
| Blade | Template antarmuka Laravel |
| HTML dan CSS | Struktur dan desain halaman |
| Git dan GitHub | Version control |
| Laragon | Lingkungan pengembangan lokal |
| PHPUnit | Pengujian otomatis |

## Struktur Proyek

```text
app/
  Http/
    Controllers/
      AuthController.php
      ProjectController.php
      BidController.php
      RatingController.php
  Models/
    User.php
    Project.php
    Bid.php
    Rating.php
  Policies/
    ProjectPolicy.php

database/
  factories/
  migrations/

public/
  css/
    garudahub.css

resources/
  views/
    auth/
    projects/
    layout.blade.php
    welcome.blade.php

routes/
  web.php

tests/
  Feature/
    GarudaHubFlowTest.php
    GarudaHubSecurityTest.php
    GarudaHubRegressionTest.php
    GarudaHubUiTest.php
```

## Cara Instalasi

### 1. Persiapan

Pastikan komputer sudah memiliki:

- PHP dan Composer
- MySQL
- Git
- Laragon atau web server lokal lainnya

### 2. Clone Repository Mini Project

```bash
git clone https://github.com/DiegoPrac/C_252410102108_Diego_Valentino_Augusta_GitHub_Mini_Project.git
```

Masuk ke folder proyek:

```bash
cd C_252410102108_Diego_Valentino_Augusta_GitHub_Mini_Project
```

### 3. Instal Dependensi

Jalankan:

```bash
composer install
```

### 4. Konfigurasi Environment

Salin file `.env.example` menjadi `.env`.

Untuk pengguna PowerShell:

```powershell
Copy-Item .env.example .env
```

Sesuaikan pengaturan database pada file `.env`:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=garudahub
DB_USERNAME=root
DB_PASSWORD=
```

Nama database, username, dan password perlu disesuaikan dengan konfigurasi MySQL masing-masing.

Buat database terlebih dahulu, kemudian jalankan:

```bash
php artisan key:generate
php artisan migrate
```

Perintah tersebut digunakan untuk instalasi baru, bukan untuk mereset database yang sudah berisi data.

### 5. Menjalankan Aplikasi

Jalankan:

```bash
php artisan serve
```

Buka melalui browser:

http://127.0.0.1:8000

Aplikasi juga dapat dijalankan melalui konfigurasi lokal Laragon yang sesuai.

### 6. Website Demonstrasi

GarudaHub telah diimplementasikan pada hosting dan dapat diakses melalui:

https://garudahub-demo.my.id

Website demonstrasi menggunakan database pada lingkungan hosting, sehingga data yang tersedia tidak otomatis sama dengan database instalasi lokal.

## Alur Penggunaan

1. Pengguna melakukan registrasi atau login.
2. Klien membuat proyek beserta detail kebutuhannya.
3. Developer melihat daftar proyek yang tersedia.
4. Developer mengirim penawaran harga, durasi pengerjaan, dan proposal.
5. Klien melihat penawaran developer yang masuk.
6. Klien memilih developer sebagai pemenang.
7. Status proyek berubah menjadi ditutup.
8. Developer dapat melihat hasil pemilihan pada detail proyek.
9. Klien dapat memberikan rating dan komentar kepada developer pemenang.

## Pengujian Aplikasi

Pengujian aplikasi dilakukan menggunakan Laravel Artisan dan PHPUnit.

Untuk menjalankan pengujian:

```bash
php artisan test
```

Hasil pengujian yang terdokumentasi pada pengembangan sebelumnya:

| Pengujian | Hasil |
|---|---|
| Total tests | 32 passed |
| Total assertions | 167 |
| Failed tests | 0 |

Pengujian mencakup alur pengguna, keamanan, hak akses, bidding, pemilihan pemenang, dan tampilan aplikasi.

Pengujian otomatis menggunakan database SQLite untuk lingkungan testing. Pengujian konkurensi khusus MySQL belum dilakukan.

## Dokumentasi Pengembangan Asal

### Identitas Kelompok 5

Proyek GarudaHub sebelumnya dikembangkan dalam konteks tugas Pemrograman Berbasis Web (KSTI407).

**Program Studi:** Teknologi Informasi  
**Fakultas:** Ilmu Komputer  
**Universitas:** Universitas Jember

### Daftar Anggota Kelompok

| No. | Nama Lengkap | NIM | Keterangan |
|---|---|---|---|
| 1 | Diego Valentino Augusta | 252410102108 | Pengembang Utama |
| 2 | Fajri Maulana | 252410102036 | Anggota Kelompok |
| 3 | Achmad Mahrusiy Mahfudz | 252410102092 | Anggota Kelompok |

### Keterangan Kontribusi

Proyek GarudaHub dikembangkan secara mandiri oleh **Diego Valentino Augusta** sebagai pengembang utama sekaligus penanggung jawab implementasi teknis aplikasi.

Pengerjaan mencakup perancangan ulang database relasional, migrasi sistem PHP Native ke Laravel dengan arsitektur MVC, implementasi Eloquent ORM, autentikasi pengguna, manajemen proyek, sistem bidding, pemilihan pemenang, pengujian otomatis, peningkatan keamanan, pengembangan antarmuka responsif, serta dokumentasi aplikasi.

Fajri Maulana dan Achmad Mahrusiy Mahfudz tercantum sebagai anggota Kelompok 5 untuk keperluan administrasi kelompok. Pencantuman anggota tidak dimaksudkan untuk menyatakan bahwa seluruh anggota memiliki kontribusi implementasi teknis yang sama.

Informasi ini dipertahankan sebagai dokumentasi proyek asal. Pengumpulan Mini Project menggunakan identitas individual sebagaimana tercantum pada bagian awal README.

## Version Control

GarudaHub menggunakan Git dan GitHub sebagai sistem version control.

Riwayat pengembangan mencakup:

- Perancangan database relasional.
- Implementasi model dan relasi Eloquent ORM.
- Implementasi autentikasi dan pembagian role.
- Implementasi CRUD proyek.
- Implementasi sistem bidding.
- Implementasi pemilihan pemenang.
- Penambahan fitur Rating Developer.
- Perbaikan keamanan dan validasi aplikasi.
- Penambahan pengujian otomatis.
- Penyempurnaan antarmuka.
- Penyusunan dokumentasi.

Source code dan riwayat pengembangan disalin dari repository proyek asal ke repository khusus Mini Project.

**Repository Mini Project:**

https://github.com/DiegoPrac/C_252410102108_Diego_Valentino_Augusta_GitHub_Mini_Project

**Repository Proyek Asal:**

https://github.com/DiegoPrac/garuda-hub-laravel

Repository asal tetap dipertahankan sebagai dokumentasi tugas sebelumnya.

## Catatan

- Repository ini berisi source code aplikasi Laravel.
- Aplikasi membutuhkan PHP dan database untuk dijalankan.
- File `.env` tidak disertakan karena berisi konfigurasi lokal dan informasi sensitif.
- Aplikasi telah dikembangkan, diuji, dan diimplementasikan pada hosting untuk demonstrasi.
- Pengembangan teknis utama dilakukan oleh Diego Valentino Augusta.
- Repository Mini Project merupakan salinan dari proyek GarudaHub sebelumnya.
- Dokumentasi dan riwayat commit tersedia untuk menunjukkan proses pengerjaan.

## Informasi Pengembang

**Diego Valentino Augusta**  
NIM: 252410102108  
Kelas: C  
Program Studi Teknologi Informasi  
Fakultas Ilmu Komputer  
Universitas Jember

GitHub: https://github.com/DiegoPrac

**Video Demonstrasi:**  
https://youtu.be/9-lb7UZj9KY

**Website GarudaHub:**  
https://garudahub-demo.my.id

**Repository Mini Project:**  
https://github.com/DiegoPrac/C_252410102108_Diego_Valentino_Augusta_GitHub_Mini_Project
