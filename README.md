# SIM-SARPRAS: Sistem Informasi Manajemen Sarana Prasarana Sekolah

**Nama:** Shafira M | **Kelas:** XI RPL | **Mata Pelajaran:** Pemrograman Web

## Deskripsi

SIM-SARPRAS adalah aplikasi web untuk mengelola sarana dan prasarana sekolah, terintegrasi dengan **pelaporan kerusakan** oleh siswa dan **berita acara** oleh guru atau petugas. Aplikasi memakai *Role-Based Access Control* (RBAC) dengan 4 role: **Admin**, **Petugas Sarpras**, **Guru**, dan **Murid (Siswa)**.



## Fitur Utama

- Login, session management, serta pengaturan profil dan logout untuk semua role.
- Registrasi mandiri khusus Murid (role otomatis `murid`).
- Dashboard analitik sarana: Total Sarana, Sarana Bermasalah (agregat laporan murid yang aktif), dan Sarana Dalam Perbaikan.
- CRUD Data Sarana, Kategori Sarana, dan Ruangan.
- Manajemen akun Petugas Sarpras dan Guru (khusus Admin).
- Pembuatan dan pengelolaan Berita Acara, termasuk cetak.
- Pelaporan kerusakan sarana oleh Murid dengan unggah bukti foto.
- Riwayat laporan dan pembaruan status (Pending, Dalam Perbaikan, Selesai, Ditolak).

## Matriks Hak Akses (RBAC)

| Menu / Fitur | Admin | Petugas Sarpras | Guru | Murid |
|---|---|---|---|---|
| Login & Session Management | Ya | Ya | Ya | Ya |
| Registrasi Akun Baru | Tidak | Tidak | Tidak | Ya (auto role Murid) |
| Dashboard Analitik Sarana | Full Access | Full Access | Tidak | Tidak |
| Kelola Data Sarana (CRUD) | Full Access | Full Access | Tidak | Tidak |
| Kelola Kategori Sarana (CRUD) | Full Access | Full Access | Tidak | Tidak |
| Kelola Data Ruangan (CRUD) | Full Access | Full Access | Tidak | Tidak |
| Kelola Petugas Sarana (User Sarpras) | Full Access | Tidak | Tidak | Tidak |
| Kelola Data Guru (User Guru) | Full Access | Tidak | Tidak | Tidak |
| Membuat & Kelola Berita Acara | Full Access | Full Access | Buat & View | Tidak |
| Input Laporan Sarana Kerusakan | Tidak | Tidak | Tidak | Ya (halaman utama) |
| View Riwayat Laporan Kerusakan | Monitoring status | Update status | Tidak | Ya (riwayat pribadi) |
| Pengaturan Profil & Logout | Ya | Ya | Ya | Ya |

Akses dibatasi di dua lapis: menu disembunyikan di tampilan dan rute dilindungi **middleware role**. Akses tanpa hak menghasilkan `403 Forbidden` atau redirect dengan pesan error.

## Alur Pengguna (Ringkas)

- **Admin:** login, masuk Dashboard, mengelola seluruh menu, serta menambah akun Guru (menu Data Guru) dan Petugas Sarpras (menu Petugas Sarana).
- **Petugas Sarpras:** login, masuk Dashboard, mengelola Sarana, Kategori, Ruangan, mengubah status laporan, dan mengelola Berita Acara. Tidak dapat mengakses menu Data Guru dan Petugas Sarana.
- **Guru:** login, masuk halaman Berita Acara, mengisi formulir (kerusakan, pemeliharaan, atau usulan penghapusan), serta melihat dan mencetak Berita Acara.
- **Murid:** register mandiri, masuk halaman Laporan Sarana, mengisi laporan (ruangan, sarana, jenis kerusakan, deskripsi, foto), memantau Riwayat Laporan, dan mengedit Profile.

## Skema Basis Data (MySQL / MariaDB)

```
users ──< laporan_sarana >── sarana >── kategori_sarana
  │              │              │
  │              └── ruangan ───┘
  └──< berita_acara >── sarana
```

### `users`
| Field | Tipe | Constraint |
|---|---|---|
| id | BIGINT | PK, Auto Increment |
| nama | VARCHAR(100) | NOT NULL |
| email | VARCHAR(100) | UNIQUE, NOT NULL |
| password | VARCHAR(255) | NOT NULL (hash) |
| role | ENUM | `admin`, `petugas_sarpras`, `guru`, `murid` |
| created_at / updated_at | TIMESTAMP | NULLABLE |

### `kategori_sarana`
| Field | Tipe | Constraint |
|---|---|---|
| id | BIGINT | PK, Auto Increment |
| nama_kategori | VARCHAR(100) | NOT NULL |
| deskripsi | TEXT | NULLABLE |

### `ruangan`
| Field | Tipe | Constraint |
|---|---|---|
| id | BIGINT | PK, Auto Increment |
| kode_ruangan | VARCHAR(50) | UNIQUE, NOT NULL |
| nama_ruangan | VARCHAR(100) | NOT NULL |
| lokasi | VARCHAR(100) | NULLABLE |

### `sarana`
| Field | Tipe | Constraint |
|---|---|---|
| id | BIGINT | PK, Auto Increment |
| kode_sarana | VARCHAR(50) | UNIQUE, NOT NULL |
| nama_sarana | VARCHAR(150) | NOT NULL |
| id_kategori | BIGINT | FK `kategori_sarana.id` |
| id_ruangan | BIGINT | FK `ruangan.id` |
| kondisi | ENUM | `baik`, `rusak_ringan`, `rusak_berat` |
| status_perbaikan | ENUM | `normal`, `dalam_perbaikan` |
| jumlah | INT | DEFAULT 1 |

### `laporan_sarana`
| Field | Tipe | Constraint |
|---|---|---|
| id | BIGINT | PK, Auto Increment |
| id_murid | BIGINT | FK `users.id` |
| id_sarana | BIGINT | FK `sarana.id` |
| id_ruangan | BIGINT | FK `ruangan.id` |
| deskripsi_kerusakan | TEXT | NOT NULL |
| foto | VARCHAR(255) | NULLABLE |
| status | ENUM | `pending`, `dalam_perbaikan`, `selesai`, `ditolak` |
| tanggal_laporan | DATETIME | DEFAULT CURRENT_TIMESTAMP |

### `berita_acara`
| Field | Tipe | Constraint |
|---|---|---|
| id | BIGINT | PK, Auto Increment |
| no_berita_acara | VARCHAR(100) | UNIQUE, NOT NULL |
| id_user_pembuat | BIGINT | FK `users.id` |
| id_sarana | BIGINT | FK `sarana.id` |
| jenis_tindakan | ENUM | `perbaikan`, `pemeliharaan`, `penghapusan` |
| keterangan | TEXT | NOT NULL |
| tanggal | DATE | NOT NULL |

## Cara Menjalankan

```bash
git clone https://github.com/[username]/sim-sarpras.git
cd sim-sarpras
composer install
cp .env.example .env
php artisan key:generate
# atur koneksi database di .env, lalu:
php artisan migrate:fresh --seed
php artisan storage:link
php artisan serve
```

Akun uji (dari seeder): `admin@example.com` / `password`

## Pengujian Blackbox

| Skenario | Langkah Uji | Hasil yang Diharapkan | Status |
|---|---|---|---|
| Login Admin & Pengaturan User | Login sebagai Admin, buka menu Petugas Sarana & Data Guru, tambah user baru | User baru tersimpan dan dapat dipakai login | [ ] Pass [ ] Fail |
| Otorisasi Petugas Sarana | Login sebagai Petugas Sarpras, akses URL manajemen data guru | Akses ditolak (403 Forbidden) / redirect dengan pesan error | [ ] Pass [ ] Fail |
| Pembuatan Berita Acara oleh Guru | Login Guru, isi form Berita Acara perbaikan sarana, simpan | Data tersimpan dan tampil di list Berita Acara | [ ] Pass [ ] Fail |
| Registrasi & Laporan Murid | Register murid baru, otomatis diarahkan ke Halaman Laporan, kirim laporan | Laporan terkirim, masuk Riwayat Laporan, statistik Dashboard Admin naik | [ ] Pass [ ] Fail |
| Perubahan Status Laporan & Dashboard | Petugas mengubah status laporan menjadi "Dalam Perbaikan" | Angka "Dalam Perbaikan" di Dashboard bertambah otomatis | [ ] Pass [ ] Fail |

## Screenshot

| Halaman | Gambar |
|---|---|
| Login | ![Login](docs/login.png) |
| Dashboard Admin | ![Dashboard](docs/dashboard.png) |
| Laporan Murid | ![Laporan](docs/laporan.png) |
| Berita Acara | ![Berita Acara](docs/berita-acara.png) |