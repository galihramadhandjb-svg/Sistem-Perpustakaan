# Sistem Informasi Perpustakaan

## 1. Deskripsi Proyek

Sistem Informasi Perpustakaan merupakan aplikasi berbasis web yang digunakan untuk membantu proses pengelolaan data buku, kategori, anggota, peminjaman, dan pengembalian buku.

Proyek ini dibuat sebagai bagian dari tugas mata kuliah **Testing dan Implementasi Sistem** dengan fokus pada pengujian kualitas aplikasi, pencatatan defect, perbaikan sistem, serta evaluasi kesiapan implementasi.

## 2. Informasi Proyek

| Keterangan | Informasi |
|---|---|
| Nama Aplikasi | Sistem Informasi Perpustakaan |
| Framework | Laravel 8 |
| Bahasa Pemrograman | PHP |
| Database | MySQL |
| Mata Kuliah | Testing dan Implementasi Sistem |
| Semester | V |

### Anggota Kelompok

| No. | Nama | Peran |
|---|---|---|
| 1 | Galih Ramadhan | Owner |
| 2 | Rizky Wahyu Saputri | Dokumentasi |
| 3 | Zumaini Ayu Safitri | Tester |
| 4 | Alifa Nailatul Kamila | Stakeholder |
| 5 | Liza Hanim | Project Lead |
| 6 | Razib Aydin Yasir | Test Planner |

## 3. Fitur Aplikasi

- Autentikasi Admin, Petugas, dan Peminjam.
- Pengelolaan kategori buku.
- Pengelolaan data buku.
- Pengelolaan data penerbit.
- Pengelolaan data rak.
- Pengajuan peminjaman buku.
- Pembatalan peminjaman.
- Pengelolaan transaksi peminjaman dan pengembalian.
- Menampilkan grafik.

## 4. Versi Aplikasi

Proyek ini menggunakan dua versi aplikasi:

- **V1:** Versi awal yang digunakan sebagai dasar pengujian dan identifikasi defect.
- **V2:** Versi hasil perbaikan yang digunakan untuk pengujian ulang (retest) dan pemeriksaan hasil perbaikan.

## 5. Dokumentasi Pengujian

Dokumentasi proyek disusun dalam beberapa folder berikut:

| Folder/File | Keterangan |
|---|---|
| `01-test-plan/` | Perencanaan pengujian sistem |
| `02-test-case/` | Dokumentasi test case |
| `03-evidence/` | Bukti pengujian berupa screenshot |
| `04-defect-log/` | Pencatatan defect dan hasil perbaikan |
| `05-laporan/` | Laporan kesiapan implementasi dan panduan penggunaan |
| `06-metrik/` | Pengukuran KPI dan evaluasi kualitas sistem |
| `07-refleksi/` | Refleksi kegiatan pengujian |
| `README.md` | Informasi dan panduan repository |

### Dokumen Pendukung

- `05-laporan/laporan-akhir.md` – Laporan akhir pengujian sistem.
- `05-laporan/implementation-readiness-report.md` – Laporan kesiapan implementasi.
- `05-laporan/impact-analysis-regression.md` – Analisis dampak dan hasil regression testing.
- `05-laporan/user-guide.md` – Panduan penggunaan sistem.
- `05-laporan/panduan-penggunaan-web.md` – Panduan penggunaan aplikasi berbasis web.
- `06-metrik/kpi-dashboard.md` – Dashboard hasil pengukuran KPI.
- `06-metrik/quality-checklist.md` – Checklist evaluasi kualitas ISO/IEC 25010.
- `07-refleksi/refleksi-gibbs.md` – Refleksi kegiatan pengujian.

### Bukti Pengujian

Bukti pengujian Integration Testing (INT), System Testing (SYS), dan User Acceptance Testing (UAT) disimpan dalam folder `03-evidence/`.

Bukti Regression Testing (REG-01 sampai REG-05) juga tersedia pada folder `03-evidence/REGRESSION-TESTING/`.

Panduan penggunaan aplikasi tersedia pada:

`05-laporan/user-guide.md`

Bukti pengujian Integration Testing (INT), System Testing (SYS), dan User Acceptance Testing (UAT) disimpan dalam folder `03-evidence/`.

Panduan penggunaan aplikasi tersedia pada:

`05-laporan/user-guide.md`

## 6. Hasil Pengujian dan Perbaikan

Selama pengujian V1 ditemukan tiga defect utama:

1. Kategori religi dan biografi tidak memiliki data buku.
2. Pengajuan peminjaman tidak dapat dibatalkan.
3. Gambar sampul buku tidak tampil.

Ketiga defect tersebut telah diperbaiki pada V2 dan berhasil melewati pengujian ulang.

Pengujian performa juga dilakukan untuk mengevaluasi waktu respons aplikasi.

## 7. Instalasi Aplikasi

### Persyaratan

- PHP
- Composer
- MySQL
- XAMPP atau web server sejenis

### Langkah Instalasi

1. Clone repository:

```bash
git clone https://github.com/galihramadhandjb-svg/Sistem-Perpustakaan.git
```

2. Masuk ke folder proyek.

3. Install dependency:

```bash
composer install
```

4. Salin file `.env.example` menjadi `.env`.

5. Buat database dengan nama:

```text
perpustakaan_laravel_8
```

6. Sesuaikan konfigurasi database pada file `.env`.

7. Generate application key:

```bash
php artisan key:generate
```

8. Jalankan migration dan seeder:

```bash
php artisan migrate --seed
```

9. Buat storage link:

```bash
php artisan storage:link
```

10. Jalankan aplikasi:

```bash
php artisan serve
```

11. Buka aplikasi melalui browser pada alamat:

```text
http://127.0.0.1:8000
```

## 8. Repository

Repository GitHub:

https://github.com/galihramadhandjb-svg/Sistem-Perpustakaan

## 9. Sumber Aplikasi

Aplikasi awal dikembangkan berdasarkan repository milik Musyahya:

https://github.com/musyahya/laravel8_perpustakaan

Kredit diberikan kepada pengembang asli atas aplikasi dasar yang digunakan dalam proyek ini.