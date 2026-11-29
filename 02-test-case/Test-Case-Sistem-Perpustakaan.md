# DOKUMENTASI TEST CASE SISTEM INFORMASI PERPUSTAKAAN

## 1. Informasi Pengujian

| Keterangan | Detail |
|---|---|
| Nama Aplikasi | Sistem Informasi Perpustakaan |
| Framework | Laravel 8 |
| Jenis Pengujian | Integration Testing, System Testing, User Acceptance Testing |
| Versi Pengujian | V1 |
| Versi Perbaikan | V2 |
| Tujuan | Memastikan fungsi, integrasi, dan kualitas aplikasi berjalan sesuai kebutuhan |

## 2. Integration Testing (INT)

Integration Testing dilakukan untuk memastikan beberapa modul atau komponen aplikasi dapat bekerja sama dengan baik.

### 2.1 Daftar Test Case Integration Testing

| ID | Skenario Pengujian | Hasil yang Diharapkan | Status |
|---|---|---|---|
| INT-01 | Integrasi login petugas dengan halaman dashboard | Petugas berhasil login dan diarahkan ke dashboard | PASS |
| INT-02 | Integrasi login peminjam dengan halaman utama peminjam | Peminjam berhasil login dan diarahkan ke halaman sesuai hak akses | PASS |
| INT-03 | Integrasi data buku dengan katalog | Data buku yang tersimpan dapat ditampilkan pada katalog | PASS |
| INT-04 | Integrasi pengajuan peminjaman dengan halaman petugas | Pengajuan peminjaman dari peminjam dapat ditampilkan pada halaman petugas | PASS |
| INT-05 | Integrasi proses pengembalian dengan data transaksi | Proses pengembalian dapat diproses dan tercatat pada transaksi | PASS |

**Catatan:** Status PASS mengikuti hasil pengujian yang telah dilakukan. Pastikan setiap skenario memiliki evidence pendukung di folder `03-evidence`.

## 3. System Testing (SYS)

System Testing dilakukan untuk menguji aplikasi secara keseluruhan guna memastikan seluruh fungsi berjalan sesuai kebutuhan. Pengujian mencakup aspek fungsionalitas, keamanan, usability, dan performa.

### 3.1 Daftar Test Case System Testing

| ID | Skenario Pengujian | Hasil yang Diharapkan | Status V1 |
|---|---|---|---|
| SYS-01 | Menguji fungsi utama aplikasi perpustakaan | Fitur utama aplikasi dapat berjalan sesuai fungsinya | PASS |
| SYS-02 | Menguji keamanan dan hak akses pengguna | Pengguna hanya dapat mengakses halaman sesuai hak aksesnya | PASS |
| SYS-03 | Mengukur waktu respons aplikasi | Waktu respons rata-rata kurang dari 2 detik dan P95 kurang dari 3 detik | PARTIAL |
| SYS-04 | Menguji usability atau kemudahan penggunaan aplikasi | Pengguna dapat memahami navigasi dan menggunakan fitur aplikasi | Belum dikonfirmasi |
| SYS-05 | Menguji tampilan gambar sampul buku pada katalog | Gambar sampul buku dapat ditampilkan dengan baik | FAIL (DEF-003) |

**Catatan:**
- SYS-03 memperoleh rata-rata waktu respons 2,363 detik dan nilai tertinggi dari 10 sampel sebesar 2,47 detik. Rata-rata belum memenuhi target, sedangkan nilai tertinggi masih di bawah 3 detik.
- SYS-04 perlu dikonfirmasi berdasarkan hasil pengujian usability. 
- SYS-05 menemukan defect DEF-003 pada V1. Perbaikan dilakukan pada V2 dan berhasil melewati retest.

## 4. User Acceptance Testing (UAT)

User Acceptance Testing dilakukan untuk memastikan aplikasi Sistem Informasi Perpustakaan telah memenuhi kebutuhan pengguna dan dapat digunakan sesuai tujuan pengembangannya.

### 4.1 Kriteria Penerimaan (Acceptance Criteria)

**UAT-01: Login Pengguna**

- **Given:** Pengguna memiliki akun yang terdaftar.
- **When:** Pengguna memasukkan email dan password yang benar, kemudian menekan tombol login.
- **Then:** Pengguna berhasil masuk ke halaman sesuai hak aksesnya.

**UAT-02: Pencarian dan Melihat Katalog Buku**

- **Given:** Pengguna telah masuk ke aplikasi perpustakaan.
- **When:** Pengguna membuka halaman katalog buku.
- **Then:** Sistem menampilkan daftar buku beserta informasi yang tersedia.

**UAT-03: Pengajuan Peminjaman Buku**

- **Given:** Pengguna telah masuk dan memilih buku yang tersedia.
- **When:** Pengguna mengajukan peminjaman buku.
- **Then:** Sistem menyimpan pengajuan dan menampilkannya pada halaman petugas untuk diproses.

### 4.2 Hasil Pengujian UAT

| ID | Kriteria Pengujian | Hasil | Status |
|---|---|---|---|
| UAT-01 | Login pengguna | Sesuai harapan | PASS |
| UAT-02 | Melihat katalog buku | Sesuai harapan | PASS |
| UAT-03 | Pengajuan peminjaman buku | Sesuai harapan | PASS |

## 5. Kesimpulan

Dokumentasi test case ini mencakup Integration Testing (INT), System Testing (SYS), dan User Acceptance Testing (UAT). Hasil pengujian digunakan sebagai dasar evaluasi kualitas aplikasi Sistem Informasi Perpustakaan serta sebagai acuan perbaikan pada versi berikutnya.

