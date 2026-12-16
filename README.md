# Portal IKA SMANSA 277 Sinjai

Aplikasi web berbasis Laravel untuk pendataan profil alumni, verifikasi kode QR, dan publikasi informasi komunitas IKA SMANSA 277 Sinjai.

## Fitur Utama

- Pendaftaran dan pengelolaan profil alumni IKA SMANSA 277 Sinjai secara mandiri
- Pembuatan kode QR otomatis untuk rujukan dan verifikasi profil alumni
- Dasbor visualisasi statistik persebaran data alumni
- Manajemen publikasi berita dan informasi kegiatan komunitas

## Prasyarat Sistem

- PHP 8.2 atau lebih baru
- Composer 2
- Node.js 20 atau lebih baru dan npm
- MySQL 8.0 atau MariaDB 10.6 atau SQLite

## Langkah Instalasi

```bash
composer install
npm install
cp .env.example .env
php artisan key:generate
php artisan storage:link
php artisan migrate --seed
npm run build
```

## Perintah Operasional Utama

```bash
# Jalankan server pengembangan lokal
php artisan serve

# Jalankan kompilasi aset mode pengembangan
npm run dev

# Jalankan pengujian otomatis
composer test
```
