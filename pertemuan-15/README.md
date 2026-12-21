# PWD – Pertemuan 15 (DELETE melalui POST dan Integrasi CRUD)
## Identitas Pengembangan
- Mata kuliah: Pemrograman Web Dasar
- Pertemuan: 15
- Topik: CRUD – DELETE melalui POST dan Persiapan UAS
- Direktori pengembangan: `pertemuan - 15/`
- Baseline: Kode final P14
## Ruang Lingkup P15
Pengembangan P15 melanjutkan aplikasi P14 dengan menambahkan operasi DELETE pada tabel
`tbl_kontak_nim` serta mengintegrasikan operasi CRUD.
Ruang lingkup pengembangan meliputi:
1. Penambahan formulir Delete pada halaman READ.
2. Pengiriman permintaan penghapusan menggunakan metode POST setelah konfirmasi pengguna.
3. Pemeriksaan metode HTTP dan validasi *primary key* .
4. Eksekusi DELETE menggunakan MySQLi *Prepared Statement* dengan kondisi WHERE berdasarkan
*primary key* .
5. Penerapan PRG dan *flash message* berbasis session.
6. Integrasi dan pengujian CREATE, READ, UPDATE, dan DELETE pada satu tabel.
7. Identifikasi dan perbaikan galat serta pembaruan dokumentasi.
8. Pengelolaan perkembangan kode menggunakan Git/GitHub.
Operasi CREATE, READ, dan UPDATE dari P14 tetap dipertahankan. Pengelolaan data lebih dari satu
tabel tidak termasuk dalam pembahasan P15.
## Catatan Tahapan Pengembangan
### Tahap A – Pendahuluan
- Posisi P15: Melanjutkan aplikasi P14 dengan menambahkan operasi DELETE dan mengintegrasikan
CRUD.
- Fokus pengembangan: Penghapusan data melalui POST dan integrasi CRUD pada satu tabel.
- Status: Ruang lingkup pengembangan telah dipahami.
- Perubahan kode: Belum dilakukan pada tahap ini.

## B.1 Pemeriksaan Artefak P14
- Direktori sumber: `pertemuan-14/`
- Status aplikasi: Dapat dijalankan
- Fitur READ: Data berhasil ditampilkan
- Fitur CREATE: Berhasil
- Fitur UPDATE: Berhasil
- Fitur DELETE: Belum tersedia pada baseline P14.
**Catatan hasil pemeriksaan:**
Direktori `pertemuan-14/` berisi `index.php`, `fungsi.php`, `koneksi.php`, `script.js`, `style.css`, `README.md`, `db_pwd_2611500008.sql`, dan `img/foto-profil.jpg`. Laragon aktif (proses `httpd.exe` dan `mysqld.exe` berjalan); ketiga berkas PHP lolos `php -l`. Halaman `http://localhost/PWD/2627o/ti1a/2611500008-PWD-TI1A-2627O/pertemuan-14/` tampil HTTP 200 tanpa warning/notice: profil, navigasi, formulir Kontak, dan daftar "Data Kontak dari Basis Data" dengan 10 record (id 1-10) tampil melalui READ. Uji CREATE: dari formulir tambah dikirim "Uji CREATE P15", uji.create.p15@contoh.com, semester 3, 2026-12-21, saran, HTML+CSS, TI → HTTP 302 ke `index.php#contact`, pesan "Data berhasil disimpan ke database." tampil, record baru id 11 tampil pada READ (jumlah menjadi 11). Uji UPDATE: tautan Edit `index.php?id=11#contact` menampilkan formulir edit terisi data record 11 (aksi `update`, id 11, tombol Simpan Perubahan, pesan "Data berhasil ditemukan."); nama diubah menjadi "Uji UPDATE P15", semester menjadi 4, dan pesan diperbarui → HTTP 302, pesan "Perubahan data berhasil disimpan." tampil, READ dan `SELECT ... WHERE id = 11` di MySQL menunjukkan nilai baru; jumlah record tetap 11. Operasi DELETE tidak diuji karena belum ada pada P14.
**Status pemeriksaan:** Berhasil
**Catatan kendala:** Tidak ada