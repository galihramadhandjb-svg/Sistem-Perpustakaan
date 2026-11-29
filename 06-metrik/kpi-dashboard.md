# KPI DASHBOARD
## Sistem Informasi Perpustakaan

### 1. Pendahuluan

KPI Dashboard merupakan alat untuk memantau dan mengevaluasi kualitas serta kinerja Sistem Informasi Perpustakaan berdasarkan indikator yang telah ditentukan. Pengukuran dilakukan berdasarkan hasil pengujian sistem, sehingga dapat diketahui bagian yang sudah memenuhi target dan bagian yang masih membutuhkan perbaikan.

### 2. Indikator Pengukuran Kinerja

Berikut adalah indikator yang digunakan untuk mengevaluasi Sistem Informasi Perpustakaan.

| No. | Indikator | Keterangan |
|---|---|---|
| 1 | Test Pass Rate | Persentase test case yang berhasil dibandingkan seluruh test case yang dijalankan. |
| 2 | Defect Removal Efficiency (DRE) | Persentase defect yang berhasil ditemukan dan diselesaikan sebelum sistem diterapkan. |
| 3 | Defect Density | Jumlah defect dibandingkan dengan ukuran kode program. |
| 4 | Code Coverage | Persentase kode program yang tercakup dalam pengujian. |
| 5 | Requirement Coverage | Persentase kebutuhan sistem yang sudah diuji. |
| 6 | Average Response Time | Rata-rata waktu respons aplikasi berdasarkan pengujian. |
| 7 | P95 Response Time | Nilai waktu respons persentil ke-95 sesuai metode pengukuran yang digunakan. |
| 8 | Availability / Reliability | Tingkat ketersediaan dan keberhasilan sistem ketika digunakan. |

### 3. Tujuan Pengukuran KPI

Pengukuran KPI bertujuan untuk:

1. Mengetahui tingkat keberhasilan pengujian sistem.
2. Mengidentifikasi jumlah dan tingkat permasalahan pada aplikasi.
3. Mengukur performa aplikasi ketika digunakan.
4. Mengetahui cakupan pengujian terhadap kode dan kebutuhan sistem.
5. Menjadi dasar dalam menentukan prioritas perbaikan aplikasi.

### 4. Tabel Hasil Pengukuran KPI

Tabel berikut digunakan untuk mencatat hasil pengukuran kinerja Sistem Informasi Perpustakaan berdasarkan indikator KPI yang telah ditentukan.

| No. | Indikator | Hasil Pengukuran | Keterangan |
|---|---|---|---|
| 1 | Test Pass Rate | 100% (11 dari 11 test case yang telah dijalankan) | Sementara, 2 test case SYS belum diuji |
| 2 | Defect Removal Efficiency (DRE) | 100% (3 dari 3 defect berhasil diperbaiki) | Seluruh defect berhasil diperbaiki dan lolos retest V2 |
| 3 | Defect Density | 0,386 defect/KLOC (3 defect / 7,782 KLOC) | Dihitung berdasarkan 3 defect yang ditemukan dan 7.782 baris kode PHP |
| 4 | Code Coverage | Belum diukur | Terdapat 21 pengujian otomatis yang PASS, tetapi ekstensi Xdebug/PCOV belum tersedia sehingga persentase Code Coverage belum dapat dihitung |
| 5 | Requirement Coverage | Belum dihitung | Terdapat 6 fitur utama yang telah diidentifikasi. Pemetaan seluruh kebutuhan terhadap test case masih perlu diverifikasi |
| 6 | Average Response Time | 2,363 detik | Belum memenuhi target kurang dari 2 detik |
| 7 | P95 Response Time | 2,47 detik | Memenuhi target kurang dari 3 detik |
| 8 | Availability/Reliability | Belum diukur secara kuantitatif | Aplikasi dapat dibuka dan berjalan normal selama pengujian, tetapi persentase uptime dan tingkat ketersediaan belum dicatat |

### 5. Evaluasi Hasil KPI

Berdasarkan hasil pengukuran KPI, aspek performa Sistem Informasi Perpustakaan menunjukkan hasil yang cukup baik, meskipun belum seluruh target tercapai.

Rata-rata waktu respons aplikasi sebesar **2,363 detik**, sedangkan target yang ditentukan adalah kurang dari 2 detik. Dengan demikian, indikator Average Response Time belum memenuhi target.

Sementara itu, nilai terbesar dari 10 sampel pengujian sebesar **2,47 detik**, sedangkan target yang ditentukan adalah kurang dari 3 detik. Dengan demikian, indikator P95 Response Time memenuhi target pengujian.

Indikator lainnya, seperti Availability/Reliability dan Code Coverage, masih memerlukan pengukuran atau data tambahan agar dapat dievaluasi secara kuantitatif.

Oleh karena itu, diperlukan perbaikan pada waktu respons aplikasi serta pengumpulan data tambahan untuk memastikan seluruh aspek kualitas sistem dapat dievaluasi secara menyeluruh.

### 6. Analisis Pareto

#### 6.1 Tujuan Analisis

Analisis Pareto dilakukan untuk mengetahui kategori defect yang ditemukan selama pengujian Sistem Informasi Perpustakaan. Analisis ini menggunakan tiga defect yang tercatat pada Defect Log, yaitu DEF-001, DEF-002, dan DEF-003.

#### 6.2 Data Defect

| No. | ID Defect | Kategori Masalah | Severity | Jumlah |
|---|---|---|---|---:|
| 1 | DEF-001 | Kategori dan ketersediaan data buku | Medium | 1 |
| 2 | DEF-002 | Pembatalan pengajuan peminjaman | Medium | 1 |
| 3 | DEF-003 | Tampilan gambar sampul buku | Low | 1 |
| | **Total** | | | **3** |

#### 6.3 Perhitungan Pareto

Persentase defect dihitung menggunakan rumus:

Persentase = (Jumlah defect kategori / Total defect) × 100%

| Kategori Masalah | Jumlah Defect | Persentase | Persentase Kumulatif |
|---|---:|---:|---:|
| Kategori dan ketersediaan data buku | 1 | 33,33% | 33,33% |
| Pembatalan pengajuan peminjaman | 1 | 33,33% | 66,67% |
| Tampilan gambar sampul buku | 1 | 33,33% | 100% |
| **Total** | **3** | **100%** | **100%** |

#### 6.4 Hasil Analisis

Analisis Pareto dilakukan untuk mengetahui jenis defect yang ditemukan selama pengujian Sistem Informasi Perpustakaan. Terdapat tiga defect yang berhasil diidentifikasi pada V1.

| No. | Jenis Defect | Jumlah | Persentase | Persentase Kumulatif |
|---|---|---:|---:|---:|
| 1 | Kategori religi dan biografi tidak memiliki data buku | 1 | 33,33% | 33,33% |
| 2 | Pengajuan peminjaman tidak dapat dibatalkan | 1 | 33,33% | 66,67% |
| 3 | Gambar sampul buku tidak tampil | 1 | 33,33% | 100% |
| **Total** | | **3** | **100%** | **100%** |

Berdasarkan hasil analisis, ketiga jenis defect memiliki jumlah yang sama, yaitu masing-masing satu defect. Tidak terdapat satu jenis defect yang mendominasi permasalahan sistem.

Seluruh defect tersebut telah diperbaiki pada V2 dan berhasil melewati pengujian ulang (retest).

Seluruh defect telah diperbaiki pada aplikasi Web V2 dan berhasil melalui pengujian ulang.

#### 6.5 Kesimpulan

Hasil Analisis Pareto menunjukkan bahwa defect pada Sistem Informasi Perpustakaan tersebar secara merata pada tiga kategori masalah. Oleh karena itu, perbaikan dilakukan terhadap seluruh defect, bukan hanya satu kategori tertentu.

### 7. Analisis 5 Whys

#### 7.1 Tujuan Analisis

Analisis 5 Whys dilakukan untuk mengidentifikasi kemungkinan akar penyebab dari defect yang ditemukan selama pengujian Sistem Informasi Perpustakaan. Analisis ini dilakukan dengan menelusuri penyebab masalah melalui lima pertanyaan mengapa (Why).

#### 7.2 Analisis DEF-001: Kategori Religi dan Biografi Tidak Memiliki Data Buku

| Tahapan | Analisis |
|---|---|
| Why 1 | Mengapa kategori religi dan biografi tidak menampilkan buku? Karena tidak terdapat data buku yang sesuai pada kategori tersebut. |
| Why 2 | Mengapa tidak terdapat data buku yang sesuai? Karena data buku untuk kategori tersebut belum tersedia atau belum terhubung dengan benar. |
| Why 3 | Mengapa data belum tersedia atau belum terhubung? Karena pengelolaan data kategori dan buku belum sepenuhnya diperiksa. |
| Why 4 | Mengapa belum diperiksa secara menyeluruh? Karena pengujian data pada setiap kategori belum dilakukan secara lengkap. |
| Why 5 | Mengapa pengujian belum dilakukan secara lengkap? Karena validasi data katalog belum menjadi bagian pemeriksaan yang menyeluruh. |

**Kemungkinan akar penyebab:** Validasi dan pemeriksaan keterhubungan data buku dengan kategori belum dilakukan secara menyeluruh.

#### 7.3 Analisis DEF-002: Pengajuan Peminjaman Tidak Dapat Dibatalkan

| Tahapan | Analisis |
|---|---|
| Why 1 | Mengapa pengajuan peminjaman tidak dapat dibatalkan? Karena sistem belum menyediakan proses pembatalan yang berjalan sesuai kebutuhan. |
| Why 2 | Mengapa proses pembatalan belum berjalan? Karena fungsi pembatalan belum bekerja sebagaimana mestinya. |
| Why 3 | Mengapa fungsi tersebut belum bekerja? Karena alur pembatalan belum berjalan dengan benar pada aplikasi V1. |
| Why 4 | Mengapa alur pembatalan belum diketahui sebelumnya? Karena skenario pembatalan belum diperiksa secara menyeluruh. |
| Why 5 | Mengapa skenario tersebut belum diperiksa? Karena pengujian alur alternatif peminjaman belum mencakup seluruh kondisi yang diperlukan. |

**Kemungkinan akar penyebab:** Pengujian terhadap alur alternatif pembatalan peminjaman belum dilakukan secara menyeluruh.

#### 7.4 Analisis DEF-003: Gambar Sampul Buku Tidak Tampil

| Tahapan | Analisis |
|---|---|
| Why 1 | Mengapa gambar sampul buku tidak tampil? Karena gambar tidak berhasil ditampilkan pada halaman katalog. |
| Why 2 | Mengapa gambar tidak berhasil ditampilkan? Karena pemanggilan atau lokasi file gambar belum berjalan dengan benar. |
| Why 3 | Mengapa pemanggilan gambar belum berjalan dengan benar? Karena pengaturan penyimpanan atau referensi gambar perlu diperiksa. |
| Why 4 | Mengapa pengaturan tersebut belum diketahui sebelumnya? Karena tampilan gambar belum diperiksa pada seluruh bagian katalog. |
| Why 5 | Mengapa pemeriksaan belum menyeluruh? Karena validasi tampilan elemen gambar belum menjadi bagian pemeriksaan yang lengkap. |

**Kemungkinan akar penyebab:** Pemeriksaan konfigurasi dan validasi tampilan gambar pada katalog belum dilakukan secara menyeluruh.

#### 7.5 Kesimpulan Analisis 5 Whys

Berdasarkan analisis 5 Whys, ketiga defect memiliki kemungkinan akar penyebab yang berkaitan dengan validasi data, pemeriksaan alur proses, dan pengujian tampilan aplikasi yang belum menyeluruh.

Hasil analisis ini merupakan dugaan akar penyebab berdasarkan gejala yang ditemukan selama pengujian, bukan hasil pembuktian teknis terhadap seluruh kode program.

Seluruh defect telah diperbaiki pada aplikasi Web V2 dan berhasil melewati pengujian ulang (retest) dengan status CLOSED.

### 8. Rekomendasi Perbaikan

Berdasarkan hasil pengujian, Analisis Pareto, dan Analisis 5 Whys, terdapat beberapa rekomendasi untuk meningkatkan kualitas Sistem Informasi Perpustakaan.

| No. | Permasalahan | Rekomendasi Perbaikan | Prioritas | Status |
|---|---|---|---|---|
| 1 | Kategori religi dan biografi tidak memiliki data buku | Memastikan setiap kategori memiliki data buku yang sesuai dan melakukan pemeriksaan kelengkapan data. | Tinggi | Selesai pada V2 |
| 2 | Pengajuan peminjaman tidak dapat dibatalkan | Memastikan fungsi pembatalan pengajuan berjalan sesuai kebutuhan pengguna dan melakukan pengujian ulang. | Tinggi | Selesai pada V2 |
| 3 | Gambar sampul buku tidak tampil pada daftar buku dan katalog | Memeriksa lokasi file gambar dan memastikan gambar dapat ditampilkan pada seluruh halaman terkait. | Sedang | Selesai pada V2 |
| 4 | Waktu respons sistem belum memenuhi target | Melakukan evaluasi performa dan optimasi sistem agar rata-rata waktu respons kurang dari 2 detik dan p95 kurang dari 3 detik. | Tinggi | Perlu Perbaikan |

#### 8.1 Kesimpulan Rekomendasi

Berdasarkan hasil evaluasi, tiga defect yang ditemukan pada aplikasi Web V1 telah berhasil diperbaiki pada aplikasi Web V2 dan dinyatakan lolos pengujian ulang.

Hasil pengujian performa menunjukkan bahwa rata-rata waktu respons aplikasi sebesar 2,363 detik masih belum memenuhi target kurang dari 2 detik. Sementara itu, nilai terbesar dari 10 sampel sebesar 2,47 detik telah memenuhi target kurang dari 3 detik.

Oleh karena itu, optimasi performa aplikasi, khususnya pada waktu respons rata-rata, menjadi prioritas perbaikan berikutnya.

Rekomendasi ini diharapkan dapat meningkatkan kualitas, keandalan, dan kenyamanan penggunaan Sistem Informasi Perpustakaan.
### 8.2 Rekomendasi Perbaikan

Berdasarkan hasil pengukuran dan evaluasi KPI, terdapat beberapa rekomendasi perbaikan untuk meningkatkan kualitas Sistem Informasi Perpustakaan, yaitu:

1. **Peningkatan Performa Aplikasi**  
   Melakukan optimasi pada proses pemuatan halaman, query database, dan pemrosesan data agar rata-rata waktu respons dapat mencapai target kurang dari 2 detik.

2. **Mempertahankan Performa Respons**  
   Mempertahankan hasil pengujian waktu respons terbesar sebesar 2,47 detik agar tetap berada di bawah target 3 detik.

3. **Peningkatan Pengukuran Kualitas Sistem**  
   Melengkapi pengukuran Availability/Reliability dan Code Coverage agar kualitas sistem dapat dinilai secara lebih akurat.

4. **Pengujian Ulang Setelah Perbaikan**  
   Melakukan pengujian ulang terhadap fitur yang mengalami perbaikan untuk memastikan tidak muncul defect baru.

5. **Pemantauan Kualitas Sistem**  
   Melakukan pemantauan secara berkala terhadap performa aplikasi, fungsi sistem, dan kestabilan layanan agar sistem tetap berjalan dengan baik.