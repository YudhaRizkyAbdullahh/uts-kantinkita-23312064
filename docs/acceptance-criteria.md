# Acceptance Criteria KantinKita

Dokumen ini merinci kriteria penerimaan untuk beberapa Issue utama pada rilis pertama KantinKita.

## 1. Issue #5 - Kasir dapat mencatat transaksi
- Kasir dapat memilih satu atau beberapa item menu serta menentukan jumlah porsi sebelum menyimpan transaksi.
- Setiap transaksi tersimpan bersama nomor transaksi unik, stempel waktu, dan identitas kasir yang aktif.
- Stok menu yang terjual otomatis berkurang sesuai kuantitas pada transaksi.

## 2. Issue #9 - Mahasiswa dapat membuat preorder
- Mahasiswa hanya dapat menambahkan menu yang berstatus tersedia (stok lebih dari 0) ke dalam preorder.
- Sistem menghasilkan kode/nomor pesanan unik setelah preorder berhasil dikirim.
- Preorder baru otomatis berstatus **Menunggu** dan langsung tampil pada daftar pesanan kasir.

## 3. Issue #15 - Menu habis tidak dapat dipesan
- Menu dengan stok bernilai 0 menampilkan penanda visual **Habis** secara jelas.
- Tombol pesan atau tambah ke keranjang dinonaktifkan untuk menu yang stoknya 0.
- Sistem menolak pengiriman pesanan jika jumlah yang diminta melebihi sisa stok saat ini.

## 4. Issue #16 - Pengelola dapat melihat laporan penjualan harian
- Halaman laporan menampilkan jumlah transaksi selesai dan total omzet pada hari berjalan.
- Transaksi yang berstatus **Dibatalkan** tidak dihitung dalam total pendapatan bersih.
- Angka ringkasan laporan konsisten dengan rincian transaksi yang tersimpan di basis data.
