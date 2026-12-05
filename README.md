# KantinKita

Repositori dokumentasi dan manajemen kebutuhan proyek **KantinKita** untuk UTS Praktik GitHub mata kuliah Proyek Perangkat Lunak (INF 224102).

## Tujuan Singkat
**KantinKita** adalah aplikasi pengelolaan layanan kantin kampus yang dirancang untuk membantu kasir mencatat transaksi secara cepat, memudahkan mahasiswa memesan makanan melalui fitur preorder, membantu pemilik stan mengelola ketersediaan stok, serta memudahkan pengelola memantau laporan penjualan harian.

## Masalah Pengguna yang Ingin Diselesaikan
- **Antrean panjang saat jam istirahat:** Mahasiswa harus menunggu lama karena pemesanan dan pembayaran masih dilakukan secara manual di lokasi.
- **Pencatatan transaksi rentan salah:** Kasir kesulitan menghitung total pesanan dan merekap metode pembayaran secara akurat ketika ramai.
- **Ketidaksesuaian stok menu:** Mahasiswa sering memesan menu yang ternyata sudah habis karena stok stan tidak terpantau secara real-time.
- **Rekap penjualan lambat:** Pengelola kantin membutuhkan waktu lama untuk menyusun dan memfilter laporan penjualan harian.

## Ruang Lingkup Proyek (Rilis Pertama)
Pengembangan KantinKita pada rilis pertama mencakup:
- Pencatatan transaksi, perhitungan total otomatis, pemilihan metode pembayaran, dan pembuatan bukti transaksi oleh kasir.
- Pencarian menu, pembuatan preorder, pemilihan waktu pengambilan, dan pemantauan status pesanan oleh mahasiswa.
- Penambahan menu dan pembaruan ketersediaan stok oleh pemilik stan.
- Pemantauan dan penyaringan laporan penjualan harian oleh pengelola kantin.
- Dokumentasi kebutuhan perangkat lunak dan pelacakan pekerjaan menggunakan GitHub Issues, Labels, dan Git commit history.

## Daftar Berkas di Repositori
- `README.md` — Ringkasan proyek, masalah pengguna, ruang lingkup, dan struktur berkas repositori.
- `docs/visi-produk.md` — Visi produk dan pengguna sasaran KantinKita.
- `docs/ruang-lingkup.md` — Rincian fitur dalam ruang lingkup dan di luar ruang lingkup proyek.
- `docs/pengguna.md` — Profil dan peran pengguna sistem KantinKita.
- `docs/kebutuhan-fungsional.md` — Daftar kebutuhan fungsional utama sistem.
- `docs/kebutuhan-nonfungsional.md` — Daftar kebutuhan nonfungsional yang terukur.
- `docs/user-stories.md` — Kumpulan user story beserta prioritas dan rujukan Issue.
- `docs/acceptance-criteria.md` — Kriteria penerimaan (acceptance criteria) untuk Issue terkait.

## Cara Menggunakan Repositori
1. **Clone repositori** ke komputer lokal:
```bash
git clone https://github.com/YudhaRizkyAbdullahh/uts-kantinkita-23312064.git
cd uts-kantinkita-23312064
```
2. **Jelajahi dokumentasi proyek** di dalam folder `docs/` mulai dari `visi-produk.md`, `ruang-lingkup.md`, `pengguna.md`, `kebutuhan-fungsional.md`, `kebutuhan-nonfungsional.md`, `user-stories.md`, hingga `acceptance-criteria.md`.
3. **Pantau daftar kebutuhan dan progres** melalui tab **Issues** di GitHub dengan menyaring berdasarkan label (`kk-fitur`, `kk-prioritas-tinggi`, `kk-status-backlog`, `kk-status-dikerjakan`).
4. **Cek perubahan terbaru** dengan menjalankan `git pull origin main` dan periksa riwayat pembaruan dokumentasi melalui `git log --oneline`.
