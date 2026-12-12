# 01. PROFIL APLIKASI POS MINIMART

## 1.1 Gambaran Umum Aplikasi

POS Minimart merupakan aplikasi berbasis web yang dirancang untuk membantu pengelolaan kegiatan operasional minimarket, terutama dalam proses transaksi penjualan, pembelian barang, dan pengelolaan persediaan.

Aplikasi ini menyediakan sistem pencatatan transaksi yang terintegrasi dengan pengelolaan data barang sehingga informasi persediaan dapat dikelola melalui sistem.

Dalam kegiatan operasional minimarket, proses transaksi dan pengelolaan stok merupakan bagian yang saling berkaitan. Oleh karena itu, aplikasi POS Minimart menyediakan beberapa modul yang mendukung aktivitas tersebut.

Melalui kegiatan Code Review, pemeriksaan akan difokuskan pada bagaimana aplikasi mengelola proses transaksi, menghitung nilai pembayaran, serta melakukan perubahan data persediaan.

## 1.2 Tujuan Aplikasi

Aplikasi POS Minimart memiliki beberapa tujuan, yaitu:

1. Mempermudah proses pencatatan transaksi penjualan.
2. Membantu pengelolaan transaksi pembelian barang.
3. Mempermudah pengelolaan persediaan barang.
4. Menyediakan informasi jumlah stok barang.
5. Membantu pengelolaan data pelanggan dan vendor.
6. Menyediakan informasi laporan penjualan dan pembelian.
7. Membantu proses administrasi operasional minimarket.

## 1.3 Teknologi yang Digunakan

Berdasarkan struktur source code, aplikasi POS Minimart menggunakan teknologi berikut:

| No. | Teknologi | Fungsi |
|---|---|---|
| 1 | PHP | Menangani proses backend aplikasi. |
| 2 | MySQL | Menyimpan dan mengelola data aplikasi. |
| 3 | PDO | Menghubungkan aplikasi PHP dengan database. |
| 4 | HTML | Membentuk struktur halaman aplikasi. |
| 5 | CSS | Mengatur tampilan antarmuka. |
| 6 | JavaScript | Mendukung interaksi pada halaman aplikasi. |
| 7 | Apache | Menjalankan aplikasi melalui web server. |

## 1.4 Modul Utama Aplikasi

Berdasarkan struktur program, terdapat beberapa modul yang mendukung kegiatan operasional minimarket.

### A. Modul Transaksi Penjualan

Modul penjualan digunakan untuk mencatat transaksi pembelian barang oleh pelanggan.

Beberapa komponen yang berkaitan dengan modul ini adalah:

- Pencarian barang.
- Penambahan barang ke keranjang.
- Pengaturan jumlah barang.
- Perhitungan total transaksi.
- Perhitungan pembayaran.
- Perhitungan uang kembalian.
- Pencatatan transaksi penjualan.

File terkait:

- `penjualan.php`
- `models/Penjualan.php`
- `struk.php`

### B. Modul Transaksi Pembelian

Modul pembelian digunakan untuk mengelola pencatatan pembelian barang dari vendor atau pemasok.

Modul ini berkaitan dengan pencatatan informasi pembelian, detail barang, nilai transaksi, tanggal pembelian, dan status pembelian.

File terkait:

- `pembelian.php`
- `models/Pembelian.php`

### C. Modul Manajemen Persediaan

Modul persediaan digunakan untuk melihat dan mengelola informasi stok barang yang tersedia.

Pengelolaan persediaan diperlukan untuk membantu memastikan ketersediaan barang dalam kegiatan penjualan.

File terkait:

- `stok.php`
- `models/Barang.php`

### D. Modul Manajemen Barang

Modul ini digunakan untuk mengelola informasi barang yang tersedia dalam sistem.

Informasi barang berkaitan dengan identitas barang, kategori, harga, dan jumlah persediaan.

File terkait:

- `barang.php`
- `models/Barang.php`

### E. Modul Manajemen Customer

Modul customer digunakan untuk mengelola informasi pelanggan yang tercatat dalam aplikasi.

File terkait:

- `customer.php`
- `models/Customer.php`

### F. Modul Manajemen Vendor

Modul vendor digunakan untuk mengelola informasi pemasok yang berhubungan dengan proses pembelian barang.

File terkait:

- `vendor.php`
- `models/Vendor.php`

### G. Modul Laporan Transaksi

Aplikasi menyediakan halaman laporan untuk menampilkan informasi transaksi pembelian dan penjualan.

File terkait:

- `laporan_penjualan.php`
- `laporan_pembelian.php`

## 1.5 Gambaran Alur Transaksi Penjualan

Secara umum, proses transaksi penjualan pada aplikasi POS Minimart dapat digambarkan melalui tahapan berikut:

1. Pengguna masuk ke aplikasi.
2. Pengguna membuka halaman transaksi penjualan.
3. Pengguna mencari barang yang akan dijual.
4. Barang ditambahkan ke dalam keranjang transaksi.
5. Pengguna menentukan jumlah barang.
6. Sistem menghitung nilai transaksi.
7. Pengguna memasukkan jumlah pembayaran.
8. Sistem memproses informasi transaksi.
9. Data transaksi disimpan dan informasi struk dapat ditampilkan.

Alur tersebut menjadi salah satu fokus pemeriksaan karena berkaitan dengan perhitungan transaksi dan pengelolaan data penjualan.

## 1.6 Gambaran Alur Transaksi Pembelian

Proses pembelian barang merupakan aktivitas yang berkaitan dengan pengadaan persediaan dari vendor.

Secara umum, prosesnya meliputi:

1. Pengguna membuka halaman pembelian.
2. Pengguna memilih vendor.
3. Pengguna menentukan barang yang akan dibeli.
4. Pengguna memasukkan jumlah dan harga barang.
5. Sistem menghitung nilai pembelian.
6. Data pembelian dicatat dalam sistem.
7. Status pembelian dapat dikelola melalui aplikasi.
8. Informasi pembelian dapat dilihat melalui laporan.

Pemeriksaan terhadap proses ini diperlukan untuk mengetahui kesesuaian pencatatan transaksi dan perubahan status pembelian.

## 1.7 Gambaran Pengelolaan Persediaan

Persediaan barang merupakan salah satu bagian penting dalam operasional minimarket.

Aplikasi menyediakan modul stok yang digunakan untuk melihat informasi persediaan barang.

Beberapa aspek yang menjadi perhatian dalam pengelolaan persediaan meliputi:

- Informasi jumlah stok barang.
- Penambahan persediaan.
- Pengurangan persediaan.
- Penyesuaian stok.
- Pemantauan ketersediaan barang.

Pengelolaan stok perlu diperiksa karena perubahan persediaan harus sesuai dengan aktivitas transaksi yang dilakukan.

## 1.8 Struktur Source Code

Berikut merupakan struktur utama source code aplikasi POS Minimart:

```text
pos_minimart/
│
├── assets/
│   └── css/
│       ├── dynamic.php
│       └── style.css
│
├── config/
│   ├── config.php
│   └── database.php
│
├── database/
│   ├── pos_minimart.sql
│   └── schema.sql
│
├── models/
│   ├── Barang.php
│   ├── Customer.php
│   ├── KategoriBarang.php
│   ├── Pembelian.php
│   ├── Pengaturan.php
│   ├── Penjualan.php
│   ├── User.php
│   └── Vendor.php
│
├── barang.php
├── customer.php
├── dashboard.php
├── index.php
├── install.php
├── kategori.php
├── laporan_pembelian.php
├── laporan_penjualan.php
├── login.php
├── logout.php
├── pembelian.php
├── pengaturan.php
├── penjualan.php
├── sidebar.php
├── stok.php
├── struk.php
├── unauthorized.php
├── users.php
└── vendor.php
```

## 1.9 Ruang Lingkup Code Review

Pemeriksaan source code pada laporan ini difokuskan pada beberapa aspek berikut:

1. Proses pengolahan transaksi penjualan.
2. Proses pencatatan transaksi pembelian.
3. Perhitungan total dan pembayaran.
4. Validasi jumlah barang yang ditransaksikan.
5. Pengelolaan perubahan stok barang.
6. Konsistensi penyimpanan data transaksi.
7. Pengelolaan informasi customer dan vendor.
8. Pembatasan akses terhadap fitur aplikasi.

## 1.10 Kesimpulan

Aplikasi POS Minimart memiliki sejumlah modul yang mendukung kegiatan operasional minimarket, terutama dalam pengelolaan transaksi dan persediaan barang.

Keterkaitan antara transaksi penjualan, transaksi pembelian, dan pengelolaan stok menjadi aspek penting yang perlu diperhatikan dalam pemeriksaan source code.

Oleh karena itu, Code Review pada laporan ini akan lebih difokuskan pada proses bisnis transaksi dan pengelolaan persediaan untuk mengidentifikasi kemungkinan kekurangan implementasi serta memberikan rekomendasi perbaikan.
