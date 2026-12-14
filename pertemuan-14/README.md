# PWD – Pertemuan 14 (UPDATE II)
## Identitas Pengembangan
- Mata kuliah: Pemrograman Web Dasar
- Pertemuan: 14
- Topik: CRUD – UPDATE II: Validasi dan Penyimpanan Perubahan Data
- Direktori pengembangan: `pertemuan - 14/`
- Baseline: Kode final P13
## Ruang Lingkup P14
Pengembangan P14 melanjutkan aplikasi P13 dengan menambahkan proses validasi dan penyimpanan
perubahan data melalui operasi UPDATE pada tabel `tbl_kontak_2611500008`.
Ruang lingkup pengembangan meliputi:
1. Pemrosesan formulir edit menggunakan metode POST.
2. Validasi primary key dan data masukan di sisi peladen.
3. Normalisasi masukan sebelum penyimpanan.
4. Penyimpanan perubahan menggunakan MySQLi Prepared Statement.
5. Penerapan PRG dan flash message berbasis session.
6. Pemertahanan nilai masukan ketika validasi atau UPDATE tidak berhasil.
7. Pengujian UPDATE dan verifikasi hasil melalui READ.
8. Dokumentasi dan pengelolaan perkembangan kode menggunakan Git/GitHub.
Operasi CREATE dan READ dari P13 tetap dipertahankan. Operasi DELETE tidak termasuk dalam pembahasan
P14.
## Catatan Tahapan Pengembangan
**Tahap A – Pendahuluan**
- Posisi P14: Melanjutkan proses UPDATE dari pemilihan data dan formulir edit pada P13.
- Fokus pengembangan: Validasi dan penyimpanan perubahan data.
- Status: Ruang lingkup pengembangan telah dipahami.
- Perubahan kode: Belum dilakukan pada tahap ini.

## B.1 Pemeriksaan Artefak P13
- Direktori sumber: `pertemuan - 13/`
- Status aplikasi: Dapat dijalankan
- Tampilan profil dan navigasi: Berfungsi
- Fitur READ: Data berhasil ditampilkan
- Formulir edit: Data record berhasil ditampilkan
- Fitur CREATE: Berhasil
**Catatan hasil pemeriksaan:**
hasil pemeriksaan aktual aplikasi P13, termasuk kondisi daftar data, formulir edit, dan
formulir tambah. berjalan dengan baik dan semua fitur tidak ada kendala
**Status pemeriksaan:** Berhasil
**Catatan kendala:**
Tidak ada

## B.2 Pemeriksaan Struktur Direktori dan Lingkungan Pengembangan
**Lokasi direktori proyek:**
`C:\laragon\www\PWD\\2627o\ti1a\2611500008-PWD-TI1A-2627O\pertemuan-14\`
**Hasil pemeriksaan struktur direktori:**
- `index.php`: Tersedia
- `fungsi.php`: Tersedia
- `koneksi.php`: Tersedia
- `script.js`: Tersedia
- `style.css`: Tersedia
- `README.md`: Tersedia
- `db_pwd_2611500008.sql`: Tersedia
- Direktori `img/` dan berkas `foto-profil.jpg`: Tersedia
**Hasil pemeriksaan layanan:**
- Apache: Berjalan
- MySQL: Berjalan
**Alamat aplikasi P14:**
`http://localhost/PWD/2627o/ti1a/2611500008-PWD-TI1A-2627O\pertemuan-14/`
**Hasil pengujian aplikasi:**
- Halaman utama: Dapat diakses
- Tampilan profil dan navigasi: Sesuai
- Penyajian data kontak: Data berhasil ditampilkan
**Catatan hasil pemeriksaan:**
hasil pemeriksaan aktual struktur direktori, layanan, dan akses aplikasi. Bahwa aplikasi berjalan lancar
**Status pemeriksaan:** Berhasil
**Catatan kendala:**
Tidak ada

## B.3 Pemeriksaan Basis Data dan Tabel Kontak
- Nama basis data: `db_pwd_2611500008`
- Nama tabel: `tbl_kontak_2611500008`
- Atribut primary key: `id`
- Tipe data `id`: `INT`
- `AUTO_INCREMENT`: Ya
- Jumlah record saat pemeriksaan: 9
- Record yang tersedia untuk pengujian: 1, 2, 3, 4, 5, 6, 7, 8, 9
**Hasil pemeriksaan:**
- Basis data tersedia: Ya
- Tabel kontak tersedia: Ya
- Struktur atribut sesuai: Ya
- Primary key dan `AUTO_INCREMENT` sesuai: Ya
- Record kontak tersedia : Ya
**Catatan hasil pemeriksaan:**
hasil pemeriksaan aktual basis data, struktur tabel, dan record tersedia.
**Status pemeriksaan:** Berhasil
**Catatan kendala:** Tidak ada kendala

## C. Pemahaman Alur Validasi dan Penyimpanan Perubahan Data
Materi yang telah dipelajari:
1. Alur UPDATE tahap kedua.
2. Pengiriman data formulir edit menggunakan POST.
3. Pemeriksaan metode permintaan dan aksi formulir.
4. Validasi primary key sebelum UPDATE.
5. Normalisasi dan validasi data masukan.
6. Penyimpanan perubahan menggunakan MySQLi Prepared Statement.
7. Pola Post - Redirect - Get (PRG) dan flash message.
8. Pemertahanan nilai masukan menggunakan session.
9. Verifikasi perubahan melalui operasi READ.
**Hasil pemahaman:**
memahami meteri bagian C 
**Status pembelajaran:** Selesai
**Perubahan kode:** Belum ada. Pembahasan bagian C berfokus pada pemahaman konsep dan alur
pengembangan P14.

## D.1 Pemeriksaan Struktur Formulir Edit
- Berkas yang diperiksa: `index.php`
- Elemen formulir: `#contactForm`
- Metode formulir: `POST`
- Tujuan pengiriman: `index.php`
- Pencegahan pengiriman pada mode edit: Ditemukan
- Data lama pada formulir edit:Ditampilkan
- Tombol formulir tambah: Tersedia
**Hasil pemeriksaan aktual:**
pemeriksaan berjalan lancar 
**Status pemeriksaan:** Selesai

## D.2 Mengaktifkan Pengiriman Formulir Edit
- Berkas: `index.php`
- Lokasi perubahan: Elemen pembuka `#contactForm`
- Metode pengiriman: `POST`
- Atribut `onsubmit="return false;"`: Sudah dihapus
**Hasil pemeriksaan aktual:**
berhasil
**Status:** Selesai
**Catatan:** Pengiriman formulir telah diaktifkan. Informasi aksi dan primary key akan ditambahkan
pada tahap berikutnya.

## D.3 Menambahkan Aksi Formulir dan Primary Key
- Berkas: `index.php`
- Lokasi penambahan: Setelah elemen pembuka `<form>` dan sebelum `form - feedback`.
- Input tersembunyi `aksi`: Sudah ditambahkan
- Input tersembunyi `id` pada mode edit: Sudah ditambahkan
**Hasil pemeriksaan formulir edit:**
- Nilai `aksi`: update
- Nilai `id`: 1
**Hasil pemeriksaan formulir tambah:**
- Nilai `aksi`: tambah
**Status:** Selesai
**Catatan kendala:**
Tidak ada

## D.4 Pemisahan Tombol Formulir Tambah dan Edit
**Hasil pemeriksaan formulir tambah:**
- Tombol Kirim: Ditampilkan
- Tombol Batal: Ditampilkan
**Hasil pemeriksaan formulir edit:**
- Tombol Simpan Perubahan: Ditampilkan
- Tautan Batal: Ditampilkan
- Tujuan tautan Batal: Sesuai
**Hasil pemeriksaan record tidak ditemukan:**
- Tombol pengiriman formulir: tidal ditampilkan
**Catatan hasil pengujian:**
hasil berjalan lancar. fitur berjalan dgn baik
**Status:** Selesai
**Catatan kendala:**
tidak ada

## E.1 Pemeriksaan Metode Permintaan
- Berkas: `index.php`
- Pemeriksaan: `$_SERVER["REQUEST_METHOD"] === "POST"`
- Kondisi pemeriksaan: Tetap tersedia
- Posisi pemeriksaan: Sebelum pemrosesan data formulir.
**Hasil pemeriksaan aktual:**
pemeriksaan tersedia
**Status:** Selesai


## E.2 Pemeriksaan Aksi Formulir
- Berkas: `index.php`
- Variabel aksi: `$aksiForm`
- Nilai yang diizinkan: `tambah` dan `update`
- Pemeriksaan menggunakan: `in_array()`
- Penanganan aksi tidak valid: Session, redirect, dan `exit`.
**Hasil pemeriksaan aktual:**
sesuai
**Status:** Selesai
**Catatan kendala:**
tidak ada

## E.3 Validasi Primary Key
- Berkas: `index.php`
- Variabel masukan: `$idInput`
- Variabel hasil validasi: `$idUpdate`
- Sumber nilai: `$_POST["id"]`
- Fungsi validasi: `FILTER_VALIDATE_INT`
- Batas minimum: `1`
- Penanganan primary key tidak valid: Session, redirect, dan `exit`.
**Hasil pemeriksaan aktual:**
berjalan dengan baik
**Status:** Selesai

## E.4 Pemeriksaan Penanganan Permintaan Tidak Valid
**Hasil pemeriksaan kode:**
- Aksi formulir tidak valid: Ditangani
- Primary key tidak valid: Ditangani
- Pesan kesalahan disimpan melalui session: Ya
- Redirect dilakukan: Ya
- Pemrosesan dihentikan menggunakan `exit`: ya
- Urutan pemeriksaan: sesuai
**Catatan hasil pemeriksaan:**
pemeriksaan seusi instruksi modul
**Status:** Selesai
**Catatan kendala:**
tidak ada

## F.1 Pengambilan Data Masukan Formulir
- Berkas: `index.php`
- Sumber data: `$_POST`
- Data teks: nama, email, semester, tanggal, jenis pesan, program studi, dan pesan.
- Data checkbox: `minat`
- Pemeriksaan tipe data: `is_string()` dan `is_array()`
- Pembatasan pilihan checkbox: `HTML` dan `CSS`
- Penghapusan pilihan ganda: `array_unique()`
**Hasil pemeriksaan aktual:**
Pengambilan 7 data teks (baris 99-105) disesuaikan menjadi satu baris per variabel dengan pola `is_string($_POST["..."] ?? null) ? trim(...) : ""`, diletakkan setelah pemeriksaan aksi formulir dan validasi primary key (bagian E) dan sebelum validasi data. Data checkbox `minat` diambil ke `$minatInput`, diperiksa dengan `is_array()`, disaring dengan `in_array($pilihan, ["HTML", "CSS"], true)`, lalu ditambahkan baris `$minatValid = array_values(array_unique($minatValid));` setelah `foreach`. Komentar awal blok diganti menjadi `// P12/P14: Memproses formulir tambah dan edit.` sesuai struktur E.4. `php -l` tanpa galat; halaman P14 dibuka kembali (HTTP 200, tanpa warning) dan menampilkan 9 data kontak.
**Status:** Selesai
**Catatan kendala:**
Sebelum tahap ini `index.php` P14 tidak dapat dijalankan: `php -l` dan peramban menampilkan `Parse error: Unmatched '}' on line 260`. Penyebabnya satu kurung kurawal `}` berlebih (baris 94, sisa penambahan kode E.3) yang menutup blok `if ($_SERVER["REQUEST_METHOD"] === "POST")` terlalu dini. Kurung tersebut dihapus dan indentasi blok POST dirapikan tanpa mengubah logika E.2-E.3.

## F.2 Normalisasi Data Masukan
- Normalisasi teks: `trim()`
- Pembatasan checkbox: `in_array()` dengan nilai `HTML` dan `CSS`
- Penghapusan duplikasi: `array_unique()`
- Penyusunan ulang indeks: `array_values()`
**Hasil pemeriksaan aktual:**
Ketujuh data teks (baris 99-105) memakai `trim()` sehingga spasi di awal dan akhir masukan dihapus. Pilihan checkbox dibatasi pada `HTML` dan `CSS` melalui `in_array($pilihan, ["HTML", "CSS"], true)` di dalam `foreach` (baris 112), lalu baris `$minatValid = array_values(array_unique($minatValid));` (baris 117) berada tepat setelah `foreach` dan masih di dalam blok `if ($_SERVER["REQUEST_METHOD"] === "POST")` (baris 71), bukan di luar blok POST. Tidak ada blok normalisasi baru yang ditambahkan; pemeriksaan dilakukan terhadap kode, pengujian lewat formulir dilakukan setelah alur pemrosesan selesai.
**Status:** Selesai
**Catatan kendala:**
Tidak ada

## F.3 Validasi Data Masukan
Validasi sisi peladen telah disesuaikan untuk memeriksa nama, email, semester, tanggal, jenis pesan, minat, program studi, dan pesan.
**Hasil pemeriksaan aktual:**
- Nama: Sesuai
- Email: Sesuai
- Semester: Sesuai
- Tanggal: Sesuai
- Jenis pesan: Sesuai
- Minat: Sesuai
- Program studi: Sesuai
- Pesan: Sesuai
Rangkaian validasi baseline (dari `// Validasi nama.` sampai validasi pesan, 54 baris) diganti dengan blok `// Validasi sisi peladen (diperbarui di P14).` (15 baris) tepat setelah `$minatValid = array_values(array_unique($minatValid));`. Aturan sama dengan P12: nama 3-50 karakter, email `FILTER_VALIDATE_EMAIL`, semester `FILTER_VALIDATE_INT` 1-14 (hasil di `$semesterValid`), tanggal `preg_match()` + `checkdate()`, jenis pesan dan prodi `in_array()` strict, minimal satu minat, pesan wajib maksimal 300 karakter. Setiap pesan kesalahan hanya muncul satu kali di `index.php` (tidak ada validasi baseline yang tertinggal/ganda). `php -l` tanpa galat. Uji dengan `curl`: POST `aksi=tambah` berisi nama "Wa", email "wafi.salah", semester 0, tanggal 2026-02-30, jenis pesan "keluhan", minat "PHP", prodi "MI", pesan kosong menghasilkan HTTP 302 ke `index.php#contact`, dan halaman berikutnya menampilkan 8 pesan kesalahan yang sesuai; jumlah record tetap 9.
**Status:** Selesai
**Catatan kendala:**
Tidak ada

## F.4 Penyusunan Nilai Masukan
- Nama larik: `$oldInput`
- Jumlah elemen: 8
- Data yang disimpan: nama, email, semester, tanggal, jenis pesan, minat, program studi, dan pesan.
**Hasil pemeriksaan aktual:**
Larik `$oldInput` baseline sudah sesuai susunan modul sehingga tidak diubah: berada tepat setelah seluruh validasi, berisi 8 kunci `nama`, `email`, `semester`, `tanggal`, `jenis_pesan`, `minat`, `prodi`, `pesan` yang namanya sama dengan atribut `name` elemen formulir. Nilai semester memakai `$semesterForm` (teks hasil `trim()`), nilai minat memakai `$minatValid` (larik hasil penyaringan dan `array_unique()`). Tidak ada larik baru dengan nama lain. `php -l` tanpa galat.
**Status:** Selesai
**Catatan kendala:**
Tidak ada

## F.5 Penanganan Kesalahan Validasi
- Pemeriksaan kesalahan: `count($errors) > 0`
- Session pesan kesalahan: `$_SESSION["form_errors"]`
- Session nilai masukan: `$_SESSION["old_input"]`
- Penghapusan pesan keberhasilan sebelumnya: `unset($_SESSION["status_validasi"])`
- Proses penyimpanan hanya dilanjutkan jika tidak terdapat kesalahan.
**Hasil pemeriksaan aktual:**
Percabangan setelah `$oldInput` disusun menjadi satu struktur `if (count($errors) > 0) { ... } elseif ($aksiForm === "update") { // Proses UPDATE dikembangkan pada bagian G. } else { // Proses CREATE tetap dipertahankan. ... }`. Cabang `if` menyimpan `$errors` ke `$_SESSION["form_errors"]`, `$oldInput` ke `$_SESSION["old_input"]`, dan menghapus `status_validasi`. Seluruh kode INSERT baseline (prepare, bind `"ssisssss"`, execute, close, dan penanganan prepare gagal) dipindahkan utuh ke cabang `else`, tidak ada yang dihapus. `php -l` tanpa galat. Uji `curl`: (1) POST `aksi=update&id=9` dengan data valid menghasilkan 302 ke `index.php#contact`, tanpa pesan kesalahan/keberhasilan, record id 9 dan jumlah record (9) tidak berubah karena cabang UPDATE masih kosong; (2) POST `aksi=tambah` dengan data tidak valid tetap masuk cabang kesalahan dan kotak kesalahan tampil setelah redirect.
**Status:** Selesai
**Catatan kendala:**
Tidak ada

## G.1 Pemeriksaan Keberadaan Record
- Berkas: `index.php`
- Variabel kueri: `$sqlCek`
- Tabel: `tbl_kontak_2611500008`
- Kondisi pencarian: `WHERE id = ?`
- Variabel statement: `$stmtCek`
- Variabel hasil pemeriksaan: `$recordAda`
- Parameter: `$idUpdate`
- Tipe parameter: `i`
**Hasil pemeriksaan aktual:**
Kode pemeriksaan ditambahkan di dalam cabang `elseif ($aksiForm === "update")` (baris 152-168): `$sqlCek = "SELECT id FROM tbl_kontak_2611500008 WHERE id = ?"` memakai placeholder, bukan menggabungkan nilai primary key ke dalam SQL. `$stmtCek = mysqli_prepare($koneksi, $sqlCek)`, `$recordAda` bernilai awal `false`; jika statement siap, `$idUpdate` diikat dengan tipe `i`, dieksekusi, hasilnya diambil dengan `mysqli_stmt_get_result()`, `$recordAda` menjadi `true` hanya bila `mysqli_num_rows($hasilCek) === 1`, lalu hasil dibebaskan dan statement ditutup. `php -l` tanpa galat. Hasil `$recordAda` belum dipakai pada tahap ini (dipakai di G.2).
**Status:** Selesai
**Catatan kendala:**
Tidak ada

## G.2 Penyusunan Kueri UPDATE
- Nama tabel: `tbl_kontak_2611500008`
- Variabel kueri: `$sqlUpdate`
- Jumlah atribut yang diperbarui: 8
- Kondisi record: `WHERE id = ?`
- Penggabungan pilihan minat: `implode(", ", $minatValid)`
**Hasil pemeriksaan aktual:**
Setelah blok `if ($stmtCek) { ... }` ditambahkan percabangan `if (!$recordAda) { ... } else { ... }` (baris 170-178). Jika record tidak ditemukan atau tidak dapat diperiksa, `$_SESSION["form_errors"]` diisi "Data yang akan diubah tidak ditemukan atau tidak dapat diperiksa." dan `$_SESSION["old_input"]` diisi `$oldInput`. Jika record ada, `$minat = implode(", ", $minatValid)` dibentuk terlebih dahulu, lalu `$sqlUpdate = "UPDATE tbl_kontak_2611500008 SET nama = ?, email = ?, semester = ?, tanggal = ?, jenis_pesan = ?, minat = ?, prodi = ?, pesan = ? WHERE id = ?"`. Kueri memakai satu tabel, memperbarui 8 kolom yang sama persis dengan kolom tabel di phpMyAdmin selain `id`, memakai 9 placeholder (8 nilai + 1 primary key), dan kondisi `WHERE id = ?`. `php -l` tanpa galat. Kueri belum dijalankan pada tahap ini.
**Status:** Selesai

## G.3 Persiapan Kueri UPDATE
- Fungsi: `mysqli_prepare()`
- Koneksi: `$koneksi`
- Kueri: `$sqlUpdate`
- Variabel statement: `$stmtUpdate`
**Hasil pemeriksaan aktual:**
Baris `$stmtUpdate = mysqli_prepare($koneksi, $sqlUpdate);` ditambahkan tepat setelah deklarasi `$sqlUpdate` (baris 176-177), di dalam cabang `else` dari `if (!$recordAda)`. Koneksi yang dipakai adalah `$koneksi` dari `koneksi.php` dan kueri yang disiapkan adalah `$sqlUpdate`; hasilnya disimpan pada `$stmtUpdate` untuk pengikatan parameter dan eksekusi pada tahap berikutnya. `php -l` tanpa galat.
**Status:** Selesai

## G.4 Pengikatan Parameter UPDATE
- Fungsi: `mysqli_stmt_bind_param()`
- Statement: `$stmtUpdate`
- String tipe: `ssisssssi`
- Jumlah parameter: 9
- Primary key: `$idUpdate`
**Hasil pemeriksaan aktual:**
Setelah `$stmtUpdate = mysqli_prepare(...)` ditambahkan kondisi `if ($stmtUpdate) { mysqli_stmt_bind_param(...); }` (baris 178-192). Urutan variabel yang diikat sama dengan urutan placeholder `$sqlUpdate`: `$nama`, `$email`, `$semesterValid`, `$tanggal`, `$jenisPesan`, `$minat`, `$prodi`, `$pesan`, lalu `$idUpdate` untuk `WHERE id = ?`. String tipe `"ssisssssi"` berjumlah 9 karakter sesuai 9 placeholder: `i` ketiga untuk `semester` (integer hasil `FILTER_VALIDATE_INT`) dan `i` terakhir untuk primary key, lainnya `s`. `php -l` tanpa galat. Statement belum dieksekusi pada tahap ini.
**Status:** Selesai

## G.5 Eksekusi Kueri UPDATE
- Fungsi eksekusi: `mysqli_stmt_execute()`
- Statement: `$stmtUpdate`
- Pesan keberhasilan: `$_SESSION["status_validasi"]`
- Pesan kegagalan: `$_SESSION["form_errors"]`
- Pemertahanan nilai masukan: `$_SESSION["old_input"]`
- Penutupan statement: `mysqli_stmt_close()`
**Hasil pemeriksaan aktual:**
Di dalam `if ($stmtUpdate)`, setelah `mysqli_stmt_bind_param()`, ditambahkan `if (mysqli_stmt_execute($stmtUpdate)) { ... } else { ... }` lalu `mysqli_stmt_close($stmtUpdate);` (baris 193-202). Jika eksekusi berhasil, `$_SESSION["status_validasi"]` diisi "Perubahan data berhasil disimpan." dan `form_errors` serta `old_input` dihapus dengan satu `unset()`. Jika gagal, `$_SESSION["form_errors"]` diisi "Perubahan data gagal disimpan ke database." dan `$_SESSION["old_input"]` diisi `$oldInput`. Statement ditutup setelah kedua cabang. `php -l` tanpa galat. Pengujian keberhasilan UPDATE lewat formulir dilakukan setelah alur redirect selesai (bagian H-J).
**Status:** Selesai

## G.6 Penanganan Hasil dan Kegagalan UPDATE
**Hasil pemeriksaan kode:**
- Record tidak ditemukan atau tidak dapat diperiksa: Ditangani
- Kueri UPDATE gagal disiapkan: Ditangani
- Eksekusi UPDATE gagal: Ditangani
- Eksekusi UPDATE berhasil: Ditangani
- Nilai masukan dipertahankan ketika gagal: Ya
- Statement ditutup: Ya
- Kode CREATE P13 tetap dipertahankan: Ya
**Catatan hasil pemeriksaan:**
Cabang `else` dari `if ($stmtUpdate)` ditambahkan (baris 202-205): jika `mysqli_prepare()` gagal, `$_SESSION["form_errors"]` diisi "Kueri UPDATE gagal disiapkan." dan `$_SESSION["old_input"]` diisi `$oldInput`. Susunan akhir blok POST sama dengan struktur modul: `if (count($errors) > 0)` → `elseif ($aksiForm === "update")` berisi pemeriksaan record (`$stmtCek`), percabangan `!$recordAda`, kueri `UPDATE ... WHERE id = ?`, `mysqli_prepare`, bind 9 parameter `"ssisssssi"`, `mysqli_stmt_execute` dengan cabang berhasil/gagal, `mysqli_stmt_close`, dan `else` prepare gagal → `else` berisi seluruh kode INSERT baseline (tidak diganti komentar). Kedua statement (`$stmtCek`, `$stmtUpdate`) ditutup setelah dipakai. `php -l` tanpa galat.
Uji awal dengan `curl` (redirect masih memakai `index.php#contact` baseline): (1) POST `aksi=update&id=9` dengan data yang sama persis dengan record → HTTP 302, halaman berikutnya menampilkan "Perubahan data berhasil disimpan.", isi record id 9 dan jumlah record (9) tidak berubah, dan pada GET berikutnya pesan tidak muncul lagi; (2) POST `aksi=update&id=999` → HTTP 302, pesan "Data yang akan diubah tidak ditemukan atau tidak dapat diperiksa." tampil dan nilai masukan (nama "Tidak Ada") terisi kembali di formulir, jumlah record tetap 9. Kegagalan `mysqli_prepare()` dan `mysqli_stmt_execute()` hanya diperiksa lewat kode karena tidak dapat direproduksi tanpa mengubah struktur tabel. Pengujian integrasi UPDATE lewat formulir dilakukan pada J.4.
**Status:** Selesai
**Catatan kendala:**
Tidak ada

## H.1 Memahami Pola PRG
- Metode pengiriman formulir: POST
- Metode setelah redirect: GET
- Fungsi redirect: `header()`
- Penghentian pemrosesan: `exit`
- Penyimpanan pesan sementara: Session
**Hasil pemeriksaan aktual:**
`session_start()` berada di baris 2. Formulir tambah dan edit memakai satu elemen `<form id="contactForm" ... action="index.php" method="post">` (baris 460). Seluruh pemrosesan POST berada di blok `if ($_SERVER["REQUEST_METHOD"] === "POST")` (baris 71-260), jauh sebelum keluaran HTML `<!doctype html>` (baris 327), sehingga `header()` masih dapat dikirim. Setiap jalur POST diakhiri `header("Location: ...")` + `exit`: aksi tidak valid (baris 80-81), primary key tidak valid (baris 93-94), dan akhir blok POST (baris 258-259). Pesan hasil proses dan nilai masukan disimpan di `$_SESSION` lalu dibaca pada permintaan GET setelah redirect. Tidak ada kode yang ditambahkan pada tahap ini; alur POST → redirect → GET sudah terlihat pada uji `curl` G.6 (POST menghasilkan 302, GET berikutnya menampilkan pesan, dan muat ulang tidak mengirim ulang POST).
**Status:** Selesai

## H.2 Penentuan Tujuan Redirect
- Variabel pemeriksaan: `$updateGagal`
- Kondisi: Aksi `update` dan terdapat pesan kesalahan.
- Tujuan ketika UPDATE gagal: `index.php?id={id}#contact`
- Tujuan ketika UPDATE berhasil: `index.php#contact`
- Fungsi redirect: `header()`
- Penghentian pemrosesan: `exit`
**Hasil pemeriksaan aktual:**
Redirect lama `header("Location: index.php#contact"); exit;` di akhir blok POST diganti dengan `$updateGagal = ($aksiForm === "update" && count($_SESSION["form_errors"] ?? []) > 0);`, `$tujuan` (`index.php?id=` . `$idUpdate` . `#contact` bila gagal, `index.php#contact` bila tidak), lalu satu `header("Location: " . $tujuan); exit;` (baris 257-265). Di dalam blok POST hanya ada tiga `header()`: dua milik penolakan aksi/primary key tidak valid (bagian E, diikuti `exit`) dan satu di akhir blok, sehingga tidak ada redirect ganda. `php -l` tanpa galat. Uji `curl` (semua HTTP 302): update id 9 dengan semester 0 → `index.php?id=9#contact` dan halaman edit menampilkan "Semester harus berupa angka 1 sampai 14."; update id 999 (record tidak ada) → `index.php?id=999#contact`; update id 9 data valid → `index.php#contact`; tambah tidak valid, update id 0, dan aksi `hapus` → `index.php#contact`. Jumlah record tetap 9.
**Status:** Selesai
**Catatan kendala:**
Tidak ada

## H.3 Pemertahanan Konteks Edit
**Hasil pemeriksaan kode:**
- Kondisi kegagalan UPDATE: Sesuai
- Primary key disertakan pada tujuan redirect ketika gagal: Ya
- Tujuan redirect ketika gagal: `index.php?id={id}#contact`
- Tujuan redirect ketika berhasil: `index.php#contact`
**Catatan hasil pemeriksaan:**
Kondisi `$updateGagal` memeriksa `$_SESSION["form_errors"]`, sehingga keempat jalur kegagalan yang mengisi session tersebut (validasi gagal pada F.5, record tidak ditemukan pada G.2, prepare gagal pada G.6, dan eksekusi gagal pada G.5) semuanya mengembalikan peramban ke formulir edit record yang sama selama primary key valid. Pada aksi `tambah`, `$idUpdate` bernilai `null` dan `$updateGagal` selalu `false`, sehingga tujuan tetap `index.php#contact`. Hasil uji H.2 memperlihatkan tujuan ketika gagal memuat `?id=9` (dan `?id=999` untuk record yang tidak ada), sedangkan ketika berhasil tidak menyertakan parameter `id`. Tidak ada kode baru pada tahap ini.
**Status:** Selesai

## H.4 Penampilan Flash Message
- Variabel pesan kesalahan: `$errors`
- Variabel pesan keberhasilan: `$statusValidasi`
- Tampilan pesan kesalahan: `form-feedback-error`
- Tampilan pesan keberhasilan: `form-feedback-success`
- Fungsi penanganan keluaran: `bersihkan()`
**Hasil pemeriksaan aktual:**
- Pesan kesalahan: Tersedia
- Pesan keberhasilan: Tersedia
- Posisi pesan: Sebelum formulir
Blok `<?php if (count($errors) > 0): ?> <ul class="form-feedback-error"> ... <?php elseif ($statusValidasi !== ""): ?> <p class="form-feedback-success"> ... <?php endif; ?>` dari P12/P13 tetap dipertahankan dan berada tepat sebelum elemen pembuka `<form id="contactForm">` di bagian Kontak. Pesan kesalahan diprioritaskan (cabang `if`), pesan keberhasilan hanya tampil bila tidak ada kesalahan, dan keduanya dicetak melalui `bersihkan()`. Tidak ada elemen pesan baru. Pada uji G.6 dan H.2, kotak hijau "Perubahan data berhasil disimpan." dan kotak merah pesan kesalahan tampil di bagian Kontak setelah redirect.
**Status:** Selesai

## H.5 Pengelolaan Flash Message dan Session
**Hasil pemeriksaan aktual:**
- Pengambilan `form_errors`: Sesuai
- Pengambilan `status_validasi`: Sesuai
- Pengambilan `old_input`: Sesuai
- Pemeriksaan `hasOldInput`: Belum sesuai (baris `$hasOldInput` ditambahkan pada tahap I.2 sesuai urutan modul)
- Pengambilan `blokir_form`: Sesuai
- Penghapusan session setelah diambil: Sesuai
Blok pengambilan session baseline (`$errors`, `$statusValidasi`, `$oldInput`) dipertahankan, lalu ditambahkan `$blokirForm = $_SESSION["blokir_form"] ?? false;` (ditandai `// P14`) sebelum bagian `unset()`, dan `unset($_SESSION["blokir_form"]);` (ditandai `// P14`) setelah tiga `unset()` baseline. Nilai `$blokirForm` diambil sebelum session-nya dihapus sehingga tetap tersedia untuk bagian HTML (dipakai pada J.3). Blok ini berada setelah blok POST dan sebelum penentuan mode formulir (`// P13: Menentukan mode formulir dan status record.`). `php -l` tanpa galat; halaman tetap HTTP 200.
**Status:** Selesai
**Catatan kendala:**
Tidak ada

## I.1 Penyimpanan Nilai Masukan ke Session
**Hasil pemeriksaan kode:**
- Validasi gagal: Tersedia
- Record tidak ditemukan: Tersedia
- Kueri UPDATE gagal disiapkan: Tersedia
- Eksekusi UPDATE gagal: Tersedia
**Catatan hasil pemeriksaan:**
`$_SESSION["old_input"] = $oldInput;` tersedia pada keempat kondisi kegagalan jalur UPDATE: cabang `if (count($errors) > 0)` (validasi gagal, F.5), cabang `if (!$recordAda)` (record tidak ditemukan/tidak dapat diperiksa, G.2), cabang `else` dari `mysqli_stmt_execute($stmtUpdate)` (eksekusi gagal, G.5), dan cabang `else` dari `if ($stmtUpdate)` (prepare gagal, G.6). Dua penyimpanan lain adalah milik jalur CREATE baseline (eksekusi dan prepare INSERT gagal), dan `$_SESSION["old_input"] = [];` pada primary key tidak valid (E.3) sengaja mengosongkan nilai masukan. Tidak ada penyimpanan `$oldInput` di luar kondisi kegagalan; pada UPDATE berhasil `old_input` justru dihapus. Uji G.6/H.2 memperlihatkan nilai masukan (nama "Tidak Ada") terisi kembali setelah record tidak ditemukan.
**Status pemeriksaan:** Sesuai
**Catatan kendala:**
Tidak ada

## I.2 Pengambilan Nilai Masukan dari Session
**Hasil pemeriksaan kode:**
- Pengambilan `$oldInput`: Sesuai
- Deklarasi `$hasOldInput`: Sesuai
- Penghapusan `$_SESSION["old_input"]`: Sesuai
- Urutan penempatan kode: Sesuai
**Catatan hasil pemeriksaan:**
Baris `$hasOldInput = isset($_SESSION["old_input"]);` ditambahkan tepat setelah `$oldInput = $_SESSION["old_input"] ?? [];` dan sebelum blok `unset()`, sehingga nilainya `true` hanya bila session `old_input` benar-benar ada pada permintaan GET setelah redirect. `unset($_SESSION["old_input"]);` baseline tetap ada setelahnya sehingga nilai masukan hanya dipakai satu kali. Ketiganya berada sebelum penentuan sumber nilai formulir (`$nilaiForm`). Dengan ini pemeriksaan `hasOldInput` yang ditandai "Belum sesuai" pada H.5 kini sesuai. `php -l` tanpa galat.
**Status pemeriksaan:** Sesuai
**Catatan kendala:**
Tidak ada

## I.3 Penentuan Sumber Nilai Formulir
**Hasil pemeriksaan kode:**
- `$nilaiForm` menggunakan `$dataEdit` ketika record ditemukan dan tidak terdapat old input: Sesuai
- `$nilaiForm` menggunakan `$oldInput` ketika old input tersedia: Sesuai
- `$minatForm` menggunakan sumber nilai yang sesuai: Sesuai
**Catatan hasil pemeriksaan:**
`$nilaiForm = $recordDitemukan ? $dataEdit : $oldInput;` diganti menjadi `$nilaiForm = ($recordDitemukan && !$hasOldInput) ? $dataEdit : $oldInput;` dan kondisi `$minatForm` diganti menjadi `($recordDitemukan && !$hasOldInput)` dengan cabang yang sama seperti baseline (`array_map("trim", explode(",", $dataEdit["minat"]))` atau `$oldInput["minat"] ?? []`). Keduanya tetap berada setelah pengambilan nilai session dan penentuan `$modeEdit`/`$recordDitemukan`. Akibatnya masukan terakhir pengguna diprioritaskan bila ada, dan data record dari basis data dipakai bila belum ada masukan sebelumnya. `php -l` tanpa galat. Pengujian tampilan dilakukan pada I.4.
**Status pemeriksaan:** Sesuai
**Catatan kendala:**
Tidak ada

## I.4 Pengujian Pemertahanan Nilai Formulir
**Data record yang diuji:**
- ID record: 9
- Nama: juli
**Hasil pengujian:**
| Elemen formulir | Hasil tampilan |
| -------------------- | --------------------- |
| Nama | Sesuai |
| Email | Sesuai |
| Semester | Sesuai |
| Tanggal | Sesuai |
| Radio jenis pesan | Sesuai |
| Checkbox minat | Sesuai |
| Select program studi | Sesuai |
| Pesan | Sesuai |
**Catatan hasil pengujian:**
Pengujian lewat `curl` dengan cookie session terhadap `index.php?id=9`. (1) Formulir edit awal menampilkan data record: nama "juli", email juli@gmail.com, semester 1, tanggal 2026-12-14, radio Pertanyaan, checkbox HTML, select Teknik Informatika, pesan "halo saya juli", hidden `aksi=update` dan `id=9`, tombol Simpan Perubahan dan tautan Batal. (2) Dikirim perubahan dengan semester 0 beserta nilai lain yang sengaja berbeda dari record: nama "Juli Uji Prefill", email juli.uji@contoh.com, tanggal 2026-12-15, radio Saran, checkbox HTML dan CSS, prodi SI, pesan "pesan uji pemertahanan nilai" → HTTP 302 ke `index.php?id=9#contact`. (3) Formulir edit setelah redirect menampilkan kotak merah "Semester harus berupa angka 1 sampai 14." dan kedelapan elemen berisi nilai yang dikirim sebelum validasi gagal (nama "Juli Uji Prefill", semester 0, radio Saran, checkbox HTML+CSS, select Sistem Informasi, dst.), bukan data basis data; hidden `aksi=update` dan `id=9` serta tombol Simpan Perubahan tetap tersedia sehingga pengguna dapat langsung memperbaiki. (4) Pemuatan ulang `?id=9` berikutnya kembali menampilkan data record dari basis data (session `old_input` sudah dihapus) dan record id 9 di basis data tidak berubah.
**Status pengujian:** Berhasil
**Catatan kendala:**
Tidak ada

## I.5 Pengujian Primary Key dan Record Tidak Ditemukan
**Hasil pengujian primary key tidak valid:**
- ID yang diuji: abc (lewat GET `?id=abc`) dan abc (lewat POST `aksi=update&id=abc`)
- Pesan kesalahan: Ditampilkan
- Formulir: Tidak diblokir (lihat catatan)
**Hasil pengujian record tidak ditemukan:**
- ID yang diuji: 999
- Pesan kesalahan: Ditampilkan
- Formulir edit: Ditampilkan
- Tombol Simpan Perubahan: Tidak ditampilkan
**Catatan hasil pengujian:**
(a) `GET index.php?id=abc` → HTTP 200, `$pesanEdit` menampilkan "ID data tidak valid."; formulir masih tampil tetapi tanpa hidden `aksi`/`id` dan tanpa tombol pengiriman. `POST aksi=update&id=abc` → HTTP 302 ke `index.php#contact`, halaman berikutnya menampilkan "ID data tidak valid. Perubahan tidak dapat disimpan." dan session `blokir_form` terisi; namun formulir masih tampil karena kondisi `if (!$blokirForm)` pada bagian HTML baru ditambahkan pada tahap J.3 (diuji ulang di sana). (b) `GET index.php?id=999` → HTTP 200, pesan "Data dengan ID tersebut tidak ditemukan." tampil, formulir edit tampil dengan nilai kosong, tanpa hidden `aksi`/`id`, tanpa tombol Simpan Perubahan maupun Kirim karena `$recordDitemukan` bernilai `false`. Perbedaan penanganan sesuai modul: primary key tidak valid → pesan + pemblokiran formulir (POST), record tidak ditemukan → pesan tanpa tindakan simpan.
**Status pengujian:** Berhasil
**Catatan kendala:**
Pemblokiran tampilan formulir untuk primary key tidak valid belum terlihat pada tahap ini karena kondisi `if (!$blokirForm)` baru diterapkan pada J.3 sesuai urutan modul.

## J.1 Memastikan Pemisahan Aksi Formulir
**Hasil pemeriksaan formulir tambah:**
- Nilai `aksi`: tambah
- Primary key: Tidak dikirimkan
**Hasil pemeriksaan formulir edit:**
- Nilai `aksi`: update
- Primary key: 9
**Hasil pemeriksaan record tidak ditemukan:**
- Aksi UPDATE: Tidak dikirimkan
- Primary key UPDATE: Tidak dikirimkan
**Catatan hasil pemeriksaan:**
Kode hidden input dari D.3 tetap berada tepat setelah elemen pembuka `<form>` dan sebelum `<p class="form-feedback">`: `if ($modeEdit && $recordDitemukan)` mengirim `aksi=update` dan `id` dari `$dataEdit["id"]`, `elseif (!$modeEdit)` mengirim `aksi=tambah`. Pemeriksaan HTML yang dihasilkan: mode tambah (`index.php`) memuat `<input type="hidden" name="aksi" value="tambah">` tanpa input `id`; mode edit `?id=9` memuat `aksi=update` dan `id=9`; mode edit `?id=999` (record tidak ada) tidak memuat input `aksi` maupun `id`. Nilai ini pula yang diproses blok POST (uji G.6/H.2: aksi `update` masuk cabang UPDATE, aksi `tambah` masuk cabang CREATE, aksi lain ditolak).
**Status:** Selesai

## J.2 Memastikan Formulir Edit Berdasarkan Record
**Hasil pemeriksaan record ditemukan:**
- Data awal formulir: Ditampilkan
- Tombol Simpan Perubahan: Ditampilkan
- Tautan Batal: Ditampilkan
**Hasil pemeriksaan record tidak ditemukan:**
- Pesan data tidak ditemukan: Ditampilkan
- Tombol pengiriman formulir: Tidak ditampilkan
**Hasil pemeriksaan mode tambah:**
- Tombol Kirim: Ditampilkan
- Tombol Batal: Ditampilkan
**Catatan hasil pengujian:**
Kondisi `if ($modeEdit && $recordDitemukan)` dipakai pada hidden input `aksi`/`id` dan pada tombol Simpan Perubahan + tautan `<a href="index.php#contact">Batal</a>`; `elseif (!$modeEdit)` menampilkan tombol Kirim dan Batal (reset). Uji: `?id=9` menampilkan data awal record, tombol Simpan Perubahan, dan tautan Batal yang mengarah ke `index.php#contact`; `?id=999` menampilkan pesan "Data dengan ID tersebut tidak ditemukan." lewat `$pesanEdit`, elemen formulir masih tampil tetapi tanpa tombol pengiriman dan tanpa hidden input UPDATE; mode tambah menampilkan tombol Kirim dan Batal. Tidak ada elemen formulir lain yang diubah.
**Status:** Selesai

## J.3 Menerapkan dan Menguji Kondisi Penampilan Formulir
- Kondisi penampilan: `if (!$blokirForm)`
- Pengujian kondisi normal: Formulir ditampilkan
- Pengujian sementara `$blokirForm = true`: Formulir disembunyikan
- Setelah perintah sementara dihapus: Formulir ditampilkan
- Perintah pengujian sementara: Sudah dihapus
**Catatan hasil pengujian:**
`<?php if (!$blokirForm): ?>` ditambahkan tepat sebelum elemen pembuka `<form id="contactForm">` dan `<?php endif; ?>` tepat setelah `</form>`; seluruh isi formulir tidak diubah. Uji: (1) kondisi normal, `index.php` HTTP 200 dan formulir tampil; (2) ditambahkan sementara `$blokirForm = true; #sementara` setelah pengambilan `$_SESSION["blokir_form"]` dan sebelum `unset()`, halaman dimuat ulang → formulir tidak tampil, sedangkan judul Kontak dan daftar data kontak tetap tampil; (3) baris sementara dihapus, `php -l` tanpa galat, halaman dimuat ulang → formulir tampil kembali; `git diff` hanya memuat dua baris `if`/`endif`. (4) Uji pemblokiran nyata: POST `aksi=hapus` → 302, halaman berikutnya menampilkan "Aksi formulir tidak valid. Tidak ada perubahan data yang dilakukan." tanpa formulir; POST `aksi=update&id=abc` → 302, menampilkan "ID data tidak valid. Perubahan tidak dapat disimpan." tanpa formulir (melengkapi catatan I.5). Pada GET berikutnya pesan hilang dan formulir tampil kembali karena session `blokir_form` sudah dihapus.
**Status:** Selesai

## J.4 Memverifikasi Hasil UPDATE melalui READ
**Data record yang diuji:**
- ID record: 9
- Nama sebelum UPDATE: juli
- Nama setelah UPDATE: Juli Hasil UPDATE P14
**Hasil pengujian:**
- Proses UPDATE: Berhasil
- Pesan keberhasilan: Ditampilkan
- Data terbaru pada READ: Ditampilkan
- Kesesuaian data hasil READ: Sesuai
**Catatan hasil pengujian:**
Pengujian lewat peramban (panel peramban Claude di aplikasi desktop, JavaScript aktif). Di halaman P14 dipilih tautan Edit pada record id 9 (`index.php?id=9#contact`); formulir edit menampilkan data record (nama "juli", semester 1, minat HTML, prodi TI). Tiga atribut diubah: nama menjadi "Juli Hasil UPDATE P14", semester menjadi 2, dan checkbox CSS dicentang (minat menjadi HTML dan CSS); atribut lain dibiarkan. Setelah tombol Simpan Perubahan ditekan, peramban diarahkan ke `index.php#contact`, kotak hijau "Perubahan data berhasil disimpan." tampil di atas formulir tambah yang kosong, dan bagian "Data Kontak dari Basis Data" menampilkan record id 9 dengan Nama "Juli Hasil UPDATE P14", Semester 2, Topik "HTML, CSS"; email, tanggal, jenis pesan, prodi, dan pesan tidak berubah. Pemeriksaan langsung di MySQL (`SELECT ... WHERE id = 9`) menunjukkan nilai yang sama dan jumlah record tetap 9 (tidak ada record baru). Setelah halaman dibuka ulang, pesan keberhasilan tidak muncul lagi (flash satu kali) dan data terbaru tetap tampil pada READ.
**Status:** Berhasil
**Catatan kendala:**
Tidak ada

## K. Penugasan Pertemuan 14 (Hasil Akhir)
**Penerapan pada `index.php` P14:**
1. Penerimaan data perubahan melalui POST dengan pemeriksaan aksi formulir (`tambah`/`update`) dan validasi primary key (`FILTER_VALIDATE_INT`, minimum 1): bagian E.
2. Validasi dan normalisasi data masukan di sisi peladen sebelum penyimpanan (`trim()`, pembatasan dan `array_unique()` checkbox, 8 aturan validasi): bagian F.
3. Penyimpanan perubahan dengan `UPDATE tbl_kontak_2611500008 SET ... WHERE id = ?` memakai MySQLi Prepared Statement (prepare, bind `"ssisssssi"`, execute, close): bagian G.
4. Pemeriksaan keberadaan record (`SELECT id ... WHERE id = ?`) sebelum UPDATE: G.1-G.2.
5. Pola PRG dan flash message berbasis session; redirect ke `index.php?id={id}#contact` bila UPDATE gagal dan `index.php#contact` bila berhasil: bagian H.
6. Pemertahanan dan penampilan kembali nilai masukan (`$oldInput`, `$hasOldInput`, `$nilaiForm`, `$minatForm`) ketika validasi/UPDATE gagal: bagian I.
7. Pemisahan aksi formulir tambah dan edit, pemblokiran formulir (`$blokirForm`) untuk aksi/primary key tidak valid, serta CREATE dan READ tetap berfungsi: bagian J.
8. Verifikasi hasil UPDATE melalui READ: J.4.
**Uji CREATE setelah P14:** dari formulir tambah dikirim data "Uji CREATE P14", uji.create.p14@contoh.com, semester 3, 2026-12-14, saran, HTML+CSS, TI → HTTP 302, pesan "Data berhasil disimpan ke database." tampil, dan record baru id 10 tersimpan serta tampil pada READ. Fitur CREATE dan READ dari P13 tetap berjalan.
**Ekspor basis data:** `db_pwd_2611500008` diekspor ke `pertemuan-14/db_pwd_2611500008.sql` menggunakan `mysqldump` bawaan Laragon (MySQL 8.4.3) dengan opsi `--single-transaction --skip-dump-date --complete-insert --skip-extended-insert --default-character-set=utf8mb4`, format yang sama dengan ekspor P12/P13. Isi berkas: `DROP TABLE IF EXISTS` + `CREATE TABLE tbl_kontak_2611500008` (9 atribut, `PRIMARY KEY (id)`, `AUTO_INCREMENT=11`) dan 10 baris `INSERT` (id 1-10), termasuk record id 9 hasil UPDATE P14 ("Juli Hasil UPDATE P14", semester 2, HTML, CSS) dan id 10 hasil uji CREATE. Verifikasi: berkas diimpor ke basis data sementara `db_uji_ekspor_p14`, `CHECKSUM TABLE` kedua tabel sama (389801034), jumlah baris 10 = 10, tidak ada baris yang berbeda, dan index hanya `PRIMARY`; basis data sementara kemudian dihapus.
**Pemeriksaan akhir:** `index.php`, `koneksi.php`, dan `fungsi.php` lolos `php -l`; halaman P14 tampil HTTP 200 tanpa warning/notice dan tidak ada kode uji sementara yang tertinggal. Seluruh perubahan P14 hanya pada direktori `pertemuan-14/`; `pertemuan-13/` tidak diubah. Batasan P14: operasi DELETE dan pengelolaan lebih dari satu tabel tidak dikerjakan.
**Cara menjalankan:** Start All di Laragon (Apache dan MySQL), pastikan basis data `db_pwd_2611500008` tersedia (bila belum, impor `pertemuan-14/db_pwd_2611500008.sql` lewat phpMyAdmin), lalu buka `http://localhost/PWD/2627o/ti1a/2611500008-PWD-TI1A-2627O/pertemuan-14/`. Pilih tautan Edit pada salah satu data kontak, ubah isian, dan tekan Simpan Perubahan; perubahan tersimpan ke `tbl_kontak_2611500008` dan langsung tampil pada "Data Kontak dari Basis Data". Formulir tambah (Kirim) tetap menyimpan data baru.