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
| SYS-04 | Menguji usability atau kemudahan penggunaan aplikasi | 3 dari 3 pengguna berhasil mengajukan peminjaman tanpa bantuan dalam waktu kurang dari 2 menit | PASS |
| SYS-05 | Menguji tampilan gambar sampul buku pada katalog | Gambar sampul buku dapat ditampilkan dengan baik | FAIL (DEF-003) |

**Catatan Hasil Pengujian SYS-03:**

Berdasarkan pengukuran terhadap 10 sampel waktu respons, diperoleh rata-rata waktu respons sebesar 2,363 detik. Hasil tersebut belum memenuhi target kurang dari 2 detik. Sementara itu, waktu respons terbesar adalah 2,47 detik dan masih memenuhi target P95 kurang dari 3 detik. Oleh karena itu, status pengujian SYS-03 adalah PARTIAL.

**Catatan Hasil Pengujian SYS-04:**

Pengujian usability dilakukan terhadap 3 pengguna yang bukan anggota tim pengembang dan belum pernah menggunakan aplikasi sebelumnya. Hasil pengujian menunjukkan bahwa seluruh pengguna (3 dari 3 pengguna) berhasil mengajukan peminjaman buku tanpa bantuan dalam waktu kurang dari 2 menit. Dengan demikian, pengujian SYS-04 memperoleh status PASS.

**Catatan Hasil Pengujian SYS-05:**

Pada pengujian versi V1, gambar sampul buku tidak tampil dengan baik pada katalog sehingga pengujian memperoleh status FAIL dengan kode defect DEF-003. Setelah dilakukan perbaikan pada versi V2, gambar sampul buku berhasil ditampilkan dan pengujian ulang memperoleh status PASS.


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

**Catatan:** Seluruh skenario UAT telah diuji dan memperoleh status PASS. Pengujian mencakup login pengguna, melihat katalog buku, dan pengajuan peminjaman buku. Bukti pengujian tersedia pada folder `03-evidence`.

## 5. Rekapitulasi Hasil Pengujian

| Jenis Pengujian | Jumlah Test Case | PASS | PARTIAL | FAIL |
|---|---:|---:|---:|---:|
| Integration Testing (INT) | 5 | 5 | 0 | 0 |
| System Testing (SYS) | 5 | 3 | 1 | 1 |
| User Acceptance Testing (UAT) | 3 | 3 | 0 | 0 |
| **Total** | **13** | **11** | **1** | **1** |

**Catatan:** Rekapitulasi ini menunjukkan hasil pengujian versi V1. Pada versi V2, defect DEF-003 telah diperbaiki dan berhasil melewati pengujian ulang.

## 6. Kesimpulan

Berdasarkan hasil pengujian, Sistem Informasi Perpustakaan telah melalui Integration Testing (INT), System Testing (SYS), dan User Acceptance Testing (UAT). Pada versi V1, sebanyak 11 dari 13 test case memperoleh status PASS, 1 PARTIAL, dan 1 FAIL.

Hasil pengujian menunjukkan bahwa sebagian besar fungsi utama aplikasi telah berjalan sesuai harapan. Namun, masih terdapat kekurangan pada aspek waktu respons rata-rata dan tampilan gambar sampul buku. Defect pada tampilan gambar sampul buku telah diperbaiki pada versi V2 dan berhasil melewati pengujian ulang.

Pengujian usability juga menunjukkan hasil yang baik, yaitu 3 dari 3 pengguna berhasil mengajukan peminjaman tanpa bantuan dalam waktu kurang dari 2 menit.

Dengan demikian, dokumentasi test case ini menjadi dasar evaluasi kualitas aplikasi dan bukti pelaksanaan pengujian sebelum aplikasi diterapkan.
