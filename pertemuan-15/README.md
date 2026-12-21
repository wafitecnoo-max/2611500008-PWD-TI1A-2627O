# PWD – Pertemuan 15 (DELETE melalui POST dan Integrasi CRUD)
## Identitas Pengembangan
- Mata kuliah: Pemrograman Web Dasar
- Pertemuan: 15
- Topik: CRUD – DELETE melalui POST dan Persiapan UAS
- Direktori pengembangan: `pertemuan - 15/`
- Baseline: Kode final P14
## Ruang Lingkup P15
Pengembangan P15 melanjutkan aplikasi P14 dengan menambahkan operasi DELETE pada tabel
`tbl_kontak_2611500008` serta mengintegrasikan operasi CRUD.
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

## B.2 Pemeriksaan Struktur Direktori dan Lingkungan Pengembangan
**Lokasi direktori proyek:**
`D:\laragon\www\PWD\2627o\ti1a\2611500008-PWD-TI1A-2627O\pertemuan-15\`
**Hasil pemeriksaan struktur direktori:**
- `index.php`: Tersedia
- `fungsi.php`: Tersedia
- `koneksi.php`: Tersedia
- `script.js`: Tersedia
- `style.css`: Tersedia
- `README.md`: Tersedia
- `db_pwd_2611500008.sql`: Tersedia di `pertemuan-14/` (ekspor P14); tidak disalin ke `pertemuan-15/` sesuai instruksi B.2, ekspor P15 dibuat pada bagian I.
- Direktori `img/` dan berkas `foto-profil.jpg`: Tersedia
**Hasil pemeriksaan layanan:**
- Apache: Berjalan
- MySQL: Berjalan
**Alamat aplikasi P15:**
`http://localhost/PWD/2627o/ti1a/2611500008-PWD-TI1A-2627O/pertemuan-15/`
**Hasil pengujian aplikasi:**
- Halaman utama: Dapat diakses
- Tampilan profil dan navigasi: Sesuai
- Penyajian data kontak: Data berhasil ditampilkan
**Catatan hasil pemeriksaan:**
Seluruh berkas `pertemuan-14/` kecuali `README.md` dan `db_pwd_2611500008.sql` disalin ke `pertemuan-15/` (`img/foto-profil.jpg`, `fungsi.php`, `index.php`, `koneksi.php`, `script.js`, `style.css`); `diff -rq` kedua direktori hanya melaporkan perbedaan `README.md` dan berkas `.sql` yang memang tidak disalin, sehingga kode baseline identik dengan P14. Ketiga berkas PHP lolos `php -l`. Apache dan MySQL Laragon berjalan (masing-masing dua proses `httpd.exe` dan `mysqld.exe`). Halaman utama P15 tampil HTTP 200 tanpa warning/notice: judul "Profil Mahasiswa", navigasi Beranda/Tentang/Kontak, section Selamat Datang dengan foto profil, Tentang Saya, dan Kontak; `style.css`, `script.js`, dan `img/foto-profil.jpg` masing-masing HTTP 200. Daftar "Data Kontak dari Basis Data" menampilkan 11 record (id 1-11, termasuk record 11 hasil uji B.1). Operasi DELETE belum ada pada tahap ini.
**Status pemeriksaan:** Berhasil
**Catatan kendala:** Tidak ada

## B.3 Pemeriksaan Basis Data dan Tabel Kontak
- Nama basis data: `db_pwd_2611500008`
- Nama tabel: `tbl_kontak_2611500008`
- Atribut primary key: `id`
- Tipe data `id`: `INT`
- `AUTO_INCREMENT`: Ya
- Jumlah record saat pemeriksaan: 11
- Record yang tersedia untuk pengujian: id 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11
**Hasil pemeriksaan:**
- Basis data tersedia: Ya
- Tabel kontak tersedia: Ya
- Struktur atribut sesuai: Ya
- Primary key dan `AUTO_INCREMENT` sesuai: Ya
- Record kontak tersedia: Ya
**Catatan hasil pemeriksaan:**
Pemeriksaan dilakukan lewat MySQL CLI Laragon (MySQL 8.4.3) sebagai pengganti phpMyAdmin. `SHOW DATABASES LIKE 'db_pwd_2611500008'` menemukan basis data dan `SHOW TABLES` menampilkan satu tabel `tbl_kontak_2611500008` (InnoDB, utf8mb4_0900_ai_ci). `DESCRIBE` menunjukkan atribut `id` INT NOT NULL PRIMARY KEY AUTO_INCREMENT serta atribut `nama` VARCHAR(50), `email` VARCHAR(255), `semester` TINYINT, `tanggal` DATE, `jenis_pesan` VARCHAR(20), `minat` VARCHAR(50), `prodi` VARCHAR(2), dan `pesan` VARCHAR(300), sama dengan struktur P14. Nilai `AUTO_INCREMENT` tabel saat ini 12; terdapat 11 record (id 1-11), termasuk record id 11 hasil uji CREATE/UPDATE pada B.1 yang disiapkan sebagai data uji DELETE pada bagian G. `koneksi.php` tetap memakai basis data `db_pwd_2611500008` tanpa perubahan, dan tidak ada tabel atau kolom baru yang ditambahkan. Berkas `db_pwd_2611500008.sql` P14 tidak diimpor ulang karena basis data sudah tersedia.
**Status pemeriksaan:** Berhasil
**Catatan kendala:** Tidak ada

### Tahap C – Memahami Konsep dan Alur Operasi DELETE
- Operasi: DELETE berdasarkan primary key (`id`).
- Metode pengiriman: POST setelah konfirmasi pengguna.
- Pemrosesan: Validasi primary key dan MySQLi Prepared Statement.
- Penanganan hasil: PRG dan flash message berbasis session.
- Tujuan penghapusan: Satu record pada tabel `tbl_kontak_2611500008`.
- Perubahan kode: Belum dilakukan pada tahap ini.
- Status: Alur operasi DELETE telah dipahami.
**Catatan:** Pada `pertemuan-15/index.php` blok `if ($_SERVER["REQUEST_METHOD"] === "POST")` warisan P14 sudah memuat pemeriksaan aksi formulir (`in_array($aksiForm, ["tambah", "update"], true)`), validasi primary key UPDATE (`$idUpdate`), serta redirect PRG ke `index.php#contact`; mekanisme flash message (`$_SESSION["form_errors"]`, `$_SESSION["status_validasi"]`) juga sudah tersedia. Pemrosesan DELETE akan disisipkan ke blok POST tersebut pada bagian D sampai G tanpa mengubah pemrosesan CREATE dan UPDATE.

### D.1 Menambahkan Aksi DELETE
- Berkas: `index.php`
- Lokasi: Pemeriksaan daftar aksi formulir POST.
- Aksi yang diizinkan: `tambah`, `update`, dan `hapus`.
- Status: Selesai.
**Catatan:** Baris `if (!in_array($aksiForm, ["tambah", "update"], true))` di dalam blok POST diganti menjadi `in_array($aksiForm, ["tambah", "update", "hapus"], true)` dengan komentar `// P15` di atasnya; isi blok penolakan aksi tidak valid (pesan "Aksi formulir tidak valid...", `blokir_form`, redirect) tidak diubah. `php -l` tanpa galat dan `git diff` hanya memuat dua baris tersebut. Operasi DELETE belum dijalankan pada tahap ini karena validasi dan kueri DELETE baru ditambahkan pada D.2 dan E.

### D.2 Validasi Primary Key DELETE
- Berkas: `index.php`
- Variabel: `$idInput` dan `$idHapus`.
- Validasi: `FILTER_VALIDATE_INT` dengan minimum `1`.
- Status: Kode validasi telah ditambahkan.
- Pengujian fungsional: Dilakukan pada tahap G.
**Catatan:** Blok `if ($aksiForm === "hapus")` disisipkan tepat setelah blok penolakan aksi tidak valid dan sebelum komentar `// P14: Memvalidasi primary key sebelum proses UPDATE.`; blok validasi UPDATE (`$idUpdate`) tidak diubah. Nilai `$_POST["id"]` dipastikan berupa teks, di-`trim()`, lalu divalidasi `FILTER_VALIDATE_INT` dengan `min_range` 1; bila tidak valid pesan "ID data tidak valid. Penghapusan tidak dapat dilakukan." disimpan ke `$_SESSION["form_errors"]`, bila valid dilanjutkan ke cabang `else` yang masih berupa komentar untuk bagian E; keduanya diakhiri `header("Location: index.php#contact")` dan `exit`. `php -l` tanpa galat (16 baris bertambah). Pemeriksaan awal lewat `curl` tanpa formulir: POST `aksi=hapus&id=abc` dan `aksi=hapus&id=0` → HTTP 302 ke `index.php#contact`, halaman berikutnya menampilkan pesan "ID data tidak valid. Penghapusan tidak dapat dilakukan." dan formulir tambah tetap tampil; POST `aksi=hapus&id=11` → HTTP 302 tanpa pesan apa pun, record 11 tetap ada dan jumlah record tetap 11 karena kueri DELETE belum ditambahkan. Pengujian fungsional melalui formulir Delete dilakukan pada tahap G.

### E. Menjalankan Operasi DELETE
- Berkas: `index.php`
- Kueri: `DELETE FROM tbl_kontak_2611500008 WHERE id = ?`.
- Pemrosesan: MySQLi Prepared Statement.
- Parameter: `$idHapus` dengan tipe integer.
- Pemeriksaan hasil: `mysqli_stmt_affected_rows()`.
- Penanganan hasil: Pesan keberhasilan atau kesalahan melalui session.
- Penutupan statement: `mysqli_stmt_close()`.
- Pengujian fungsional: Dilakukan pada tahap G.
- Status: Kode DELETE telah ditambahkan.
**Catatan pemeriksaan kode (E.2):** Komentar `// Proses DELETE ditambahkan pada bagian E.` pada cabang `else` validasi D.2 diganti dengan blok DELETE (24 baris). Hasil pemeriksaan tujuh butir E.2: (1) kueri `DELETE FROM tbl_kontak_2611500008 WHERE id = ?` dengan placeholder `?`; (2) disiapkan lewat `mysqli_prepare($koneksi, $sqlDelete)`, bila gagal pesan "Kueri DELETE gagal disiapkan."; (3) `mysqli_stmt_bind_param($stmtDelete, "i", $idHapus)`; (4) `mysqli_stmt_execute()`, bila gagal pesan "Penghapusan data gagal dijalankan."; (5) `mysqli_stmt_affected_rows($stmtDelete) === 1` → "Data berhasil dihapus." ke `$_SESSION["status_validasi"]`, selain itu "Data tidak ditemukan atau tidak ada data yang dihapus." ke `$_SESSION["form_errors"]`; (6) setiap cabang meng-`unset` kunci session lawannya dan `old_input`; (7) `mysqli_stmt_close($stmtDelete)`. `php -l` tanpa galat. Pemeriksaan awal lewat `curl` tanpa formulir dan tanpa mengubah data: POST `aksi=hapus&id=999` (id tidak ada) → HTTP 302, pesan "Data tidak ditemukan atau tidak ada data yang dihapus." tampil, jumlah record tetap 11; POST `aksi=hapus&id=abc` → pesan "ID data tidak valid. Penghapusan tidak dapat dilakukan.". Penghapusan nyata melalui formulir Delete dilakukan pada tahap G.

### F. Menerapkan PRG dan Flash Message
- Pengalihan: `index.php#contact` setelah pemrosesan DELETE.
- Pola: Post - Redirect - Get (PRG).
- Pesan: Keberhasilan dan kesalahan melalui session.
- Penampilan pesan: Menggunakan mekanisme flash message P14.
- Pengujian fungsional: Dilakukan pada tahap G.
- Status: Pemeriksaan kode selesai.
**Catatan pemeriksaan (F.3):** Tidak ada kode baru pada tahap ini. Hasil pemeriksaan enam butir: (1) hasil penghapusan disimpan ke `$_SESSION["status_validasi"] = "Data berhasil dihapus."`; (2) pesan kesalahan (ID tidak valid, kueri gagal disiapkan, data tidak ditemukan, eksekusi gagal) disimpan ke `$_SESSION["form_errors"]`; (3) akhir blok `if ($aksiForm === "hapus")` menjalankan `header("Location: index.php#contact")`; (4) diikuti `exit` sehingga pemrosesan formulir tambah/edit tidak dilanjutkan; (5) setelah redirect, baris `// P12: Mengambil pesan sementara dari session` membaca `$errors` dan `$statusValidasi`, lalu blok HTML `<!-- P12: Flash message -->` di section Kontak menampilkan `<ul class="form-feedback-error">` atau `<p class="form-feedback-success">`; (6) `unset($_SESSION["form_errors"])` dan `unset($_SESSION["status_validasi"])` tetap ada sehingga pesan hanya tampil satu kali. Perilaku PRG sudah terlihat pada uji `curl` D.2 dan E: setiap POST `aksi=hapus` dijawab HTTP 302 ke `index.php#contact`, pesan tampil pada GET berikutnya, dan hilang pada GET setelahnya.

### G. Menambahkan Formulir DELETE
- Berkas: `index.php` dan `style.css`.
- Formulir: POST dengan nilai `aksi` dan `id`.
- Konfirmasi: JavaScript `confirm()`.
- Tampilan: Tombol Edit dan Delete pada setiap record.
- Pengujian pembatalan penghapusan: Berhasil.
- Pengujian penghapusan dan pesan flash: Berhasil.
- Pemeriksaan data setelah halaman dimuat ulang: Berhasil.
- Status: Selesai.
**Catatan perubahan kode (G.1 dan G.2):** Pada perulangan `foreach` halaman READ, baris `<!-- P13 -->` dan tautan `<p><a href="index.php?id=...">Edit</a></p>` diganti dengan `<div class="aksi-data">` berisi tautan `a.btn-edit` dan `<form action="index.php" method="post" onsubmit="return confirm('Apakah Anda yakin ingin menghapus data ini?');">` dengan dua `input hidden` (`aksi=hapus`, `id` record) serta `button.btn-delete`; bagian penampilan data kontak di bawahnya tidak diubah. Pada `style.css`, blok `/* P15 */` (`.aksi-data`, `.aksi-data form`, `#contact .aksi-data .btn-edit` dan `.btn-delete` beserta warna oranye `#f59e0b`/`#d97706` dan merah `#dc2626`/`#b91c1c`) disisipkan setelah aturan `.form-feedback-error li` dan sebelum komentar `/* Layout untuk viewport yang lebih lebar */`. `php -l` tanpa galat; `curl` halaman P15 HTTP 200 tanpa warning dan memuat 11 formulir Delete (satu per record, id 1-11).
**Catatan hasil pengujian (G.3):** Dilakukan lewat panel peramban Claude di aplikasi desktop pada `http://localhost/PWD/2627o/ti1a/2611500008-PWD-TI1A-2627O/pertemuan-15/#contact`; tombol Edit (oranye) dan Delete (merah) tampil sejajar di atas setiap record. (1) Pembatalan: tombol Delete record id 1 (Budi Santoso) ditekan; dialog `confirm()` dijawab Cancel (panel peramban selalu menjawab Cancel), tidak ada permintaan POST yang terkirim, URL tidak berubah, tidak ada pesan, dan record id 1 tetap tampil; jumlah record tetap 11 di halaman maupun di MySQL. (2) Penghapusan: karena panel peramban tidak dapat menampilkan dialog untuk memilih OK, jalur OK dijalankan dengan mengirim formulir Delete record id 11 ("Uji UPDATE P15", record uji dari B.1) yang sama lewat `form.submit()` di konsol peramban, yaitu permintaan POST (`aksi=hapus`, `id=11`) yang identik dengan yang dikirim peramban setelah pengguna memilih OK → POST `index.php` dijawab HTTP 302, peramban kembali ke `index.php#contact` (HTTP 200) dan kotak hijau "Data berhasil dihapus." tampil di atas formulir tambah yang kosong. (3) Hasil penghapusan: daftar data kontak tinggal 10 record (id 1-10), record id 11 tidak lagi tampil; `SELECT ... WHERE id = 11` di MySQL kosong dan `COUNT(*)` = 10. (4) Persistensi: setelah `location.reload()` halaman tetap menampilkan 10 record tanpa id 11 dan pesan keberhasilan tidak muncul lagi (flash satu kali). Uji validasi primary key lewat formulir (id tidak valid/tidak ada) sudah tercatat pada D.2 dan E.
**Catatan kendala:** Panel peramban bawaan tidak menampilkan dialog `confirm()` (selalu Cancel), sehingga pilihan OK tidak dapat ditekan secara langsung; jalur OK diuji lewat pengiriman formulir yang sama seperti dijelaskan di atas. Tidak ada kendala pada kode.

### H. Persiapan UAS
- Ruang lingkup: Pengembangan aplikasi CRUD satu tabel.
- Materi: HTML, CSS, PHP, MySQLi, validasi, session, PRG, dan Git/GitHub.
- Durasi UAS: 100 menit.
- Lingkungan pengerjaan: Laragon dan localhost.
- Pengumpulan: Repositori GitHub dan LMS.
- Status: Persiapan teknis dan materi telah diperiksa.
**Catatan pemeriksaan teknis (H.2):** Laragon dengan Apache dan MySQL 8.4.3 berjalan dan melayani `http://localhost/PWD/2627o/ti1a/2611500008-PWD-TI1A-2627O/`; PHP 8.3.33 bawaan Laragon dapat dipakai (`php -l`); Git terpasang dengan remote `origin` ke repositori GitHub `wafitecnoo-max/2611500008-PWD-TI1A-2627O` dan setiap tahap P15 sudah di-push; basis data dapat diekspor dengan `mysqldump` dan diimpor lewat phpMyAdmin/MySQL CLI (dipraktikkan pada ekspor P12-P15). Materi H.1 (formulir HTML, CSS, pemrosesan POST, variabel/percabangan/larik/fungsi, MySQLi, prepared statement, validasi input dan primary key, session/PRG/flash message, integrasi CRUD, Git/GitHub) seluruhnya sudah dipraktikkan pada P1-P15 dalam repositori ini.

## I. Penugasan Pertemuan 15 (Hasil Akhir)
**Penerapan pada `index.php` dan `style.css` P15:**
1. Formulir DELETE pada setiap record di halaman READ: `<form action="index.php" method="post">` dengan `input hidden` `aksi=hapus` dan `id` record serta tombol `button.btn-delete`, di samping tautan `a.btn-edit`: bagian G.1.
2. Konfirmasi JavaScript `confirm('Apakah Anda yakin ingin menghapus data ini?')` pada atribut `onsubmit`; Cancel membatalkan pengiriman, OK mengirim POST: bagian G.1 dan G.3.
3. Aksi `hapus` ditambahkan ke daftar aksi yang diizinkan (`in_array($aksiForm, ["tambah", "update", "hapus"], true)`): bagian D.1.
4. Validasi primary key `$idHapus` dengan `FILTER_VALIDATE_INT` minimum 1 sebelum DELETE; ID tidak valid menghasilkan pesan "ID data tidak valid. Penghapusan tidak dapat dilakukan.": bagian D.2.
5. `DELETE FROM tbl_kontak_2611500008 WHERE id = ?` memakai MySQLi Prepared Statement (`mysqli_prepare`, `bind_param "i"`, `execute`, `affected_rows`, `close`) sehingga hanya satu record dengan primary key valid yang dihapus: bagian E.
6. PRG dan flash message berbasis session: redirect ke `index.php#contact` lalu pesan "Data berhasil dihapus." atau pesan kesalahan ditampilkan satu kali oleh mekanisme flash message P12/P14: bagian F.
7. Penyesuaian tampilan tombol Edit (oranye) dan Delete (merah) lewat blok `/* P15 */` pada `style.css`: bagian G.2.
Pemrosesan CREATE, READ, dan UPDATE dari P14 tidak diubah; perubahan `index.php` hanya pada daftar aksi, blok `if ($aksiForm === "hapus")`, dan blok `aksi-data` di perulangan READ.
**Uji fitur DELETE melalui aplikasi:** pembatalan konfirmasi (record id 1 tetap ada, tidak ada POST), penghapusan record id 11 dengan pesan "Data berhasil dihapus.", dan persistensi setelah muat ulang tercatat pada G.3. Uji validasi primary key lewat permintaan POST formulir yang sama: `id=abc` dan `id=0` → "ID data tidak valid. Penghapusan tidak dapat dilakukan."; `id=999` (tidak ada) → "Data tidak ditemukan atau tidak ada data yang dihapus."; `aksi=xyz` → "Aksi formulir tidak valid. Tidak ada perubahan data yang dilakukan." dengan formulir diblokir (perilaku P14 tetap). Semua dijawab HTTP 302 ke `index.php#contact` dan tidak mengubah data.
**Uji integrasi siklus CRUD pada satu tabel (setelah P15):** dari formulir tambah dikirim "Uji Siklus CRUD P15", siklus.crud.p15@contoh.com, semester 2, 2026-12-21, pertanyaan, HTML, SI → HTTP 302, pesan "Data berhasil disimpan ke database.", record id 12 tampil pada READ (11 record); tautan Edit `index.php?id=12#contact` menampilkan formulir edit terisi (aksi `update`, id 12, "Data berhasil ditemukan."); UPDATE mengubah nama menjadi "Uji Siklus CRUD P15 (UPDATE)", semester 3, minat HTML+CSS → HTTP 302, pesan "Perubahan data berhasil disimpan.", READ menampilkan nilai baru; DELETE record id 12 lewat POST formulir Delete → HTTP 302, pesan "Data berhasil dihapus.", READ kembali 10 record tanpa id 12, dan pada GET berikutnya pesan tidak muncul lagi. MySQL mengonfirmasi 10 record (id 1-10) dan `AUTO_INCREMENT` 13. Fitur CREATE, READ, dan UPDATE dari P14 tetap berjalan bersama DELETE pada satu tabel.
**Ekspor basis data:** `db_pwd_2611500008` diekspor ke `pertemuan-15/db_pwd_2611500008.sql` menggunakan `mysqldump` bawaan Laragon (MySQL 8.4.3) dengan opsi `--single-transaction --skip-dump-date --complete-insert --skip-extended-insert --default-character-set=utf8mb4`, format yang sama dengan ekspor P12-P14. Isi berkas: `DROP TABLE IF EXISTS` + `CREATE TABLE tbl_kontak_2611500008` (9 atribut, `PRIMARY KEY (id)`, `AUTO_INCREMENT=13`) dan 10 baris `INSERT` (id 1-10). Record uji P15 (id 11 dan 12) sudah dihapus lewat fitur DELETE, sehingga data sama dengan ekspor P14 dan satu-satunya perbedaan terhadap `pertemuan-14/db_pwd_2611500008.sql` adalah nilai `AUTO_INCREMENT` (11 → 13), bukti bahwa dua record pernah dibuat lalu dihapus. Verifikasi: berkas diimpor ke basis data sementara `db_uji_ekspor_p15`, `CHECKSUM TABLE` kedua tabel sama (389801034), jumlah baris 10 = 10, tidak ada baris yang berbeda, index hanya `PRIMARY`; basis data sementara kemudian dihapus.
**Pemeriksaan akhir:** `index.php`, `koneksi.php`, dan `fungsi.php` lolos `php -l`; halaman P15 tampil HTTP 200 tanpa warning/notice dan tidak ada kode uji sementara (`var_dump`, `print_r`, `#sementara`) yang tertinggal. Seluruh perubahan P15 hanya pada direktori `pertemuan-15/`; `pertemuan-14/` dan direktori lain tidak diubah (`git diff` di luar `pertemuan-15/` kosong). Batasan P15: pengelolaan lebih dari satu tabel tidak dikerjakan.
**Cara menjalankan:** Start All di Laragon (Apache dan MySQL), pastikan basis data `db_pwd_2611500008` tersedia (bila belum, impor `pertemuan-15/db_pwd_2611500008.sql` lewat phpMyAdmin), lalu buka `http://localhost/PWD/2627o/ti1a/2611500008-PWD-TI1A-2627O/pertemuan-15/`. Pada bagian "Data Kontak dari Basis Data" tekan Delete pada record yang ingin dihapus, pilih OK pada dialog konfirmasi; record terhapus dari `tbl_kontak_2611500008`, pesan "Data berhasil dihapus." tampil, dan daftar data diperbarui. Cancel membatalkan penghapusan. Tombol Edit (ubah lalu Simpan Perubahan) dan formulir tambah (Kirim) tetap berfungsi.