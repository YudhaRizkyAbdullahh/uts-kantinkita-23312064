# Ruang Lingkup Proyek KantinKita

## Fitur Dalam Ruang Lingkup (In-Scope - Rilis Pertama)
1. **Manajemen Transaksi Kasir:** Login kasir, pencatatan transaksi, perhitungan total otomatis, pencatatan metode pembayaran, penerbitan bukti transaksi, dan pembatalan sesuai aturan.
2. **Pemesanan Preorder Mahasiswa:** Pencarian menu berdasarkan nama, tampilan harga menu, pembuatan preorder, pemilihan waktu pengambilan, dan pelacakan status pesanan.
3. **Pengelolaan Menu dan Stok Stan:** Penambahan menu baru, pembaruan jumlah stok, serta pemblokiran otomatis pemesanan untuk menu yang habis.
4. **Laporan Penjualan Pengelola:** Ringkasan laporan penjualan harian serta penyaringan data laporan berdasarkan tanggal.
5. **Riwayat dan Penanganan Koneksi:** Tampilan riwayat transaksi/pesanan dan pesan peringatan jelas apabila koneksi jaringan terputus.

## Fitur Di Luar Ruang Lingkup (Out-of-Scope - Rilis Pertama)
1. **Integrasi Payment Gateway Otomatis (Virtual Account/E-Wallet API):** Pada rilis pertama, pencatatan pembayaran non-tunai masih dilakukan melalui konfirmasi kasir, bukan verifikasi otomatis dari penyedia gerbang pembayaran.
   - **Alasan Pengecualian:** Integrasi payment gateway membutuhkan proses verifikasi legalitas akun bisnis, biaya transaksi per pembayaran (MDR), serta pengujian keamanan transaksi dan callback webhook yang kompleks sehingga berisiko menunda jadwal peluncuran fitur inti kantin.
2. **Layanan Pengantaran ke Ruang Kelas (Delivery):** Rilis pertama hanya melayani pengambilan langsung di kantin (pickup/preorder).
   - **Alasan Pengecualian:** Memerlukan manajemen kurir internal dan kebijakan pengantaran antar-gedung yang berada di luar fokus utama efisiensi antrean di area kantin.
3. **Sistem Poin Loyalitas dan Voucher Promo:** Pengelolaan diskon bertingkat dan poin pelanggan belum disertakan pada versi awal.
