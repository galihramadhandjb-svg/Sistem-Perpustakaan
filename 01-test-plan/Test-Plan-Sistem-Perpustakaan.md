# TEST PLAN
## Sistem Informasi Perpustakaan

### 1. Identitas Proyek

| Keterangan | Detail |
|---|---|
| Nama Aplikasi | Sistem Informasi Perpustakaan |
| Jenis Aplikasi | Aplikasi berbasis web |
| Framework | Laravel 8 |
| Lingkungan Pengujian | Lokal |
| Alamat Aplikasi | http://127.0.0.1:8000 |
| Tanggal Pengujian | 27 November 2026 |
| Versi Aplikasi | V1 dan V2 |
| Peran Pengguna | Peminjam, Petugas, Admin |

### 2. Tujuan Pengujian

Pengujian dilakukan untuk memastikan Sistem Informasi Perpustakaan berjalan sesuai kebutuhan pengguna, memiliki fungsi yang benar, dan siap digunakan.

Tujuan pengujian meliputi:
1. Memastikan proses login, logout, dan registrasi berjalan dengan baik.
2. Memastikan peminjam dapat mencari buku dan mengajukan peminjaman.
3. Memastikan petugas dapat memproses peminjaman dan pengembalian.
4. Memastikan admin dapat mengelola pengguna dan melihat dashboard serta grafik transaksi.
5. Memastikan perubahan stok buku berjalan sesuai transaksi.
6. Memastikan hak akses setiap peran berjalan dengan benar.
7. Memastikan perbaikan pada V2 tidak merusak fitur yang sudah berjalan pada V1.

### 3. Ruang Lingkup Pengujian

Pengujian mencakup fitur-fitur berikut:

| No. | Modul | Fitur yang Diuji |
|---|---|---|
| 1 | Autentikasi | Login, logout, register |
| 2 | Katalog Buku | Pencarian, kategori, detail buku |
| 3 | Keranjang | Menambah buku, menghapus buku, batas maksimal 2 buku |
| 4 | Peminjaman | Mengisi tanggal pinjam dan mengajukan peminjaman |
| 5 | Pembatalan Pengajuan | Membatalkan pengajuan berstatus Menunggu (V2) |
| 6 | Transaksi | Filter transaksi, pencarian kode pinjam, proses pinjam dan kembali |
| 7 | Data Master | Menambah, melihat, mengedit, dan menghapus buku |
| 8 | Dashboard | Ringkasan data perpustakaan |
| 9 | Manajemen User | Mengelola admin, petugas, dan peminjam |
| 10 | Chart | Grafik transaksi selesai berdasarkan tanggal dan bulan |
| 11 | Hak Akses | Pembatasan halaman sesuai peran pengguna |
| 12 | Stok dan Denda | Perubahan stok dan pemeriksaan denda |

### 4. Metode Pengujian

Metode yang digunakan:

1. **Functional Testing:** Memastikan setiap fitur bekerja sesuai fungsinya.
2. **Integration Testing:** Memastikan hubungan antarfitur berjalan dengan benar, seperti peminjaman yang terhubung dengan transaksi dan stok buku.
3. **System Testing:** Menguji keseluruhan aplikasi sebagai satu sistem.
4. **User Acceptance Testing (UAT):** Memastikan aplikasi dapat digunakan sesuai kebutuhan peminjam, petugas, dan admin.
5. **Regression Testing:** Menguji kembali fitur lama setelah dilakukan perbaikan atau penambahan fitur pada V2.
6. **Negative Testing:** Menguji kondisi yang tidak valid, seperti akses halaman tanpa hak akses atau pengajuan tanpa mengisi tanggal pinjam.

### 5. Strategi Pengujian Berdasarkan Peran

#### A. Peminjam
- Menguji login dan registrasi.
- Menguji pencarian buku dan filter kategori.
- Menguji tampilan detail buku.
- Menguji penambahan buku ke keranjang.
- Menguji batas maksimal dua buku.
- Menguji pengajuan peminjaman.
- Menguji pembatalan pengajuan berstatus Menunggu pada V2.

#### B. Petugas
- Menguji akses dashboard dan menu transaksi.
- Menguji pencarian kode pinjam dan filter status.
- Menguji proses peminjaman.
- Menguji proses pengembalian.
- Menguji perubahan stok setelah transaksi.
- Menguji pengelolaan data buku.

#### C. Admin
- Menguji seluruh fungsi petugas.
- Menguji pengelolaan akun admin, petugas, dan peminjam.
- Menguji dashboard dan ringkasan data.
- Menguji grafik transaksi berdasarkan bulan dan tanggal.

### 6. Pengujian Integrasi Antar Modul

| No. | Integrasi | Hasil yang Diharapkan |
|---|---|---|
| 1 | Katalog → Keranjang | Buku yang dipilih masuk ke keranjang |
| 2 | Keranjang → Peminjaman | Pengajuan menghasilkan kode pinjam |
| 3 | Peminjaman → Transaksi | Pengajuan tampil pada transaksi petugas |
| 4 | Transaksi → Stok Buku | Stok berkurang saat dipinjam |
| 5 | Pengembalian → Stok Buku | Stok bertambah setelah dikembalikan |
| 6 | Transaksi → Dashboard | Ringkasan transaksi diperbarui |
| 7 | Transaksi → Chart | Grafik menampilkan transaksi selesai |
| 8 | Manajemen User → Login | Akun yang dibuat dapat digunakan sesuai perannya |

### 7. Lingkungan Pengujian

| Komponen | Keterangan |
|---|---|
| Sistem Operasi | Windows |
| Browser | Google Chrome |
| Framework | Laravel |
| Server | Local Development Server |
| URL | http://127.0.0.1:8000 |
| Database | Database yang digunakan oleh aplikasi Laravel |
| Perangkat | Komputer atau laptop |

### 8. Data Pengujian

Data yang digunakan dalam pengujian meliputi:
- Akun peminjam.
- Akun petugas.
- Akun admin.
- Data buku beserta kategori dan stok.
- Data transaksi peminjaman.
- Data tanggal peminjaman dan pengembalian.
- Data pengguna untuk pengujian hak akses.

Gunakan data uji yang sesuai dan jangan menggunakan kata sandi akun asli dalam dokumen bukti pengujian.

### 9. Kriteria Keberhasilan

Pengujian dinyatakan berhasil apabila:
1. Pengguna dapat login dan logout sesuai perannya.
2. Peminjam dapat mencari buku dan mengajukan peminjaman.
3. Petugas dapat memproses peminjaman dan pengembalian.
4. Stok buku berubah sesuai proses transaksi.
5. Admin dapat mengelola data pengguna.
6. Dashboard dan grafik menampilkan data transaksi yang sesuai.
7. Hak akses tidak dapat dilewati oleh pengguna yang tidak berwenang.
8. Fitur baru V2 berjalan tanpa merusak fitur V1.

### 10. Kriteria Go/No-Go

**Go (Siap Dilanjutkan):**
- Fitur utama berjalan sesuai kebutuhan.
- Tidak ditemukan bug kritis yang menghambat penggunaan.
- Pengujian integrasi dan UAT memenuhi kriteria.
- Hak akses setiap peran berfungsi dengan benar.

**No-Go (Belum Siap):**
- Terdapat bug kritis pada peminjaman atau pengembalian.
- Stok buku tidak berubah sesuai transaksi.
- Pengguna dapat mengakses halaman yang bukan haknya.
- Fitur utama tidak dapat digunakan.

**Conditional Go (Siap dengan Syarat):**

- Fitur utama aplikasi dapat berjalan.
- Tidak terdapat defect kritis yang menghambat penggunaan.
- Pengujian integrasi dan UAT telah memenuhi kriteria.
- Masih terdapat aspek yang perlu ditingkatkan, tetapi tidak menghambat penggunaan utama aplikasi.
- Terdapat rencana tindak lanjut untuk menyelesaikan kekurangan yang ditemukan.

Berdasarkan hasil evaluasi proyek, aplikasi memperoleh keputusan Conditional Go karena rata-rata waktu respons sebesar 2,363 detik belum memenuhi target kurang dari 2 detik.

Keputusan akhir Go/No-Go harus ditetapkan setelah hasil pengujian dan bukti pendukung diperiksa.

### 11. Jadwal Pengujian

| Tahapan | Kegiatan |
|---|---|
| Persiapan | Menentukan ruang lingkup dan test plan |
| Penyusunan | Membuat test case |
| Pengujian V1 | Menguji fitur aplikasi versi awal |
| Perbaikan | Mencatat dan memperbaiki defect |
| Pengujian V2 | Menguji fitur hasil perbaikan |
| Regression Testing | Menguji ulang fitur lama |
| UAT | Pengujian penerimaan pengguna |
| Evaluasi | Mengukur kualitas dan kesiapan aplikasi |
| Pelaporan | Menyusun laporan akhir |

### 12. Risiko Pengujian

| Risiko | Penanganan |
|---|---|
| Server lokal tidak berjalan | Periksa konfigurasi dan jalankan server kembali |
| Data pengujian tidak sesuai | Siapkan data uji sebelum pengujian |
| Hak akses tidak sesuai | Uji setiap peran menggunakan akun berbeda |
| Stok buku tidak konsisten | Periksa integrasi transaksi dan data buku |
| Perubahan V2 merusak V1 | Lakukan regression testing |
| Bug belum diperbaiki | Catat dalam defect log dan lakukan pengujian ulang |

### 13. Kesimpulan

Test Plan ini menjadi pedoman pelaksanaan pengujian Sistem Informasi Perpustakaan dari tahap pengujian fitur, integrasi, sistem, hingga penerimaan pengguna.

Hasil pengujian akan digunakan sebagai dasar evaluasi kualitas aplikasi berdasarkan ISO/IEC 25010 serta penentuan kesiapan aplikasi untuk digunakan (Go/No-Go).

Dokumen ini dapat diperbarui sesuai hasil pengujian dan perubahan aplikasi.