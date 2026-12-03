# Kanban Project Management (CodeIgniter 3)

Aplikasi manajemen proyek bergaya Kanban berbasis CodeIgniter 3 dan MySQL/MariaDB.

## Fitur Utama

- Daftar dan pembuatan proyek (`/kanban`)
- Tampilan papan Kanban per proyek dan pengelolaan tugas (`/kanban/view/{project_id}`)

## Struktur Utama

- `application/controllers/Kanban.php` — Controller utama proyek dan tugas Kanban
- `kanban_app.sql` — Skema dan data awal database `kanban_app`

## Cara Menjalankan

1. Buat database MySQL/MariaDB bernama `kanban_app` dan impor `kanban_app.sql`.
2. Sesuaikan konfigurasi database di `application/config/database.php` serta `base_url` di `application/config/config.php`.
3. Sajikan proyek melalui Apache/XAMPP dan akses endpoint `/kanban`.
