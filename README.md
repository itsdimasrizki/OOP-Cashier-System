# CAHIER - Sistem Kasir (Point of Sale System)

## Deskripsi Proyek
CAHIER adalah sebuah aplikasi kasir berbasis Java dengan antarmuka grafis, yang dirancang untuk membantu pengelolaan transaksi penjualan, riwayat penjualan, dan stok barang di toko atau bisnis kecil.

Aplikasi ini menggunakan arsitektur Model-View-Controller (MVC) dengan implementasi koneksi database SQLite yang menggunakan mode Write-Ahead Logging (WAL) untuk kinerja yang lebih baik.

## Fitur Utama
- Sistem Login dengan pengecekan username dan password menggunakan database.
- Menu utama berisi navigasi ke fitur:
  - Transaksi Baru: Membuat transaksi penjualan baru.
  - Riwayat Penjualan: Melihat riwayat transaksi yang telah dilakukan.
  - Cek Stok Barang: Memantau stok barang yang tersedia.
  - Logout: Keluar dari aplikasi.
- Koneksi database SQLite yang dijalankan secara paralel di background untuk mempercepat startup aplikasi.
- Tampilan antarmuka yang responsif dan modern menggunakan Java Swing.

## Tech Stack
- Bahasa Pemrograman: Java
- Framework UI: Swing
- Database: SQLite
- Build System: Ant (terlihat dari adanya berkas build.xml)

## Dokumentasi Singkat Struktur Project
- `src/Model/`: Kelas-kelas yang berhubungan dengan data dan koneksi database
  - `Connector.java`: Koneksi database SQLite dengan mode WAL.
  - `Data/`: Model data seperti `Barang`, `User`, `Transaksi`, dll.

- `src/View/`: Kelas yang menangani tampilan user interface (GUI) dengan JFrame dan JPanel.

- `src/Controller/`: Kelas kontrol yang mengatur logika aplikasi dan interaksi antara Model dan View.

- `src/Main/`: Kelas utama yang memulai aplikasi dan thread untuk koneksi database.

## Cara Menjalankan
1. Pastikan Java dan Ant sudah terinstall di sistem Anda.
2. Clone repository ini.
3. Jalankan `ant` di direktori project untuk membangun aplikasi.
4. Jalankan file hasil build atau main class `Main.MainAPP` menggunakan Java.

## Lisensi
Proyek ini menggunakan lisensi bebas, silakan lihat keterangan lisensi di setiap file sumber jika ada.

---

Terima kasih telah menggunakan CAHIER!