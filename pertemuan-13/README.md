## B.1 Pemeriksaan Artefak Baseline P12
- Direktori sumber: pertemuan-12/
- Status aplikasi: Dapat dijalankan
- Tampilan profil dan navigasi: Berfungsi
- Formulir Kontak: Dapat ditampilkan
- Fitur READ: Data kontak berhasil ditampilkan
- Fitur CREATE: Data kontak baru berhasil disimpan
Catatan hasil pemeriksaan:
Aplikasi P12 dapat dijalankan melalui localhost. Data kontak dari tabel 'tbl_kontak_2611500008 berhasil ditampilkan. Formulir tambah juga dapat digunakan untuk menyimpan data kontak baru.
Status pemeriksaan:
Berhasil
Catatan kendala:
Tidak ada

## B.2 Pemeriksaan Struktur Direktori dan Lingkungan Pengembangan

**Lokasi direktori proyek:**
`C:\laragon\www\PWD\2611500008-PWD-TI1A-2627O\pertemuan-13\ `
**Hasil pemeriksaan struktur direktori:**
- `index.php`: Sesuai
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
**Alamat aplikasi P13:**
`http://localhost/PWD/2611500008-PWD-TI1A-2627O/pertemuan-13/`
**Hasil pengujian aplikasi:**
- Halaman utama: Dapat diakses
- Tampilan profil dan navigasi: Sesuai
- Formulir Kontak: Dapat ditampilkan
- Penyajian data kontak: Data berhasil ditampilkan
**Catatan hasil pemeriksaan:**
aplikasi P13 dapat diakses melalui localhost dan data kontak dapat
ditampilkan.
**Status pemeriksaan:** Berhasil
**Catatan kendala:**
Tidak ada

## B.3 Pemeriksaan Basis Data dan Tabel Kontak

- Nama basis data: db_pwd_2611500008
- Nama tabel: tbl_kontak_2611500008
- Atribut primary key: id
- Tipe data id: INT
- AUTO_INCREMENT: Ya
- Jumlah record saat pemeriksaan: 7
- Record yang tersedia untuk pengujian: ID 1, 2, 3, 4, 5, 6, 7 
Hasil pemeriksaan:
- Basis data tersedia: Ya
- Tabel kontak tersedia: Ya
- Primary key dan AUTO_INCREMENT sesuai: Ya
- Record kontak tersedia: Ya
Catatan: tidak ada kendala

## D.3 Pengujian Tautan Edit dan Pengiriman Primary Key
**Hasil pemeriksaan tautan Edit:**
| ID Record | Tautan Edit | Parameter ID pada URL | Hasil |
| --- | --- | --- | --- |
| 6 | Dipilih | `id=6` | Sesuai |
| 7 | Dipilih | `id=7` | Sesuai |
**Contoh URL yang dihasilkan:**
- Record ID 6: `index.php?id=6#contact`
- Record ID 7: `index.php?id=7#contact`
**Catatan hasil pengujian:**
pegujian berhasil dan berjalan dengan baik
**Status pengujian:** Berhasil
**Catatan kendala:**
Tidak ada

## E.4 Pengujian Penerimaan dan Validasi Primary Key melalui GET

**Hasil pengujian:**

| Parameter ID | Kondisi yang Diuji        | Hasil Aktual              |
| ------------ | ------------------------- | ------------------------- |
| `7`          | Bilangan bulat positif    | Lolos validasi            |
| `abc`        | Bukan bilangan bulat      | Ditolak                   |
| `0`          | Di bawah batas minimal 1  | Ditolak                   |

**Contoh URL yang diuji:**

- ID valid: `index.php?id=9#contact`
- ID tidak valid: `index.php?id=abc#contact`
- ID tidak valid: `index.php?id=0#contact`

**Catatan hasil pengujian:**

id 7 tidak menghasilkan pesan 'ID data tidak valid.'
sedangkan id '0' dan 'abc' menghasilkan 'ID data tidak valid.'

**Status pengujian:** Berhasil

**Catatan kendala:**
Tidak ada

## F.7 Pengujian Pengambilan Satu Record Menggunakan MySQLi Prepared Statement

### 1. Kueri SELECT

Kueri yang digunakan untuk mengambil satu record berdasarkan primary key:

```sql
SELECT * FROM tbl_kontak_2611500008 WHERE id = ?
```

### 2. Penggunaan MySQLi Prepared Statement

- `mysqli_prepare()`: menyiapkan statement SELECT.
- `mysqli_stmt_bind_param()`: mengikat parameter ID menggunakan tipe `i` (integer).
- `mysqli_stmt_execute()`: menjalankan statement.
- `mysqli_stmt_get_result()`: mengambil hasil kueri.
- `mysqli_fetch_assoc()`: mengambil satu record dalam bentuk larik asosiatif.
- `mysqli_free_result()`: melepaskan hasil kueri.
- `mysqli_stmt_close()`: menutup statement.

### 3. Penanganan Kondisi

| Kondisi                   | Pesan aplikasi                            |
| ------------------------- | ----------------------------------------- |
| Persiapan statement gagal | Kueri pengambilan data gagal disiapkan.   |
| Eksekusi kueri gagal      | Kueri pengambilan data gagal dijalankan.  |
| Hasil kueri gagal dibaca  | Hasil pengambilan data gagal dibaca.      |
| Record tidak ditemukan    | Data dengan ID tersebut tidak ditemukan.  |
| Record ditemukan          | Data berhasil ditemukan.                  |

### 4. Hasil Pengujian

| ID yang Diuji | Kondisi Record         | Pesan Aktual                  | Hasil                 |
| ------------- | ---------------------- | ----------------------------- | --------------------- |
| 7             | Record tersedia        | Data berhasil ditemukan       | Sesuai                |
| 122           | Record tidak tersedia  | Data dengan id tersebut tidak ditemukan  | Sesuai     |

### 5. Catatan Hasil Pengujian
aplikasi berhasil mengambil record berdasarkan
ID dan menampilkan pesan yang sesuai ketika record tidak ditemukan
**Status pengujian:** Berhasil
**Catatan kendala:**
Tidak ada

## G.1 Penentuan Sumber Nilai Formulir
**Variabel yang digunakan:**
| Variabel | Fungsi |
| ------------------ | ---------------------------------------------------------- |
| `$modeEdit` | Menentukan apakah URL memuat parameter `id` |
| `$recordDitemukan` | Menentukan apakah record berhasil diperoleh melalui SELECT |
| `$nilaiForm` | Menentukan sumber nilai awal formulir |
| `$oldInput` | Mempertahankan masukan sebelumnya pada formulir tambah |
**Hasil pemeriksaan kode:**
- Kode pengambilan `$oldInput` dari session: Tetap tersedia
- Deklarasi `$modeEdit`: Sesuai
- Deklarasi `$recordDitemukan`: Sesuai
- Penentuan `$nilaiForm`: Sesuai
**Catatan hasil pemeriksaan:**
sumber nilai formulir telah dibedakan antara data
record hasil SELECT dan old input.
**Status pemeriksaan:** Sesuai
**Catatan kendala:**
Tidak ada

## G. 2 Pengolahan Data Minat untuk Checkbox
**Kode pengolahan:**
```php
$minatForm = $recordDitemukan
? array_map("trim", explode(",", $dataEdit["minat"]))
: ($oldInput["minat"] ?? []);
```
**Hasil pemeriksaan kode:**
- Sumber data mode edit: `$dataEdit["minat"]`
- Pemisah data: koma (`,`)
- Fungsi pemisah teks: `explode()`
- Fungsi penghapus spasi: `array_map("trim", ...)`
- Sumber data mode tambah: `$oldInput["minat"]`
**Contoh perubahan data:**
Data teks: `HTML, CSS`
Hasil larik: `["HTML", "CSS"]`
**Catatan hasil pemeriksaan:**
[Tuliskan hasil pemeriksaan aktual terhadap kode pengolahan data minat.]
**Status pemeriksaan:** Sesuai
**Catatan kendala:**
Tidak ada

## G.3 Penerapan Nilai Awal pada Input dan Textarea
**Elemen formulir yang diperbarui:**
| Elemen | Sumber nilai | Pengamanan keluaran |
| -------- | ------------------------ | ------------------- |
| Nama | `$nilaiForm["nama"]` | `bersihkan()` |
| Email | `$nilaiForm["email"]` | `bersihkan()` |
| Semester | `$nilaiForm["semester"]` | `bersihkan()` |
| Tanggal | `$ nilaiForm["tanggal"]` | `bersihkan()` |
| Pesan | `$nilaiForm["pesan"]` | `bersihkan()` |
**Hasil pemeriksaan kode:**
- Input nama: Sesuai
- Input email: Sesuai
- Input semester: Sesuai
- Input tanggal: Sesuai
- Textarea pesan: Sesuai
**Catatan hasil pemeriksaan:**
penggunaan `$nilaiForm` dan `bersihkan()` pada kelima
elemen berjalan dengan baik.
**Status pemeriksaan:** Sesuai
**Catatan kendala:**
Tidak ada

## G.4 Pengujian Prefill Radio, Checkbox, dan Select
**Data pilihan pada record yang diuji:**
- ID record: 8
- Jenis pesan: Pertanyaan
- Minat: HTML, CSS
- Program studi: Sistem Informasi
**Hasil pemeriksaan formulir edit:**
| Elemen | Data pada record | Hasil tampilan |
| -------------------- | ----------------------- | --------------------- |
| Radio jenis pesan | 8 | Sesuai |
| Checkbox HTML | Dipilih | Sesuai |
| Checkbox CSS | Dipilih | Sesuai |
| Select program studi | 8 | Sesuai |
**Pemeriksaan formulir tambah:**
- Radio jenis pesan: Sesuai
- Checkbox minat: Sesuai
- Select program studi: Sesuai
**Catatan hasil pengujian:**
pilihan yang ditampilkan pada formulir edit sesuai dengan
data record dan mekanisme old input pada formulir tambah tetap berfungsi.
**Status pengujian:** Berhasil
**Catatan kendala:**
Tidak ada

## G.5 Pengujian Mode Formulir Tambah dan Edit
### 1. Mode Tambah
- Tombol Kirim: Ditampilkan
- Tombol Batal: Ditampilkan
- Validasi JavaScript: Berfungsi
### 2. Mode Edit
- Data awal formulir: Sesuai
- Tombol Kirim: Tidak ditampilkan
- Tombol Batal: Tidak ditampilkan
- Keterangan penyimpanan perubahan P14: Ditampilkan
- Pengiriman formulir edit: Dicegah
**Catatan hasil pengujian:**
pemeriksaan mode tambah dan mode edit. folmulir tambah
berfungsi dan formulir edit hanya digunakan untuk menampilkan data awal.
**Batas implementasi P13:**
Formulir edit belum memiliki mekanisme penyimpanan perubahan. Operasi UPDATE akan dikembangkan
pada P14.
**Status pengujian:** Berhasil
**Catatan kendala:**
Tidak ada