# 04. Rekomendasi Perbaikan

## 4.1 Pendahuluan

Berdasarkan hasil pemeriksaan source code pada modul penjualan, pembelian, dan pengelolaan stok, terdapat beberapa bagian yang dapat ditingkatkan untuk menjaga ketepatan data transaksi serta konsistensi persediaan barang.

Rekomendasi perbaikan dalam dokumen ini disusun berdasarkan temuan awal pada dokumen `03_Analisis_Pengujian.md`.

Perbaikan yang dibahas masih berupa usulan teknis dan belum dinyatakan telah diterapkan pada source code aplikasi.

## 4.2 Rekomendasi pada Modul Penjualan

### CR-01: Validasi Data Transaksi dari Sisi Server

**Temuan:**

Data transaksi seperti harga, jumlah barang, subtotal, diskon, dan pembayaran diterima melalui request POST.

**Risiko:**

Data yang dikirimkan oleh browser dapat diubah sebelum diterima oleh server. Jika nilai tersebut langsung digunakan tanpa verifikasi, terdapat risiko ketidaksesuaian nilai transaksi.

**Rekomendasi:**

- Ambil kembali harga barang berdasarkan ID barang dari database.
- Periksa apakah barang masih tersedia.
- Validasi jumlah barang harus berupa bilangan positif.
- Hitung ulang subtotal berdasarkan harga dari database dan jumlah barang.
- Hitung ulang diskon, PPN, dan total pembayaran di sisi server.
- Jangan menjadikan nilai perhitungan dari JavaScript sebagai satu-satunya sumber data transaksi.

**Contoh pendekatan:**

```php
// Ambil data barang berdasarkan ID dari database
$barang = $modelBarang->readOne($barang_id);

if (!$barang) {
    throw new Exception("Barang tidak ditemukan.");
}

if ($jumlah <= 0) {
    throw new Exception("Jumlah barang harus lebih dari nol.");
}

// Gunakan harga dari database
$harga = (float) $barang['harga'];
$subtotal = $harga * $jumlah;
```

Kode tersebut merupakan ilustrasi pendekatan validasi, bukan perubahan yang sudah diterapkan pada aplikasi.

### CR-02: Validasi Stok Sebelum Penjualan

**Temuan:**

Modul penjualan mengurangi stok melalui method `updateStok()` dengan memberikan nilai jumlah negatif.

**Risiko:**

Apabila jumlah barang yang dijual melebihi stok aktual, terdapat risiko stok menjadi negatif apabila tidak ada validasi yang memadai.

**Rekomendasi:**

- Ambil stok barang terbaru dari database sebelum transaksi disimpan.
- Bandingkan stok tersedia dengan jumlah yang akan dijual.
- Tolak transaksi apabila jumlah pembelian melebihi stok.
- Lakukan pemeriksaan stok dan pengurangan stok dalam transaksi database.
- Pertimbangkan penguncian baris database ketika menangani transaksi bersamaan.

**Contoh pendekatan:**

```php
if ($jumlah > $barang['stok']) {
    throw new Exception("Stok barang tidak mencukupi.");
}
```

Validasi perlu dilakukan di sisi server agar tidak hanya bergantung pada pembatasan jumlah melalui tampilan aplikasi.

## 4.3 Rekomendasi pada Modul Pembelian

### CR-03: Mencegah Penyelesaian Pembelian Berulang

**Temuan:**

Pada handler penyelesaian pembelian, program mengubah status menjadi `completed` dan menambahkan jumlah barang ke stok.

**Risiko:**

Apabila transaksi yang sudah selesai dapat diproses kembali, stok berpotensi bertambah lebih dari satu kali.

**Rekomendasi:**

- Periksa status transaksi sebelum menjalankan proses penyelesaian.
- Proses penambahan stok hanya jika status sebelumnya masih `pending`.
- Simpan perubahan status dan penambahan stok dalam satu transaksi database.
- Tolak permintaan penyelesaian apabila transaksi sudah berstatus `completed`.

**Contoh pendekatan:**

```php
if ($pembelian['status'] !== 'pending') {
    throw new Exception("Transaksi pembelian sudah diproses.");
}
```

Pemeriksaan tersebut perlu dilakukan sebelum stok ditambahkan.

## 4.4 Rekomendasi pada Pengelolaan Stok

### CR-04: Mencegah Stok Bernilai Negatif

**Temuan:**

Method `updateStok()` pada `models/Barang.php` menggunakan operasi penjumlahan terhadap stok:

```sql
UPDATE barang
SET stok = stok + :jumlah
WHERE id = :id
```

**Risiko:**

Method tersebut menerima nilai positif maupun negatif. Tanpa validasi tambahan, perubahan stok dapat menghasilkan jumlah yang tidak sesuai dengan kondisi persediaan.

**Rekomendasi:**

- Pastikan stok akhir tidak kurang dari nol.
- Validasi jumlah perubahan stok sebelum query dijalankan.
- Gunakan transaksi database untuk perubahan stok yang berkaitan dengan transaksi penjualan atau pembelian.
- Catat alasan perubahan stok agar riwayat persediaan dapat ditelusuri.

**Contoh pendekatan:**

```php
if ($stokSaatIni + $jumlah < 0) {
    throw new Exception("Stok tidak boleh kurang dari nol.");
}
```

Pemeriksaan stok saat ini dan proses perubahan stok sebaiknya dilakukan secara aman agar tidak menimbulkan masalah ketika terdapat beberapa transaksi secara bersamaan.

## 4.5 Rekomendasi Validasi Perhitungan Transaksi

### CR-05: Menghitung Ulang Total Transaksi di Server

**Temuan:**

Nilai diskon, PPN, total harga, pembayaran, dan kembalian diterima melalui data POST pada proses penjualan.

**Risiko:**

Nilai transaksi yang tersimpan dapat berbeda dari hasil perhitungan sebenarnya apabila data yang dikirimkan dari browser telah diubah.

**Rekomendasi:**

- Hitung subtotal berdasarkan harga barang dari database.
- Hitung diskon berdasarkan aturan yang ditetapkan aplikasi.
- Hitung PPN berdasarkan ketentuan yang digunakan aplikasi.
- Hitung total akhir setelah diskon dan PPN.
- Pastikan pembayaran tidak kurang dari total transaksi.
- Hitung kembalian berdasarkan selisih pembayaran dan total akhir.

**Contoh pendekatan:**

```php
$totalAkhir = $subtotal - $diskon + $ppn;

if ($totalBayar < $totalAkhir) {
    throw new Exception("Pembayaran tidak mencukupi.");
}

$kembalian = $totalBayar - $totalAkhir;
```

Rumus tersebut merupakan ilustrasi. Implementasi akhirnya harus mengikuti aturan perhitungan yang benar-benar digunakan oleh aplikasi.

## 4.6 Prioritas Perbaikan

Berdasarkan potensi dampaknya terhadap transaksi dan persediaan, rekomendasi perbaikan dapat disusun berdasarkan prioritas berikut.

| Prioritas | Kode Temuan | Rekomendasi | Alasan |
|---|---|---|---|
| 1 | CR-01 | Validasi data transaksi di server | Menjaga keakuratan data transaksi. |
| 2 | CR-02 | Validasi stok sebelum penjualan | Mencegah penjualan melebihi stok tersedia. |
| 3 | CR-03 | Mencegah penyelesaian pembelian berulang | Menghindari penambahan stok ganda. |
| 4 | CR-04 | Mencegah stok negatif | Menjaga konsistensi data persediaan. |
| 5 | CR-05 | Menghitung ulang total transaksi di server | Menjaga ketepatan pembayaran dan kembalian. |

## 4.7 Rencana Verifikasi Setelah Perbaikan

Setelah rekomendasi diterapkan, diperlukan pengujian ulang untuk memastikan perubahan berjalan sesuai kebutuhan.

| No. | Skenario Verifikasi | Hasil yang Diharapkan |
|---|---|---|
| 1 | Mengubah harga barang melalui data request | Server tetap menggunakan harga yang tersimpan di database. |
| 2 | Menjual barang melebihi stok tersedia | Transaksi ditolak. |
| 3 | Menjual barang dengan jumlah nol atau negatif | Transaksi ditolak. |
| 4 | Menyelesaikan pembelian yang masih pending | Status berubah menjadi completed dan stok bertambah satu kali. |
| 5 | Menyelesaikan kembali pembelian yang sudah completed | Proses ditolak dan stok tidak bertambah kembali. |
| 6 | Mengurangi stok melebihi jumlah tersedia | Perubahan ditolak. |
| 7 | Mengirim nilai pembayaran yang tidak sesuai | Server menghitung ulang total dan memvalidasi pembayaran. |

Skenario tersebut merupakan rencana verifikasi setelah perbaikan, bukan hasil pengujian yang sudah dilakukan.

## 4.8 Kesimpulan

Rekomendasi perbaikan difokuskan pada lima aspek utama, yaitu validasi data transaksi, pemeriksaan stok sebelum penjualan, pencegahan penyelesaian pembelian berulang, pencegahan stok negatif, serta perhitungan ulang total transaksi di sisi server.

Penerapan rekomendasi tersebut diharapkan dapat meningkatkan keandalan proses transaksi dan menjaga konsistensi persediaan barang.

Setiap perubahan perlu disertai pengujian ulang agar dapat dipastikan bahwa perbaikan tidak menimbulkan masalah baru pada bagian aplikasi lainnya.
