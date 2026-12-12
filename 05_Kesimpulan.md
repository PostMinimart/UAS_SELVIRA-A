# 05. Kesimpulan

## 5.1 Kesimpulan Umum

Berdasarkan kegiatan code review pada aplikasi POS Minimart, dapat disimpulkan bahwa aplikasi memiliki beberapa modul utama yang saling berkaitan, yaitu penjualan, pembelian, pengelolaan stok, dan pengelolaan data barang.

Pemeriksaan difokuskan pada proses transaksi dan perubahan persediaan karena kedua aspek tersebut berpengaruh langsung terhadap ketepatan pencatatan aktivitas minimarket.

Dari hasil pemeriksaan source code, ditemukan bahwa aplikasi telah menggunakan beberapa mekanisme yang mendukung proses pengolahan data, seperti prepared statement, penyimpanan detail transaksi, serta database transaction pada proses penjualan dan pembelian.

Meskipun demikian, terdapat beberapa bagian yang masih perlu diperhatikan, terutama validasi data transaksi dari sisi server, pemeriksaan stok sebelum penjualan, pencegahan pemrosesan pembelian berulang, dan validasi jumlah stok akhir.

## 5.2 Ringkasan Temuan

Berikut merupakan ringkasan temuan yang diperoleh selama pemeriksaan source code.

| No. | Kode | Temuan | Rekomendasi |
|---|---|---|---|
| 1 | CR-01 | Data transaksi dari request perlu diverifikasi kembali. | Gunakan data barang dari database sebagai dasar perhitungan transaksi. |
| 2 | CR-02 | Validasi stok aktual sebelum pengurangan stok perlu diperiksa lebih lanjut. | Tambahkan validasi stok pada sisi server. |
| 3 | CR-03 | Pemeriksaan status sebelum penyelesaian pembelian belum terlihat pada handler yang diperiksa. | Pastikan pembelian hanya dapat diselesaikan satu kali. |
| 4 | CR-04 | Method perubahan stok belum memperlihatkan validasi stok negatif. | Tambahkan pemeriksaan terhadap jumlah stok akhir. |
| 5 | CR-05 | Nilai total transaksi perlu diverifikasi kembali sebelum disimpan. | Hitung ulang total pembayaran dan kembalian di server. |

Temuan tersebut merupakan hasil pemeriksaan statis terhadap bagian source code yang ditinjau. Pengujian langsung tetap diperlukan untuk memastikan perilaku aplikasi saat dijalankan.

## 5.3 Rekomendasi Pengembangan

Untuk meningkatkan kualitas aplikasi POS Minimart, beberapa pengembangan yang disarankan adalah:

1. **Memperkuat validasi transaksi**  
   Data harga, jumlah barang, diskon, dan pembayaran perlu diverifikasi kembali oleh server.

2. **Meningkatkan keamanan pengelolaan stok**  
   Sistem perlu memastikan jumlah stok tidak menjadi negatif akibat proses penjualan atau perubahan persediaan.

3. **Memastikan konsistensi transaksi pembelian**  
   Proses penyelesaian pembelian harus mencegah penambahan stok secara berulang.

4. **Meningkatkan ketepatan perhitungan**  
   Perhitungan subtotal, diskon, PPN, total pembayaran, dan kembalian sebaiknya dilakukan atau diverifikasi di sisi server.

5. **Melakukan pengujian ulang**  
   Setiap perubahan source code perlu diuji menggunakan skenario yang telah disusun pada dokumen metodologi pengujian.

## 5.4 Keterbatasan Pemeriksaan

Pemeriksaan pada laporan ini memiliki beberapa keterbatasan, yaitu:

- Analisis dilakukan melalui pemeriksaan source code.
- Aplikasi belum diuji secara langsung melalui seluruh skenario pengujian.
- Belum dilakukan pengukuran performa aplikasi.
- Rekomendasi perbaikan belum dapat dianggap sebagai perubahan yang telah diterapkan.
- Hasil aktual setiap skenario pengujian masih perlu diperoleh melalui pengujian aplikasi.

Oleh karena itu, kesimpulan dalam laporan ini terbatas pada bagian kode yang telah diperiksa dan tidak dimaksudkan sebagai pernyataan bahwa seluruh fungsi aplikasi telah berjalan tanpa kesalahan.

## 5.5 Penutup

Kegiatan code review memberikan gambaran mengenai struktur dan mekanisme kerja aplikasi POS Minimart, khususnya dalam pengelolaan transaksi penjualan, pembelian, dan persediaan barang.

Melalui pemeriksaan ini, beberapa bagian yang berpotensi menimbulkan ketidaksesuaian data dapat diidentifikasi dan diberikan rekomendasi perbaikan.

Diharapkan rekomendasi yang disusun dapat menjadi bahan pengembangan aplikasi agar proses transaksi lebih akurat, pengelolaan stok lebih konsisten, dan pencatatan data menjadi lebih dapat diandalkan.
