# Poliklinik App

Aplikasi web untuk mengelola kunjungan pasien di poliklinik. Pasien memilih jadwal dan mendapatkan nomor antrean. Dokter kemudian mencatat hasil pemeriksaan, obat, dan biaya yang bisa dilihat pasien melalui riwayat pendaftaran.

## Fitur per peran

| Peran | Fitur |
| --- | --- |
| Admin | Mengelola poli, dokter, pasien, obat, dan stok obat. Mengekspor data dokter, pasien, dan obat ke Excel atau PDF. |
| Dokter | Mengatur jadwal praktik, melihat antrean, mencatat pemeriksaan dan obat, serta meninjau riwayat pasien. |
| Pasien | Membuat akun, mendaftar ke poli, menyampaikan keluhan, melihat nomor antrean, dan membuka detail hasil pemeriksaan. |

Semua pengguna dapat mengganti kata sandi melalui halaman profil.

## Instalasi lokal

Proyek ini menggunakan Laravel 13, Blade, Tailwind CSS 4, daisyUI 5, dan Vite 8. Panduan berikut menggunakan Windows dan PowerShell. Pilih **satu** database pada langkah 4.

- **MySQL** cocok jika kamu menggunakan Laragon dan ingin melihat tabel melalui HeidiSQL atau phpMyAdmin.
- **SQLite** adalah pilihan bawaan [`.env.example`](.env.example). Seluruh data tersimpan dalam satu file tanpa perlu menjalankan server database.

Jika proyek sudah berjalan dan kamu hanya ingin membukanya kembali, langsung ke [Menjalankan kembali proyek](#menjalankan-kembali-proyek).

### 1. Pasang dan periksa perangkat pengembangan

1. Pasang [Git](https://git-scm.com/downloads) untuk mengunduh repositori. Lewati jika kamu sudah punya folder proyek.
2. Siapkan PHP 64-bit versi 8.4.1 atau lebih baru sesuai dependensi di `composer.lock`. Di Windows, kamu bisa memakai [Laragon](https://laragon.org/download/) untuk menjalankan PHP dan MySQL. Buka terminal Laragon agar perintah memakai versi PHP yang dipilih.
3. Pasang [Composer 2](https://getcomposer.org/download/). Jika diminta memilih `php.exe`, gunakan versi PHP yang sama dengan terminal.
4. Pasang [Node.js](https://nodejs.org/en/download) 22.12 atau lebih baru beserta npm. Buka ulang terminal setelah instalasi.
5. Periksa versi dan ekstensi yang tersedia.

```powershell
git --version
php -v
php --ini
php -m
composer --version
node -v
npm -v
```

Periksa apakah daftar modul PHP memuat `curl`, `fileinfo`, `gd`, `intl`, `mbstring`, `openssl`, dan `zip`. MySQL memerlukan `pdo_mysql`. SQLite dan tes otomatis memerlukan `pdo_sqlite`.

Jika ada ekstensi yang belum aktif di Windows, buka file yang ditunjukkan oleh **Loaded Configuration File** pada hasil `php --ini`. Hapus tanda `;` di awal baris ekstensi yang diperlukan, misalnya `extension=pdo_mysql` atau `extension=pdo_sqlite`. Simpan, jalankan kembali `php -m`, lalu mulai ulang server PHP jika sedang berjalan.

### 2. Unduh proyek dan pasang dependensi

Jika belum punya proyek, buka terminal di folder tempat kamu ingin menyimpan proyek, lalu jalankan perintah berikut.

```powershell
git clone https://github.com/1manueltp/poliklinik-app.git
cd poliklinik-app
```

Jika sudah punya salinan proyek, buka terminal langsung di folder yang berisi `artisan`, `composer.json`, dan `package.json`. Jalankan semua perintah berikutnya dari folder tersebut.

```powershell
composer install
composer check-platform-reqs
npm ci
```

Composer memasang pustaka PHP ke `vendor` dan memeriksa kebutuhan PHP. Perintah `npm ci` memasang ulang dependensi antarmuka ke `node_modules` sesuai `package-lock.json`. Selesaikan galat instalasi sebelum melanjutkan.

### 3. Siapkan konfigurasi aplikasi

Buat `.env` dari contoh tanpa menimpa file yang sudah ada.

```powershell
php -r "file_exists('.env') || copy('.env.example', '.env');"
```

Buka `.env` di editor. Jika `APP_KEY=` masih kosong, buat kunci aplikasi dengan perintah berikut.

```powershell
php artisan key:generate
```

Pastikan nilai `APP_KEY` sudah terisi. Pertahankan kunci lama pada instalasi yang sudah berjalan. Simpan kata sandi dan kunci hanya di `.env` lokal dan jangan unggah file tersebut ke Git.

### 4A. Siapkan MySQL dengan Laragon

1. Jalankan MySQL dari Laragon. Pastikan layanan aktif dan catat port yang digunakan. Contoh di bawah memakai port `3306`.
2. Buka HeidiSQL atau phpMyAdmin, lalu masuk dengan akun MySQL lokal yang memiliki izin membuat database.
3. Buka tab **Query** di HeidiSQL atau **SQL** di phpMyAdmin. Jalankan perintah berikut untuk membuat database kosong. Jika nama ini sudah dipakai untuk data lain, pilih nama baru dan sesuaikan `DB_DATABASE` di langkah berikutnya.

```sql
CREATE DATABASE poliklinik_app
  CHARACTER SET utf8mb4
  COLLATE utf8mb4_unicode_ci;
```

4. Di `.env`, ganti `DB_CONNECTION=sqlite` dan hapus tanda `#` di awal baris konfigurasi MySQL. Pastikan setiap variabel hanya memiliki satu baris aktif.

```dotenv
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=poliklinik_app
DB_USERNAME=root
DB_PASSWORD=
```

5. Sesuaikan port, nama pengguna, dan kata sandi dengan akun MySQL lokal yang memiliki akses ke database tadi. Contoh di atas hanya berlaku jika akun lokal bernama `root` dan kata sandinya kosong. Kredensial ini berbeda dari akun demo aplikasi.
6. Simpan `.env`, biarkan MySQL berjalan, lalu langsung ke langkah 5. Laravel membuat tabel melalui migrasi sehingga kamu tidak perlu mengimpor file SQL.

### 4B. Siapkan SQLite

Lewati bagian ini jika sudah memilih MySQL.

1. Di `.env`, atur `DB_CONNECTION=sqlite`. Hapus atau beri tanda `#` di awal baris `DB_DATABASE` dan `DB_URL` jika ada agar Laravel menggunakan lokasi file bawaan. Simpan perubahan.
2. Buat file database jika belum ada, lalu periksa lokasinya.

```powershell
php -r "file_exists('database/database.sqlite') || touch('database/database.sqlite');"
Get-Item .\database\database.sqlite
```

3. Pastikan file `database.sqlite` muncul. Ukuran nol byte wajar sebelum migrasi pertama. Pastikan PHP dapat menulis ke folder `database` dan file tersebut.

### 5. Buat tabel dan akun demo

Setelah menyimpan pilihan database, bersihkan konfigurasi lama dan periksa koneksi yang dipilih Laravel.

```powershell
php artisan config:clear
php artisan about --only=drivers
```

Periksa bagian **Drivers**. Nilai **Database** harus sesuai dengan pilihanmu, yaitu `mysql` atau `sqlite`. Cocokkan juga nama database atau lokasi file di `.env` sebelum melanjutkan.

Untuk **database baru yang kosong**, jalankan migrasi dan isi akun demo.

```powershell
php artisan migrate --seed
php artisan migrate:status
```

Semua migrasi seharusnya berstatus `Ran`. [Migrasi](database/migrations) membuat tabel aplikasi seperti `users`, `poli`, `jadwal_periksa`, `daftar_poli`, `periksa`, `obat`, dan `detail_periksa`. Seeder menambahkan tiga [akun demo](#akun-demo).

Jika memakai MySQL, muat ulang daftar tabel di HeidiSQL atau phpMyAdmin. Pilih database proyek lalu jalankan kueri berikut untuk memeriksa akun.

```sql
SELECT nama, email, role FROM users ORDER BY id;
```

Jika memakai SQLite, kamu bisa memeriksa akun dengan mencoba masuk pada langkah 6.

**Jika database sudah berisi data**, cadangkan terlebih dahulu. Gunakan `php artisan migrate` untuk menerapkan migrasi yang belum berjalan. Hindari menjalankan ulang seeder karena email akun demo bisa duplikat. Perintah `migrate:fresh` menghapus seluruh tabel.

### 6. Bangun antarmuka dan jalankan aplikasi

```powershell
npm run build
php artisan serve
```

Biarkan terminal tetap terbuka. Buka [halaman masuk](http://127.0.0.1:8000/login) atau tambahkan `/login` ke alamat yang ditampilkan terminal jika port berbeda. Masuk dengan [akun admin](#akun-demo). Jika dasbor admin terbuka, lanjutkan ke [contoh kunjungan](#mencoba-satu-kunjungan) untuk menguji alur lengkap.

## Menjalankan kembali proyek

1. Nyalakan layanan MySQL jika memakai MySQL.
2. Dari folder proyek, jalankan `php artisan serve`. Jika sedang mengubah tampilan, jalankan juga `npm run dev` di terminal kedua agar Vite memuat perubahan secara otomatis.
3. Buka alamat yang ditampilkan server. Tekan `Ctrl+C` di masing-masing terminal untuk menghentikan proses.

Tidak perlu membuat ulang database, kunci aplikasi, atau akun demo setiap kali menjalankan proyek.

## Kendala instalasi

| Pesan atau gejala | Langkah pemeriksaan |
| --- | --- |
| `could not find driver` | Periksa `php --ini` dan `php -m` seperti pada langkah 1. Aktifkan driver sesuai koneksi yang disebut dalam pesan galat. |
| `Connection refused` | Pastikan MySQL berjalan dan cocokkan `DB_HOST` serta `DB_PORT` dengan server lokal. |
| `Access denied for user` | Periksa nama pengguna, kata sandi, serta hak akses MySQL ke database proyek. |
| `Unknown database` | Cocokkan `DB_DATABASE` dengan nama database yang dibuat pada langkah 4A. |
| Tabel `sessions` atau `users` belum ada | Jalankan `php artisan migrate:status` dan periksa apakah migrasi pada langkah 5 sudah selesai di database yang benar. |
| `Vite manifest not found` | Pastikan `npm ci` berhasil, lalu jalankan `npm run build` dari folder proyek. |
| PowerShell gagal menjalankan `npm.ps1` | Gunakan `npm.cmd` untuk perintah npm, misalnya `npm.cmd ci` dan `npm.cmd run build`. |

Setelah mengubah `.env`, jalankan `php artisan config:clear` dan mulai ulang `php artisan serve`.

## Akun demo

[`UserSeeder`](database/seeders/UserSeeder.php) membuat tiga akun untuk pengujian lokal. Jangan gunakan akun ini di produksi. Menjalankan seeder lagi pada database yang sama dapat memicu galat email duplikat.

| Peran | Email | Kata sandi |
| --- | --- | --- |
| Admin | `admin@gmail.com` | `admin` |
| Dokter | `dokter@gmail.com` | `dokter` |
| Pasien | `pasien@gmail.com` | `pasien` |

## Mencoba satu kunjungan

Seeder hanya membuat akun. Dokter demo belum terhubung ke poli, sehingga jadwalnya belum bisa dipilih pasien.

1. **Admin** membuat poli, misalnya Poli Umum. Edit data dokter demo, lengkapi kolom wajib, lalu pilih poli tersebut. Tambahkan obat beserta harga dan stoknya.
2. **Dokter** membuat jadwal periksa dengan menentukan hari, jam mulai, dan jam selesai.
3. **Pasien** memilih poli dan jadwal dokter, mengisi keluhan, lalu mengirim pendaftaran. Nomor antrean muncul setelah pendaftaran berhasil.
4. **Dokter** membuka antrean pasien, memilih pasien yang terdaftar, mengisi hasil pemeriksaan dan obat, lalu menyimpan pemeriksaan.
5. **Pasien** membuka riwayat pendaftaran dan memilih kunjungan tadi untuk melihat catatan, obat, dan biaya. Detail tersedia setelah dokter menyimpan pemeriksaan.

## Pengujian

```sh
php artisan test
```

[`phpunit.xml`](phpunit.xml) mengatur SQLite dalam memori untuk pengujian. [Tes fitur](tests/Feature/CapstoneFeaturesTest.php) mencakup riwayat pendaftaran, stok obat, ekspor Excel dan PDF, serta perubahan kata sandi untuk ketiga peran.
