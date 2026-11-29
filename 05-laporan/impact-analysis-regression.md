# IMPACT ANALYSIS DAN REGRESSION TESTING
## SISTEM INFORMASI PERPUSTAKAAN

### 1. Pendahuluan

Dokumen ini disusun untuk menjelaskan analisis dampak dari perbaikan defect dan pelaksanaan regression testing pada Sistem Informasi Perpustakaan.

Analisis dilakukan untuk mengetahui bagian sistem yang terdampak setelah perbaikan, sedangkan regression testing bertujuan memastikan bahwa perubahan yang dilakukan tidak menyebabkan kerusakan pada fungsi lain.

Pengujian menggunakan perbandingan aplikasi Web V1 sebagai versi awal dan Web V2 sebagai versi setelah perbaikan.

### 2. Impact Analysis (Analisis Dampak)

Impact Analysis dilakukan dengan mengidentifikasi fitur yang terdampak oleh defect yang ditemukan pada pengujian Web V1.

| ID Defect | Permasalahan | Bagian Sistem yang Terdampak | Dampak Perbaikan |
|---|---|---|---|
| DEF-001 | Kategori religi dan biografi tidak memiliki data buku. | Data kategori dan daftar buku. | Kategori religi dan biografi sudah memiliki data buku. |
| DEF-002 | Pengajuan peminjaman tidak dapat dibatalkan. | Fitur pengajuan peminjaman. | Pengguna sudah dapat membatalkan pengajuan peminjaman. |
| DEF-003 | Gambar sampul buku tidak tampil. | Tampilan daftar buku dan katalog. | Gambar sampul buku sudah dapat ditampilkan. |

Berdasarkan analisis tersebut, perbaikan dilakukan pada bagian sistem yang berkaitan langsung dengan masing-masing defect.

### 3. Regression Testing (Pengujian Regresi)

Regression Testing bertujuan memastikan bahwa perbaikan yang dilakukan pada Web V2 tidak mengganggu fungsi lain yang sebelumnya telah berjalan dengan baik.

Berikut adalah daftar skenario regression testing yang telah dilaksanakan pada aplikasi Web V2:

| ID | Skenario Pengujian | Tujuan Pengujian | Status |
|---|---|---|---|
| REG-01 | Memeriksa data kategori dan daftar buku. | Memastikan data buku tetap dapat ditampilkan. | PASS |
| REG-02 | Memeriksa proses pengajuan peminjaman. | Memastikan pengajuan peminjaman tetap berjalan. | PASS |
| REG-03 | Memeriksa fitur pembatalan pengajuan. | Memastikan pengajuan dapat dibatalkan. | PASS |
| REG-04 | Memeriksa tampilan gambar sampul buku. | Memastikan gambar sampul tampil pada katalog. | PASS |
| REG-05 | Memeriksa proses pengembalian buku. | Memastikan fungsi pengembalian tetap berjalan. | PASS |

### 4. Perbandingan Web V1 dan Web V2

Perbandingan dilakukan untuk mengetahui perubahan kondisi sistem sebelum dan sesudah perbaikan.

| Aspek | Web V1 | Web V2 |
|---|---|---|
| Data kategori religi dan biografi | Belum memiliki data buku. | Sudah memiliki data buku. |
| Pembatalan pengajuan peminjaman | Belum dapat dibatalkan. | Sudah dapat dibatalkan. |
| Gambar sampul buku | Tidak tampil pada daftar buku dan katalog. | Sudah dapat ditampilkan. |
| Status DEF-001 | FAIL | CLOSED |
| Status DEF-002 | FAIL | CLOSED |
| Status DEF-003 | FAIL | CLOSED |

Berdasarkan hasil retesting, ketiga defect yang ditemukan pada Web V1 berhasil diperbaiki pada Web V2.

### 5. Traceability Chain

Traceability Chain digunakan untuk menghubungkan kebutuhan sistem, test case, defect, tindakan perbaikan, dan hasil pengujian ulang.

| Kebutuhan/Fitur | Test Case | Defect | Perbaikan | Hasil Retesting |
|---|---|---|---|---|
| Data kategori dan buku tersedia. | TC-12 | DEF-001 | Melengkapi data buku pada kategori terkait. | PASS |
| Pengajuan peminjaman dapat dibatalkan. | TC-13 | DEF-002 | Memperbaiki fitur pembatalan pengajuan. | PASS |
| Gambar sampul buku dapat ditampilkan. | TC-14 | DEF-003 | Memperbaiki tampilan gambar sampul. | PASS |

Traceability Chain tersebut menunjukkan hubungan antara masalah yang ditemukan, proses perbaikan, dan hasil pengujian ulang.

**Catatan:** Seluruh hasil retesting pada Web V2 menunjukkan status PASS. Ketiga defect (DEF-001, DEF-002, dan DEF-003) telah berhasil diperbaiki dan dinyatakan CLOSED.

### 6. Kesimpulan

Berdasarkan hasil regression testing pada aplikasi Web V2, seluruh lima skenario pengujian, yaitu REG-01 sampai REG-05, berhasil memperoleh status PASS. Hal ini menunjukkan bahwa fungsi-fungsi yang diuji tetap berjalan dengan baik setelah perbaikan dilakukan.

Selain itu, hasil retesting menunjukkan bahwa ketiga defect yang ditemukan pada Web V1, yaitu DEF-001, DEF-002, dan DEF-003, telah berhasil diperbaiki pada Web V2 dan seluruhnya berstatus CLOSED.

Dengan demikian, perbaikan yang dilakukan telah berhasil berdasarkan hasil pengujian ulang dan regression testing yang telah dilaksanakan.