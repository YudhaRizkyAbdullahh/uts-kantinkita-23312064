# Kebutuhan Nonfungsional KantinKita

Daftar kebutuhan nonfungsional terukur untuk memastikan kualitas layanan KantinKita:

1. **KNF-01 - Kinerja (Performance):** Waktu respons pencarian menu dan pembaruan perhitungan total transaksi maksimal **2 detik** pada beban puncak hingga 100 pengguna aktif bersamaan di jam istirahat.
2. **KNF-02 - Ketersediaan (Availability):** Sistem memiliki target ketersediaan minimal **99%** selama jam operasional kantin kampus (Senin-Sabtu, pukul 07.00-17.00 WIB).
3. **KNF-03 - Keamanan Akses (Security):** Akses modul kasir, pemilik stan, dan pengelola dilindungi autentikasi dengan password terenkripsi (hashing) serta pemisahan hak akses berbasis peran (Role-Based Access Control).
4. **KNF-04 - Ketahanan Koneksi & Kebergunaan (Usability & Reliability):** Apabila koneksi jaringan terputus, sistem menampilkan pesan peringatan berbahasa Indonesia yang mudah dipahami dalam waktu maksimal **3 detik** tanpa menampilkan stack trace teknis dan tanpa langsung menghapus isian form pengguna.
