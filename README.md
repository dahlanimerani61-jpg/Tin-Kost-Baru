# Tin-Kost (CodeIgniter 4 + RBAC)

Sistem manajemen kost berbasis CodeIgniter 4, MySQL, dan Bootstrap 5 dengan Role-Based Access Control (`RoleFilter` untuk keamanan URL dan pengecekan `session()->get('user_role')` untuk tampilan UI).

## Setup Lokal
1. Jalankan `composer install`.
2. Salin file `env` menjadi `.env` dan atur koneksi database MySQL.
3. Impor file SQL database atau jalankan migrasi CI4.
4. Jalankan server lokal (`php spark serve` atau melalui XAMPP).

## Ringkasan Uji RBAC
- **admin**: akses penuh ke fitur manajemen.
- **penyewa**: pembatasan UI dan pemblokiran akses URL terlarang oleh `RoleFilter`.
