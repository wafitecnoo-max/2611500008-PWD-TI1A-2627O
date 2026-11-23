di pertemuan 11 saya melakukan:
1. menyalin index.php, fungsi.php, script.js, style.css, db_pwd_2611500008.sql, dan img/ dari pertemuan-10. hasil uji: profil, navigasi, dan validasi formulir berfungsi sama seperti P10.
2. menyiapkan lingkungan: Apache dan MySQL (8.4.3) di Laragon berjalan, P11 dapat diakses di http://localhost/PWD/2627o/ti1a/2611500008-PWD-TI1A-2627O/pertemuan-11/.
3. memeriksa basis data db_pwd_2611500008: tabel tbl_kontak_2611500008 tersedia dengan 9 atribut (id, nama, email, semester, tanggal, jenis_pesan, minat, prodi, pesan) dan 2 data (Budi Santoso, Andi). tidak perlu impor ulang.
4. membuat berkas koneksi.php sejajar dengan index.php.
5. menulis parameter koneksi di koneksi.php: host localhost, user root, password kosong, database db_pwd_2611500008 (sesuai nama basis data P10).
6. menambahkan mysqli_report(MYSQLI_REPORT_OFF) setelah parameter koneksi agar kegagalan diperiksa sendiri dengan if.
7. membuat koneksi dengan mysqli_connect($host, $user, $password, $database) yang disimpan di $koneksi. jika gagal, if (!$koneksi) menjalankan die("Koneksi ke basis data gagal.").
8. menguji koneksi dengan berkas sementara uji_koneksi.php. hasil: tampil "Koneksi ke basis data berhasil." berkas uji_koneksi.php lalu dihapus.
9. menguji kegagalan koneksi dengan mengubah sementara $database menjadi db_tidak_tersedia. hasil: tampil "Koneksi ke basis data gagal." (didahului Warning PHP Unknown database dari mysqli_connect karena display_errors aktif). setelah $database dikembalikan ke db_pwd_2611500008, koneksi.php tidak menampilkan pesan apa pun (koneksi berhasil).
10. mempelajari require_once("koneksi.php") untuk memuat koneksi.php dari direktori yang sama agar $koneksi bisa dipakai index.php.
11. di awal index.php: session_start() dimatikan (dikomentari), lalu fungsi.php dan koneksi.php dimuat dengan require_once().
12. memeriksa alur: koneksi.php dimuat sebelum kode yang memakai $koneksi, dan pemeriksaan kegagalan (die) tetap di koneksi.php, tidak ditulis ulang di index.php.
13. menguji index.php di localhost. hasil: halaman tampil normal tanpa pesan "Koneksi ke basis data gagal." dan tanpa warning PHP. karena session dimatikan, data formulir yang dikirim tidak lagi ditampilkan di bawah formulir.
14. menentukan kueri $sql = "SELECT * FROM tbl_kontak_2611500008" setelah pemanggilan koneksi.php. nama tabel sesuai tabel di phpMyAdmin.
15. menjalankan kueri dengan $hasil = mysqli_query($koneksi, $sql), memakai $koneksi dari koneksi.php dan $sql di atasnya.
16. menambahkan if (!$hasil) { die("Kueri SELECT gagal dijalankan."); }. uji: nama tabel diubah sementara menjadi tbl_tabel_tidak_tersedia, hasilnya tampil "Kueri SELECT gagal dijalankan.". setelah dikembalikan ke tbl_kontak_2611500008, halaman tampil normal.
17. mengambil hasil kueri dengan while ($baris = mysqli_fetch_assoc($hasil)) dan menyimpan setiap baris ke larik $dataKontak[].
18. memeriksa $dataKontak dengan var_dump sementara. hasil: array(2), tiap baris array(9) dengan indeks id, nama, email, semester, tanggal, jenis_pesan, minat, prodi, pesan. kode var_dump lalu dikomentari.
19. mengganti tampilan data session dengan data basis data di <article id="hasilKontak">: judul "Data Kontak dari Basis Data", foreach ($dataKontak as $data), setiap atribut diamankan dengan bersihkan() dan pesan dengan nl2br(bersihkan()). jika count($dataKontak) 0, tampil "Belum ada data kontak yang tersimpan."
20. menguji tampilan data. hasil: 2 data (Budi Santoso, Andi) tampil lengkap dan sesuai isi tabel (belum ada pesan dengan pergantian baris). saat tabel dikosongkan (struktur tetap), tampil "Belum ada data kontak yang tersimpan.". data awal lalu dimasukkan kembali dan 2 data tampil lagi.
21. mengekspor db_pwd_2611500008 lewat phpMyAdmin (Quick, SQL) dan menimpa db_pwd_2611500008.sql di pertemuan-11. hasil ekspor pertama memuat index tambahan ADD KEY id karena tombol Index tidak sengaja terklik, jadi index itu dihapus dengan ALTER TABLE tbl_kontak_2611500008 DROP INDEX id; lalu diekspor ulang.
22. memeriksa berkas ekspor: ada CREATE TABLE tbl_kontak_2611500008 (9 atribut), INSERT INTO berisi 2 data (Budi Santoso, Andi), index hanya PRIMARY KEY (id), dan id memakai AUTO_INCREMENT.
