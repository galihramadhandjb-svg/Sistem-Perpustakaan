# REFLEKSI KEGIATAN PENGUJIAN SISTEM
## Model Refleksi Gibbs – Sistem Informasi Perpustakaan

### 1. Description (Deskripsi)

Kegiatan ini merupakan bagian dari tugas mata kuliah Testing dan Implementasi Sistem dengan objek pengujian berupa aplikasi Sistem Informasi Perpustakaan berbasis web menggunakan Laravel 8.

Pengujian dilakukan untuk mengetahui kualitas dan kesiapan sistem sebelum diterapkan. Tahapan yang dilakukan meliputi Integration Testing (INT), System Testing (SYS), User Acceptance Testing (UAT), pencatatan defect, perbaikan sistem, pengujian ulang, serta evaluasi kualitas berdasarkan ISO/IEC 25010.

Selama proses pengujian ditemukan beberapa masalah, seperti data buku pada kategori tertentu yang belum tersedia, pengajuan peminjaman yang tidak dapat dibatalkan, dan gambar sampul buku yang tidak tampil. Masalah tersebut kemudian diperbaiki pada versi V2 dan dilakukan pengujian ulang.

### 2. Feelings (Perasaan)

Selama melaksanakan kegiatan pengujian, terdapat beberapa tantangan dalam memahami alur kerja aplikasi dan memastikan setiap fitur berjalan sesuai kebutuhan.

Pada awal pengujian, proses pemeriksaan membutuhkan ketelitian karena setiap fitur memiliki fungsi dan hak akses yang berbeda. Ketika menemukan kesalahan pada sistem, diperlukan waktu untuk memahami penyebab dan menentukan perbaikan yang tepat.

Setelah beberapa masalah berhasil diperbaiki dan pengujian ulang menunjukkan hasil yang sesuai, kegiatan ini memberikan pengalaman dan pemahaman yang lebih baik mengenai proses pengujian perangkat lunak.

### 3. Evaluation (Evaluasi)

### 3. Evaluation (Evaluasi)

Secara keseluruhan, kegiatan pengujian memberikan hasil yang cukup baik. Pengujian integrasi dan beberapa pengujian sistem menunjukkan bahwa fungsi utama aplikasi dapat berjalan dengan baik.

Beberapa kelebihan kegiatan ini adalah:
1. Pengujian dilakukan berdasarkan test case yang telah disusun.
2. Setiap defect dicatat dalam defect log.
3. Perbaikan sistem dilakukan berdasarkan masalah yang ditemukan.
4. Pengujian ulang dilakukan untuk memastikan perbaikan berhasil.
5. Dokumentasi pengujian disusun sebagai bukti pelaksanaan kegiatan.

Namun, masih terdapat beberapa kekurangan, yaitu pengukuran code coverage belum dilakukan, pemetaan requirement coverage masih perlu diverifikasi, dan rata-rata waktu respons aplikasi sebesar 2,363 detik belum mencapai target kurang dari 2 detik. Sementara itu, pengujian usability telah dilaksanakan dengan hasil 3 dari 3 pengguna berhasil menyelesaikan tugas tanpa bantuan dalam waktu kurang dari 2 menit.

### 4. Analysis (Analisis)

Berdasarkan hasil kegiatan, proses pengujian memiliki peran penting dalam mengetahui kondisi dan kualitas sebuah sistem sebelum diterapkan.

Ditemukannya tiga defect pada versi V1 menunjukkan bahwa pengujian dapat membantu mengidentifikasi masalah yang sebelumnya belum diketahui. Setelah dilakukan perbaikan pada versi V2, ketiga defect berhasil ditutup berdasarkan hasil pengujian ulang.

Hasil evaluasi juga menunjukkan bahwa kualitas sistem tidak hanya dinilai dari keberhasilan fitur utama, tetapi juga dari aspek kinerja, keamanan, kemudahan penggunaan, dan keandalan.

Kendala yang masih ditemukan, khususnya pada waktu respons aplikasi, menunjukkan bahwa sistem masih membutuhkan peningkatan sebelum diterapkan secara penuh.

### 5. Conclusion (Kesimpulan)

Dari kegiatan ini dapat disimpulkan bahwa pengujian perangkat lunak merupakan tahapan penting dalam proses implementasi sistem. Melalui pengujian, masalah pada aplikasi dapat ditemukan, dicatat, diperbaiki, dan diuji kembali.

Kegiatan ini juga memberikan pemahaman mengenai penggunaan test case, defect log, pengujian ulang, evaluasi kualitas ISO/IEC 25010, serta penyusunan keputusan implementasi.

Berdasarkan hasil evaluasi, aplikasi Sistem Informasi Perpustakaan memperoleh keputusan Conditional Go karena masih terdapat aspek yang perlu ditingkatkan, terutama rata-rata waktu respons yang belum memenuhi target kurang dari 2 detik. Pengujian usability telah dilaksanakan dan memperoleh hasil PASS, yaitu 3 dari 3 pengguna berhasil menyelesaikan tugas tanpa bantuan dalam waktu kurang dari 2 menit.

### 6. Action Plan (Rencana Tindakan)

Untuk meningkatkan kualitas sistem dan pelaksanaan pengujian berikutnya, beberapa rencana tindakan yang dapat dilakukan adalah:

1. Mengoptimalkan waktu respons aplikasi agar mencapai target kurang dari 2 detik.
2. Melakukan pengukuran code coverage menggunakan alat bantu yang sesuai.
3. Melengkapi pemetaan antara kebutuhan sistem dan test case.
4. Melakukan evaluasi usability secara berkala untuk mempertahankan kemudahan penggunaan sistem.
5. Melakukan regression testing setiap kali terdapat perubahan atau perbaikan sistem.
6. Memperbarui dokumentasi dan bukti pengujian secara teratur.
7. Melakukan pemantauan sistem setelah implementasi untuk mengetahui kemungkinan masalah baru.

### Penutup

Melalui kegiatan pengujian Sistem Informasi Perpustakaan, diperoleh pengalaman dalam melakukan pengujian perangkat lunak secara terstruktur, mengidentifikasi defect, mengevaluasi kualitas sistem, dan menentukan kesiapan implementasi. Pengalaman ini diharapkan dapat menjadi bekal dalam mengembangkan dan menguji sistem informasi pada kegiatan berikutnya.