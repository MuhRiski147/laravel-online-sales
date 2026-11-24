# Laravel Online Sales

Aplikasi praktikum penjualan online (Admin dan Pelanggan) berbasis Laravel 13.

## Kebutuhan

- PHP 8.3 atau lebih baru
- Composer
- MySQL / MariaDB
- Git

## Instalasi

1. Clone repositori dan masuk ke folder proyek:

~~~bash
git clone <url-repository> laravel-online-sales
cd laravel-online-sales
~~~

2. Instal dependensi dan salin file konfigurasi lingkungan:

~~~bash
composer install
copy .env.example .env
php artisan key:generate
~~~

*(Untuk pengguna Linux/macOS, gunakan `cp .env.example .env`.)*

3. Buat database `laravel_online_sales` di MySQL/MariaDB, lalu sesuaikan konfigurasi `DB_*` pada file `.env`.

4. Jalankan migrasi, seeder, symbolic link storage, dan server lokal:

~~~bash
php artisan migrate --seed
php artisan storage:link
php artisan serve
~~~

> **Catatan:** Pastikan file `public/css/store.css` sudah tersedia agar tampilan antarmuka termuat dengan benar.

## Akun Latihan

- **Admin:** `admin@example.com` / `Admin12345!`
- **Pelanggan:** daftar melalui halaman `/register`

## Pengujian

Ikuti checklist pengujian fungsional pada sub-bab **M8.4** di modul praktikum.