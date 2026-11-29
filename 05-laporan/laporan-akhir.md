# LAPORAN AKHIR
## SISTEM INFORMASI PERPUSTAKAAN

### 1. Pendahuluan

Sistem Informasi Perpustakaan merupakan aplikasi berbasis web yang digunakan untuk membantu proses pengelolaan data buku, kategori, anggota, peminjaman, dan pengembalian buku.

Laporan akhir ini disusun sebagai dokumentasi kegiatan pengujian dan evaluasi kualitas aplikasi dalam mata kuliah **Testing dan Implementasi Sistem**. Kegiatan dilakukan untuk mengetahui kualitas sistem, menemukan kesalahan (defect), melakukan perbaikan, serta mengevaluasi kesiapan aplikasi sebelum diterapkan.

Pengujian dilakukan pada aplikasi Web V1, kemudian perbaikan dan pengujian ulang dilakukan pada aplikasi Web V2.

### 2. Tujuan Pengujian

Tujuan dari kegiatan pengujian dan evaluasi ini adalah:

1. Memastikan fungsi utama aplikasi berjalan sesuai kebutuhan.
2. Menguji integrasi antarfitur dalam sistem.
3. Mengevaluasi kualitas aplikasi berdasarkan standar ISO/IEC 25010.
4. Mengidentifikasi dan mendokumentasikan defect yang ditemukan.
5. Melakukan perbaikan dan pengujian ulang terhadap defect.
6. Menentukan kesiapan implementasi sistem berdasarkan hasil evaluasi.
7. Menyusun rekomendasi untuk meningkatkan kualitas aplikasi.

### 3. Deskripsi Sistem dan Ruang Lingkup Pengujian

#### 3.1 Deskripsi Sistem

Sistem Informasi Perpustakaan merupakan aplikasi berbasis web yang dikembangkan menggunakan Laravel 8, PHP, dan MySQL. Aplikasi ini memiliki tiga jenis pengguna, yaitu Admin, Petugas, dan Peminjam.

Fitur utama yang tersedia dalam aplikasi meliputi:

1. Login dan pengelolaan hak akses pengguna.
2. Pengelolaan data buku dan kategori.
3. Pengelolaan data anggota perpustakaan.
4. Pengajuan dan pengelolaan peminjaman buku.
5. Proses pengembalian buku.
6. Pengelolaan pengguna dan tampilan grafik informasi.

#### 3.2 Ruang Lingkup Pengujian

Pengujian dilakukan untuk mengevaluasi fungsi dan kualitas Sistem Informasi Perpustakaan melalui beberapa jenis pengujian, yaitu:

1. **Integration Testing (INT):** menguji hubungan dan integrasi antarfitur sistem.
2. **System Testing (SYS):** menguji fungsi sistem secara keseluruhan, termasuk performa, keamanan, dan usability.
3. **User Acceptance Testing (UAT):** menguji kesesuaian fungsi aplikasi dengan kebutuhan pengguna.
4. **Quality Evaluation:** mengevaluasi kualitas aplikasi berdasarkan karakteristik ISO/IEC 25010.
5. **Retesting dan Regression Testing:** memeriksa hasil perbaikan defect dan memastikan fungsi lain tetap berjalan dengan baik.

Pengujian awal dilakukan pada Web V1, sedangkan perbaikan dan pengujian ulang dilakukan pada Web V2.

### 4. Hasil Pengujian Sistem

Pengujian sistem dilakukan untuk mengetahui apakah fitur-fitur pada Sistem Informasi Perpustakaan telah berjalan sesuai dengan kebutuhan. Pengujian awal menggunakan aplikasi Web V1 dengan tiga jenis pengujian, yaitu Integration Testing, System Testing, dan User Acceptance Testing.

#### 4.1 Integration Testing

Integration Testing dilakukan untuk memastikan hubungan antarfitur dalam aplikasi berjalan dengan baik.

Berdasarkan dokumentasi pengujian, terdapat 5 skenario Integration Testing (INT-01 sampai INT-05). Seluruh skenario tersebut tercatat berstatus PASS.

#### 4.2 System Testing

System Testing dilakukan untuk menguji fungsi sistem secara keseluruhan, termasuk aspek keamanan, performa, usability, dan tampilan katalog.

Hasil pengujian menunjukkan:
- SYS-01: PASS.
- SYS-02: PASS.
- SYS-03: PARTIAL, dengan rata-rata waktu respons 2,363 detik dan nilai terbesar dari 10 sampel sebesar 2,47 detik.
- SYS-04: PASS, karena 3 dari 3 pengguna berhasil mengajukan peminjaman tanpa bantuan dengan waktu kurang dari 2 menit.
- SYS-05: FAIL pada V1 karena gambar sampul buku tidak tampil dan berhasil diperbaiki pada V2.

#### 4.3 User Acceptance Testing

User Acceptance Testing dilakukan untuk memeriksa apakah fungsi utama aplikasi telah sesuai dengan kebutuhan pengguna.

Berdasarkan dokumentasi pengujian, tiga skenario UAT-01 sampai UAT-03 tercatat berstatus PASS.

#### 4.4 Ringkasan Hasil Pengujian

Secara keseluruhan, terdapat 13 test case dengan rincian sebagai berikut:

| Keterangan | Jumlah |
|---|---:|
| Total Test Case | 13 |
| Test Case Diuji | 13 |
| PASS | 11 |
| PARTIAL | 1 |
| FAIL | 1 |
| NOT TESTED | 0 |

Hasil tersebut menunjukkan bahwa sebagian besar skenario pengujian berhasil, tetapi masih terdapat aspek yang memerlukan perbaikan dan pengujian lanjutan.

### 5. Hasil Identifikasi dan Perbaikan Defect

Berdasarkan pengujian pada aplikasi Web V1, ditemukan tiga defect yang memengaruhi beberapa fungsi Sistem Informasi Perpustakaan. Seluruh defect tersebut kemudian diperbaiki pada aplikasi Web V2.

#### 5.1 Daftar Defect

| ID Defect | Deskripsi Defect | Severity | Status |
|---|---|---|---|
| DEF-001 | Kategori religi dan biografi tidak memiliki data buku. | Medium | CLOSED |
| DEF-002 | Pengajuan peminjaman tidak dapat dibatalkan. | Medium | CLOSED |
| DEF-003 | Gambar sampul buku tidak tampil pada daftar buku dan katalog. | Low | CLOSED |

#### 5.2 Hasil Perbaikan

Perbaikan dilakukan pada aplikasi Web V2 dengan hasil sebagai berikut:

1. DEF-001: Kategori religi dan biografi sudah memiliki data buku.
2. DEF-002: Pengajuan peminjaman sudah dapat dibatalkan.
3. DEF-003: Gambar sampul buku sudah tampil pada daftar buku dan katalog.

#### 5.3 Hasil Retesting

Setelah proses perbaikan, dilakukan pengujian ulang (retesting) untuk memastikan setiap defect telah berhasil diperbaiki.

Hasil pengujian ulang menunjukkan bahwa ketiga defect berhasil diperbaiki dan seluruhnya dinyatakan CLOSED.

Dengan demikian, nilai Defect Removal Efficiency (DRE) berdasarkan tiga defect yang ditemukan dan berhasil diperbaiki adalah 100% (3 dari 3 defect).

#### 5.4 Hasil Regression Testing

Setelah perbaikan defect dilakukan pada aplikasi Web V2, regression testing dilaksanakan untuk memastikan bahwa fungsi-fungsi lain tetap berjalan dengan baik.

Hasil pengujian regression testing adalah sebagai berikut:

| ID | Skenario Pengujian | Status |
|---|---|---|
| REG-01 | Memeriksa data kategori dan daftar buku. | PASS |
| REG-02 | Memeriksa proses pengajuan peminjaman. | PASS |
| REG-03 | Memeriksa fitur pembatalan pengajuan. | PASS |
| REG-04 | Memeriksa tampilan gambar sampul buku. | PASS |
| REG-05 | Memeriksa proses pengembalian buku. | PASS |

Berdasarkan hasil tersebut, seluruh lima skenario regression testing berhasil memperoleh status PASS. Hal ini menunjukkan bahwa fungsi yang diuji tetap berjalan dengan baik setelah perbaikan dilakukan pada Web V2.

### 6. Evaluasi Kualitas Sistem Berdasarkan ISO/IEC 25010

Evaluasi kualitas Sistem Informasi Perpustakaan dilakukan menggunakan acuan ISO/IEC 25010. Evaluasi ini bertujuan untuk mengetahui kualitas aplikasi berdasarkan karakteristik produk dan kualitas dalam penggunaan.

#### 6.1 Evaluasi Product Quality

Evaluasi Product Quality mencakup lima karakteristik utama sebagai berikut:

| No. | Karakteristik | Target | Hasil Evaluasi |
|---|---|---|---|
| 1 | Functional Suitability | 100% fungsi utama berjalan sesuai kebutuhan | Sebagian besar fungsi utama berhasil diuji. |
| 2 | Performance Efficiency | Rata-rata respons kurang dari 2 detik dan P95 kurang dari 3 detik | Rata-rata 2,363 detik belum memenuhi target, sedangkan nilai terbesar 2,47 detik memenuhi batas 3 detik. |
| 3 | Usability | Minimal 90% tugas pengguna berhasil diselesaikan | 3 dari 3 pengguna (100%) berhasil menyelesaikan tugas tanpa bantuan dalam waktu kurang dari 2 menit. Target tercapai. |
| 4 | Reliability | Minimal 99% keberhasilan dari 100 percobaan transaksi | Belum diukur secara kuantitatif. |
| 5 | Security | Seluruh skenario akses tanpa izin berhasil ditolak | Pengujian keamanan tercatat PASS pada SYS-02. |

#### 6.2 Evaluasi Quality in Use

Karakteristik Quality in Use yang digunakan adalah Effectiveness (Efektivitas).

Target yang ditetapkan adalah minimal 90% tugas pengguna dapat diselesaikan dengan benar selama User Acceptance Testing.

Berdasarkan hasil pengujian, tiga skenario UAT telah tercatat PASS. Namun, persentase efektivitas belum dihitung secara terpisah berdasarkan jumlah seluruh tugas pengguna.

#### 6.3 Kesimpulan Evaluasi Kualitas

Berdasarkan hasil evaluasi, Sistem Informasi Perpustakaan telah menunjukkan hasil yang baik pada sebagian besar fungsi utama, pengujian keamanan, dan aspek usability. Hasil pengujian usability menunjukkan bahwa 3 dari 3 pengguna berhasil menyelesaikan tugas tanpa bantuan dalam waktu kurang dari 2 menit, sehingga target usability telah tercapai.

Namun, masih terdapat aspek yang perlu ditingkatkan, terutama rata-rata waktu respons yang belum memenuhi target kurang dari 2 detik. Selain itu, aspek reliability dan efektivitas pengguna belum diukur secara kuantitatif.

Oleh karena itu, hasil evaluasi kualitas digunakan sebagai dasar dalam menentukan kesiapan implementasi dan menyusun rekomendasi perbaikan sistem.

### 7. Analisis Metrik dan Evaluasi Defect

Analisis metrik dilakukan untuk mengetahui tingkat keberhasilan pengujian, jumlah defect, performa sistem, dan aspek kualitas lainnya. Hasil analisis mengacu pada dokumentasi KPI Dashboard.

#### 7.1 Hasil Pengukuran KPI

| No. | Indikator | Hasil Pengukuran | Keterangan |
|---|---|---|---|
| 1 | Test Pass Rate | 84,62% (11 dari 13 test case) | Hanya test case berstatus PASS yang dihitung sebagai berhasil. Terdapat 1 PARTIAL dan 1 FAIL. |
| 2 | Defect Removal Efficiency (DRE) | 100% (3 dari 3 defect) | Seluruh defect berhasil diperbaiki dan diretest. |
| 3 | Defect Density | 0,386 defect/KLOC | Dihitung dari 3 defect dan 7.782 baris kode. |
| 4 | Code Coverage | Belum diukur | Belum menggunakan Xdebug atau PCOV. |
| 5 | Requirement Coverage | Belum dihitung | Pemetaan seluruh kebutuhan terhadap test case belum diverifikasi. |
| 6 | Average Response Time | 2,363 detik | Belum memenuhi target kurang dari 2 detik. |
| 7 | P95 Response Time | 2,47 detik | Nilai terbesar dari 10 sampel masih di bawah target 3 detik. |
| 8 | Availability/Reliability | Belum diukur secara kuantitatif | Uptime sistem belum dicatat. |

#### 7.2 Analisis Pareto

Analisis Pareto digunakan untuk mengetahui distribusi defect berdasarkan jenis permasalahannya.

Hasil analisis menunjukkan terdapat tiga jenis defect dengan jumlah masing-masing satu defect. Setiap jenis defect memiliki persentase sebesar 33,33%, dengan persentase kumulatif 33,33%, 66,67%, dan 100%.

Hasil tersebut menunjukkan tidak terdapat satu kategori defect yang mendominasi seluruh permasalahan. Oleh karena itu, ketiga jenis defect perlu mendapatkan perhatian dalam proses perbaikan.

#### 7.3 Analisis 5 Whys

Analisis 5 Whys dilakukan untuk mengidentifikasi kemungkinan penyebab utama dari setiap defect yang ditemukan.

Analisis dilakukan terhadap DEF-001, DEF-002, dan DEF-003. Hasilnya digunakan untuk memahami kemungkinan penyebab masalah dan menentukan tindakan perbaikan.

Penyebab yang diperoleh melalui analisis 5 Whys merupakan dugaan berdasarkan hasil pengamatan dan belum seluruhnya dibuktikan melalui pemeriksaan teknis secara mendalam.

#### 7.4 Rekomendasi Perbaikan

Berdasarkan hasil pengukuran dan analisis, rekomendasi yang diberikan adalah:

1. Mengoptimalkan waktu respons aplikasi agar rata-rata waktu respons mencapai target kurang dari 2 detik.
2. Mempertahankan dan meningkatkan kemudahan penggunaan aplikasi berdasarkan hasil pengujian usability.
3. Melakukan pengukuran code coverage menggunakan alat bantu pengujian yang sesuai.
4. Menghitung requirement coverage melalui pemetaan kebutuhan dan test case.
5. Melakukan pemantauan availability dan reliability secara berkala.
6. Melaksanakan regression testing setelah perubahan atau perbaikan sistem.

### 8. Keputusan Implementasi dan Kesimpulan Akhir

#### 8.1 Keputusan Implementasi

Berdasarkan hasil pengujian dan evaluasi kualitas, Sistem Informasi Perpustakaan memperoleh keputusan **Conditional Go**.

Keputusan ini diambil karena sebagian besar fungsi utama sistem telah berjalan dengan baik dan tiga defect yang ditemukan pada Web V1 telah berhasil diperbaiki pada Web V2.

Namun, rata-rata waktu respons aplikasi masih sebesar 2,363 detik, sehingga belum memenuhi target kurang dari 2 detik. Sementara itu, pengujian usability telah dilaksanakan dengan hasil PASS, yaitu seluruh peserta berhasil menyelesaikan tugas tanpa bantuan dalam waktu kurang dari 2 menit.

Oleh karena itu, sistem dapat melanjutkan tahap persiapan implementasi. Namun, sebelum penerapan secara penuh, perlu dilakukan optimasi performa agar rata-rata waktu respons aplikasi mencapai target kurang dari 2 detik. Setelah optimasi dilakukan, pengujian ulang perlu dilaksanakan untuk memastikan target tersebut terpenuhi. Namun, sebelum penerapan secara penuh, perlu dilakukan optimasi performa agar rata-rata waktu respons aplikasi mencapai target kurang dari 2 detik. Setelah optimasi dilakukan, pengujian ulang perlu dilaksanakan untuk memastikan target tersebut terpenuhi. Syarat utama sebelum penerapan secara penuh adalah melakukan optimasi performa agar rata-rata waktu respons aplikasi mencapai target kurang dari 2 detik, kemudian melakukan pengujian ulang untuk memastikan target tersebut terpenuhi. Tetapi penerapan secara penuh perlu mempertimbangkan penyelesaian kekurangan tersebut.

#### 8.2 Rencana Tindak Lanjut

Beberapa tindakan yang perlu dilakukan sebelum penerapan sistem secara penuh adalah:

1. Melakukan optimasi performa aplikasi.
2. Mempertahankan kualitas usability aplikasi dan melakukan evaluasi secara berkala berdasarkan masukan pengguna.
3. Melakukan pengujian ulang terhadap performa setelah optimasi.
4. Memastikan seluruh fungsi utama tetap berjalan melalui regression testing secara berkala, terutama setelah dilakukan perubahan atau perbaikan sistem.
5. Menyiapkan pencadangan data dan prosedur rollback.
6. Memberikan panduan dan pelatihan kepada pengguna sistem.

#### 8.3 Kesimpulan Akhir

Berdasarkan seluruh tahapan pengujian dan evaluasi, Sistem Informasi Perpustakaan telah menunjukkan bahwa sebagian besar fungsi utamanya berjalan sesuai kebutuhan. Pengujian dilakukan melalui Integration Testing, System Testing, dan User Acceptance Testing.

Pada pengujian awal Web V1 ditemukan tiga defect, yaitu masalah data kategori buku, pembatalan pengajuan peminjaman, dan tampilan gambar sampul buku. Ketiga defect tersebut berhasil diperbaiki pada Web V2 dan dinyatakan CLOSED setelah pengujian ulang.

Hasil evaluasi kualitas menunjukkan bahwa pengujian usability telah berhasil memenuhi target, dengan 3 dari 3 pengguna menyelesaikan tugas tanpa bantuan dalam waktu kurang dari 2 menit. Namun, rata-rata waktu respons aplikasi masih membutuhkan optimasi agar memenuhi target yang ditetapkan.

Dengan demikian, keputusan implementasi sistem adalah Conditional Go. Sistem dapat melanjutkan persiapan penerapan dengan tetap memperhatikan rekomendasi perbaikan dan pengujian lanjutan agar kualitas serta kesiapan sistem semakin baik.

### 9. Daftar Dokumentasi dan Evidence

Dokumentasi dan evidence disusun sebagai bukti pelaksanaan pengujian, evaluasi, perbaikan, dan persiapan implementasi Sistem Informasi Perpustakaan.

Dokumen pendukung proyek disimpan dalam folder berikut:

| Folder | Isi Dokumentasi |
|---|---|
| 01-test-plan | Rencana pengujian sistem |
| 02-test-case | Skenario dan hasil pengujian |
| 03-evidence | Bukti screenshot pengujian INT, SYS, UAT, dan Regression Testing (REG-01 sampai REG-05) |
| 04-defect-log | Daftar defect dan hasil retesting |
| 05-laporan | Laporan akhir, laporan kesiapan implementasi, dan panduan penggunaan |
| 06-metrik | KPI Dashboard dan Quality Checklist |
| 07-refleksi | Refleksi kegiatan pengujian |

Seluruh dokumentasi tersebut digunakan sebagai pendukung laporan akhir dan bukti pelaksanaan kegiatan pengujian sistem.