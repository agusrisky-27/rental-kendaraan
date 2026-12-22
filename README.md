# Rental Kendaraan API

REST API untuk mengelola rental kendaraan: user, kendaraan, pelanggan, transaksi sewa, pembayaran, dan pengembalian. Dibuat dengan PHP, Doctrine ORM, MySQL, dan JWT.

## Kebutuhan

- PHP 8.2 atau lebih baru dengan ekstensi `pdo_mysql`
- MySQL atau MariaDB, misalnya dari XAMPP
- Composer (hanya bila ingin memasang ulang dependensi, karena folder `vendor/` sudah ada di repo)

## Instalasi

1. Clone repo ini.

   ```bash
   git clone https://github.com/agusrisky-27/rental-kendaraan.git
   cd rental-kendaraan
   ```

2. Nyalakan MySQL, lalu buat database kosong.

   ```sql
   CREATE DATABASE rental_kendaraan CHARACTER SET utf8mb4;
   ```

3. Sesuaikan `config/database.php` bila host, user, atau password MySQL berbeda. Bawaannya `127.0.0.1`, user `root`, tanpa password.

4. Isi environment variable `JWT_SECRET` dengan kunci acak milik sendiri, minimal 32 karakter. Tanpa kunci ini API berhenti dengan pesan error.

   Buat kuncinya sekali saja, lalu simpan di tempat aman:

   ```bash
   openssl rand -hex 32
   ```

   Pasang di terminal yang akan menjalankan server.

   ```bash
   export JWT_SECRET="kunci-hasil-perintah-di-atas"
   ```

   Di Windows PowerShell:

   ```powershell
   $env:JWT_SECRET = "kunci-hasil-perintah-di-atas"
   ```

   Kalau memakai Apache (misalnya XAMPP), tulis `SetEnv JWT_SECRET "..."` di konfigurasi Apache di luar folder repo, lalu nyalakan ulang Apache. Jangan commit kunci ini. Kalau kuncinya diganti, semua user harus login ulang.

5. Jalankan server.

   ```bash
   php -S 127.0.0.1:8000 -t public public/index.php
   ```

API tersedia di `http://127.0.0.1:8000/api`. Tabel dibuat otomatis saat permintaan pertama masuk.

## Membuat admin pertama

Setiap akun baru memiliki role `staff`. Daftarkan akun lebih dulu:

```bash
curl -X POST http://127.0.0.1:8000/api/register \
  -H "Content-Type: application/json" \
  -d '{"nama":"Admin","email":"admin@example.com","password":"ganti-password-ini"}'
```

Lalu ubah role akun itu lewat MySQL:

```sql
UPDATE users SET role = 'admin' WHERE email = 'admin@example.com';
```

Login setelah role diubah, karena role tersimpan di dalam token. Admin berikutnya bisa diatur lewat `PUT /api/users/{id}`.

## Memakai token

`POST /api/login` dengan `email` dan `password` mengembalikan token yang berlaku 24 jam. Kirim token itu di setiap permintaan lain:

```
Authorization: Bearer TOKEN
```

## Daftar endpoint

| Method | Path | Akses |
|---|---|---|
| POST | `/api/register` | Semua |
| POST | `/api/login` | Semua |
| GET | `/api/users`, `/api/users/{id}` | Admin |
| PUT, DELETE | `/api/users/{id}` | Admin |
| GET | `/api/kendaraan`, `/api/kendaraan/{id}` | Login |
| POST | `/api/kendaraan` | Admin |
| PUT, DELETE | `/api/kendaraan/{id}` | Admin |
| GET, POST | `/api/pelanggan` | Login |
| GET, PUT, DELETE | `/api/pelanggan/{id}` | Login |
| GET, POST | `/api/transaksi` | Login |
| GET, PUT | `/api/transaksi/{id}` | Login |
| POST, PUT | `/api/transaksi/{id}/kembalikan` | Login |
| GET, POST | `/api/pembayaran` | Login |
| GET | `/api/pembayaran/{id}` | Login |
| GET, POST | `/api/pengembalian` | Login |

## Contoh transaksi

```json
{
  "id_pelanggan": 1,
  "id_kendaraan": 1,
  "tanggal_sewa": "2026-12-10",
  "tanggal_kembali": "2026-12-13"
}
```

Lama sewa dan total harga dihitung otomatis dari tanggal dan harga sewa per hari.

## Struktur folder

- `public/`: pintu masuk aplikasi
- `routes/`: daftar route
- `src/Controller/`: logika tiap endpoint
- `src/Entity/`: tabel database dalam bentuk class Doctrine
- `config/`: koneksi database dan pembacaan `JWT_SECRET`
