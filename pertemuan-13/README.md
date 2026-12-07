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