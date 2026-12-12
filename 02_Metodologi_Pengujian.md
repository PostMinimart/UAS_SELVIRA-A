# 02. METODOLOGI PENGUJIAN

## 2.1 Pendahuluan

Metodologi pengujian merupakan tahapan yang digunakan untuk menentukan pendekatan dalam memeriksa fungsi dan kualitas source code aplikasi POS Minimart.

Pada laporan ini, pengujian difokuskan pada proses transaksi penjualan, transaksi pembelian, serta pengelolaan persediaan barang.

Ketiga bagian tersebut memiliki hubungan dalam kegiatan operasional minimarket karena transaksi yang dilakukan dapat memengaruhi informasi dan jumlah stok barang.

Pengujian dirancang untuk mengidentifikasi kemungkinan kesalahan dalam proses pengolahan transaksi, perhitungan pembayaran, serta perubahan persediaan.

## 2.2 Tujuan Pengujian

Tujuan pengujian yang dilakukan meliputi:

1. Memeriksa proses pencatatan transaksi penjualan.
2. Memeriksa proses pencatatan transaksi pembelian.
3. Menilai kesesuaian perhitungan total transaksi.
4. Memeriksa pengelolaan jumlah barang dalam keranjang.
5. Memeriksa mekanisme perubahan stok barang.
6. Mengidentifikasi kemungkinan kesalahan dalam penyimpanan data transaksi.
7. Memeriksa validasi terhadap data yang tidak sesuai.

## 2.3 Metode Pengujian

Metode yang digunakan dalam pemeriksaan aplikasi POS Minimart adalah sebagai berikut.

### A. Black Box Testing

Black Box Testing digunakan untuk menyusun pengujian berdasarkan masukan dan keluaran yang diharapkan dari fitur aplikasi.

Pengujian difokuskan pada proses transaksi, pengelolaan jumlah barang, dan perhitungan pembayaran.

### B. White Box Testing

White Box Testing digunakan untuk memeriksa struktur dan alur program secara langsung.

Pemeriksaan dilakukan terhadap proses pengolahan data, percabangan, pemanggilan fungsi, serta interaksi antara halaman aplikasi dan model.

### C. Functional Testing

Functional Testing digunakan untuk menilai kesesuaian fungsi aplikasi dengan kebutuhan operasional minimarket.

### D. Negative Testing

Negative Testing digunakan untuk menyusun skenario yang melibatkan input tidak valid, seperti jumlah barang yang tidak sesuai atau pembayaran yang kurang dari total transaksi.

### E. Code Inspection

Code Inspection dilakukan dengan membaca dan menganalisis source code untuk menemukan potensi kesalahan implementasi serta kekurangan pada logika program.

## 2.4 Ruang Lingkup Pengujian

Pemeriksaan difokuskan pada empat bagian utama.

| No. | Modul | Fokus Pemeriksaan |
|---|---|---|
| 1 | Transaksi Penjualan | Pengelolaan keranjang, perhitungan total, pembayaran, dan pencatatan transaksi. |
| 2 | Transaksi Pembelian | Pencatatan pembelian, detail barang, dan perubahan status transaksi. |
| 3 | Manajemen Persediaan | Penambahan, pengurangan, dan penyesuaian stok barang. |
| 4 | Pengelolaan Barang | Informasi harga, jumlah stok, dan data barang. |

## 2.5 Lingkungan Pengujian

Lingkungan yang direncanakan untuk pemeriksaan aplikasi adalah sebagai berikut.

| Komponen | Keterangan |
|---|---|
| Sistem Operasi | Windows |
| Web Server | Apache |
| Database | MySQL |
| Bahasa Pemrograman | PHP |
| Database Connection | PDO |
| Local Development | Laragon |
| Code Editor | Visual Studio Code |
| Browser | Google Chrome |

## 2.6 Persiapan Pengujian

Sebelum melakukan pemeriksaan, beberapa persiapan yang diperlukan adalah:

1. Menyiapkan source code aplikasi POS Minimart.
2. Memastikan konfigurasi database tersedia.
3. Menyiapkan database aplikasi.
4. Mengidentifikasi file yang berkaitan dengan transaksi dan persediaan.
5. Memeriksa hubungan antara halaman aplikasi dan model.
6. Menentukan skenario pengujian berdasarkan fungsi yang tersedia.

## 2.7 Skenario Pengujian Transaksi Penjualan

Pengujian transaksi penjualan difokuskan pada proses pemilihan barang, pengelolaan keranjang, perhitungan transaksi, dan penyimpanan data.

File yang menjadi perhatian:

- `penjualan.php`
- `models/Penjualan.php`
- `models/Barang.php`
- `struk.php`

| ID | Skenario Pengujian | Hasil yang Diharapkan |
|---|---|---|
| TP-001 | Mencari barang berdasarkan nama | Sistem menampilkan barang sesuai kata kunci. |
| TP-002 | Menambahkan barang ke keranjang | Barang berhasil dimasukkan ke keranjang. |
| TP-003 | Menambahkan barang yang sama beberapa kali | Sistem mengelola jumlah barang dalam satu keranjang. |
| TP-004 | Mengubah jumlah barang | Sistem memperbarui jumlah dan subtotal. |
| TP-005 | Menghapus barang dari keranjang | Barang dihapus dari daftar transaksi. |
| TP-006 | Menambahkan barang dengan stok kosong | Sistem menolak penambahan barang. |
| TP-007 | Memasukkan jumlah barang melebihi stok | Sistem membatasi jumlah barang sesuai persediaan. |
| TP-008 | Memasukkan diskon barang | Sistem menghitung pengurangan harga sesuai ketentuan. |
| TP-009 | Memasukkan diskon transaksi | Sistem memperbarui nilai total transaksi. |
| TP-010 | Memasukkan pembayaran kurang dari total | Sistem menolak pembayaran yang tidak mencukupi. |
| TP-011 | Memasukkan pembayaran lebih dari total | Sistem menghitung uang kembalian. |
| TP-012 | Menyimpan transaksi penjualan | Data transaksi dan detail penjualan tercatat. |

## 2.8 Skenario Pengujian Transaksi Pembelian

Pengujian transaksi pembelian bertujuan memeriksa proses pencatatan pengadaan barang dari vendor.

File yang menjadi perhatian:

- `pembelian.php`
- `models/Pembelian.php`
- `models/Barang.php`

| ID | Skenario Pengujian | Hasil yang Diharapkan |
|---|---|---|
| TP-013 | Membuat transaksi pembelian baru | Data transaksi pembelian berhasil dicatat. |
| TP-014 | Memilih vendor dalam transaksi | Informasi vendor tercatat pada transaksi. |
| TP-015 | Menambahkan beberapa barang | Detail barang tersimpan sesuai transaksi. |
| TP-016 | Memasukkan jumlah pembelian | Sistem mencatat jumlah barang yang dibeli. |
| TP-017 | Memeriksa perhitungan total pembelian | Total sesuai dengan jumlah dan harga barang. |
| TP-018 | Menyimpan transaksi pembelian | Transaksi tercatat dengan status awal yang sesuai. |
| TP-019 | Menyelesaikan transaksi pembelian | Status transaksi berubah menjadi completed. |
| TP-020 | Memproses transaksi yang sudah selesai | Sistem mencegah perubahan stok akibat pemrosesan berulang. |

## 2.9 Skenario Pengujian Manajemen Persediaan

Pengujian persediaan difokuskan pada perubahan jumlah stok akibat aktivitas pembelian dan penjualan.

File yang menjadi perhatian:

- `stok.php`
- `models/Barang.php`
- `models/Pembelian.php`
- `models/Penjualan.php`

| ID | Skenario Pengujian | Hasil yang Diharapkan |
|---|---|---|
| TP-021 | Melihat jumlah stok barang | Sistem menampilkan jumlah stok yang tersimpan. |
| TP-022 | Menambah jumlah stok | Persediaan bertambah sesuai jumlah yang dimasukkan. |
| TP-023 | Mengurangi jumlah stok | Persediaan berkurang sesuai jumlah pengurangan. |
| TP-024 | Melakukan penyesuaian stok | Sistem memperbarui jumlah persediaan. |
| TP-025 | Memasukkan jumlah penyesuaian negatif yang melebihi stok | Sistem mencegah jumlah persediaan menjadi negatif. |
| TP-026 | Memeriksa barang dengan stok minimum | Sistem menampilkan barang yang mencapai batas stok minimum. |
| TP-027 | Memeriksa perubahan stok setelah pembelian selesai | Jumlah stok bertambah sesuai transaksi pembelian. |
| TP-028 | Memeriksa perubahan stok setelah penjualan | Jumlah stok berkurang sesuai transaksi penjualan. |

## 2.10 Skenario Pengujian Pengelolaan Barang

| ID | Skenario Pengujian | Hasil yang Diharapkan |
|---|---|---|
| TP-029 | Memasukkan data barang baru | Data barang berhasil disimpan. |
| TP-030 | Mengubah harga barang | Informasi harga berhasil diperbarui. |
| TP-031 | Memasukkan harga bernilai negatif | Sistem menolak nilai yang tidak valid. |
| TP-032 | Mengubah informasi stok minimum | Nilai stok minimum berhasil diperbarui. |
| TP-033 | Menghapus barang yang memiliki riwayat transaksi | Sistem menangani keterkaitan data dengan benar. |

## 2.11 Kriteria Pemeriksaan

Pemeriksaan dilakukan dengan memperhatikan beberapa kriteria berikut:

| No. | Kriteria | Penjelasan |
|---|---|---|
| 1 | Validasi Input | Memastikan data yang diterima sesuai ketentuan. |
| 2 | Akurasi Perhitungan | Memastikan total transaksi dihitung dengan benar. |
| 3 | Konsistensi Data | Memastikan perubahan data tersimpan secara konsisten. |
| 4 | Pengelolaan Stok | Memastikan jumlah persediaan sesuai aktivitas transaksi. |
| 5 | Penanganan Kesalahan | Memastikan aplikasi menangani kondisi tidak valid. |
| 6 | Keamanan Transaksi | Memastikan proses transaksi tidak mudah dimanipulasi melalui input pengguna. |

## 2.12 Dokumentasi Pemeriksaan

Dokumentasi pemeriksaan disusun berdasarkan modul yang diperiksa.

Struktur penyimpanan dokumentasi:

```text
DOKUMENTASI/
│
├── pengujian/
│   ├── transaksi_penjualan/
│   ├── transaksi_pembelian/
│   └── persediaan/
│
├── temuan/
│
└── perbaikan/
```

Dokumentasi dapat berupa potongan source code, hasil analisis, dan screenshot yang mendukung proses pemeriksaan.

## 2.13 Kesimpulan

Metodologi pengujian ini disusun untuk memberikan pedoman dalam memeriksa transaksi penjualan, transaksi pembelian, serta pengelolaan persediaan pada aplikasi POS Minimart.

Sebanyak 33 skenario pengujian dirancang untuk mencakup berbagai kondisi input dan proses pengolahan data.

Hasil pemeriksaan selanjutnya akan digunakan untuk menganalisis potensi kesalahan, memberikan kritik terhadap implementasi program, serta menyusun rekomendasi perbaikan source code.
