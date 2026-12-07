# LAPORAN PRAKTIKUM 06
## RELASI & TRANSAKSI PESERTA

### A. Tujuan Praktikum

Praktikum Pertemuan 06 bertujuan untuk memahami dan menerapkan relasi antartabel serta transaksi database dalam proses pendaftaran peserta ke suatu jadwal.

Tujuan praktikum meliputi:

1. Memahami relasi antara tabel User, Jadwal, dan Peserta.
2. Menerapkan proses pendaftaran peserta.
3. Menerapkan transaksi database menggunakan tingkat isolasi Serializable.
4. Memahami mekanisme retry ketika terjadi konflik transaksi.
5. Menerapkan pembatalan pendaftaran dan cascade delete.
6. Melakukan pengujian kapasitas, unit test, dan database test.

### B. Persiapan Praktikum

Praktikum menggunakan backend yang telah dikembangkan pada pertemuan sebelumnya.

Teknologi yang digunakan:

1. Visual Studio Code.
2. Node.js dan npm.
3. Laragon.
4. MySQL.
5. HeidiSQL.
6. Prisma ORM.
7. Postman.
8. PowerShell.

#### 1. Mengaktifkan Database MySQL

Database MySQL diaktifkan melalui aplikasi Laragon. Layanan MySQL digunakan sebagai tempat penyimpanan data pengguna, jadwal, dan peserta.

**Bukti database aktif:**

![Database aktif](bukti/01-database-aktif.png)

#### 2. Menjalankan Backend

Backend dijalankan melalui terminal menggunakan perintah:

```bash
npm run dev
```

Backend menyediakan layanan API yang digunakan selama praktikum.

**Bukti backend aktif:**

![Backend aktif](bukti/02-backend-aktif.png)

#### 3. Pemeriksaan Health Check

Pemeriksaan dilakukan melalui endpoint:

```bash
curl -i http://localhost:3000/api/v1/health
```

Hasil yang diharapkan adalah HTTP 200 dengan status `ok`.

**Bukti health check:**

![Health check](bukti/03-health-check.png)

### C. Implementasi Praktikum

#### 1. Relasi Database

Praktikum menggunakan tiga entitas utama:

- User: menyimpan informasi pengguna.
- Jadwal: menyimpan informasi jadwal dan kapasitas.
- Peserta: menyimpan informasi pendaftaran pengguna pada jadwal.

Tabel Peserta memiliki relasi dengan tabel User dan Jadwal. Kombinasi jadwalId dan userId dibuat unik untuk mencegah pendaftaran ganda.

**Bukti implementasi relasi database:**

![Relasi database](bukti/04-relasi-database.png)

#### 2. Transaksi Serializable

Transaksi digunakan untuk memastikan pemeriksaan kapasitas dan penyimpanan peserta berjalan secara konsisten.

Tingkat isolasi Serializable digunakan untuk menjaga konsistensi ketika beberapa pengguna melakukan pendaftaran secara bersamaan.

Apabila terjadi konflik transaksi dengan kode P2034, sistem dapat melakukan retry maksimal tiga kali.

**Bukti implementasi transaksi:**

![Transaksi Serializable](bukti/05-transaksi-serializable.png)

#### 3. Pendaftaran Peserta

Proses pendaftaran peserta meliputi:

1. Memeriksa keberadaan jadwal.
2. Memeriksa apakah pengguna sudah terdaftar.
3. Menghitung jumlah peserta.
4. Memeriksa kapasitas jadwal.
5. Menyimpan data pendaftaran apabila seluruh pemeriksaan berhasil.

**Bukti implementasi pendaftaran peserta:**

![Pendaftaran peserta](bukti/06-pendaftaran-peserta.png)

#### 4. Perubahan Kapasitas Jadwal

Perubahan kapasitas dilakukan dengan memeriksa jumlah peserta yang sudah terdaftar.

Apabila kapasitas baru lebih kecil daripada jumlah peserta, perubahan harus ditolak agar tidak terjadi ketidaksesuaian data.

**Bukti perubahan kapasitas:**

![Perubahan kapasitas](bukti/07-perubahan-kapasitas.png)

#### 5. Pembatalan Pendaftaran dan Cascade Delete

Pembatalan pendaftaran dilakukan berdasarkan ID jadwal dan identitas pengguna yang sedang login.

Penghapusan jadwal menggunakan mekanisme cascade sehingga data peserta yang berhubungan dapat ikut terhapus.

**Bukti pembatalan dan cascade delete:**

![Cascade delete](bukti/08-cascade-delete.png)

### D. Pengujian Praktikum

#### 1. Pengujian Demo Pendaftaran

Pengujian dilakukan untuk memastikan proses pendaftaran berjalan sesuai aturan.

Tahapan pengujian:

1. Membuat jadwal.
2. Mendaftarkan mahasiswa pertama.
3. Mencoba melakukan pendaftaran kembali.
4. Memastikan pendaftaran ganda ditolak.
5. Membatalkan pendaftaran.
6. Menghapus jadwal pengujian.

Perintah pengujian:

```bash
node scripts/demo.mjs
```

**Bukti pengujian demo:**

![Pengujian demo](bukti/09-pengujian-demo.png)

#### 2. Pengujian Kapasitas dengan Dua Akun

Pengujian dilakukan dengan mengatur kapasitas jadwal menjadi satu peserta.

Tahapan pengujian:

1. Mengatur kapasitas jadwal menjadi 1.
2. Mendaftarkan mahasiswa pertama.
3. Memastikan pendaftaran pertama berhasil.
4. Mendaftarkan mahasiswa kedua pada jadwal yang sama.
5. Memastikan pendaftaran kedua ditolak dengan HTTP 409 karena kelas penuh.

**Bukti pengujian kapasitas:**

![Pengujian kapasitas](bukti/10-pengujian-dua-akun.png)

#### 3. Pengujian Perubahan Kapasitas

Pengujian dilakukan untuk memastikan sistem dapat memvalidasi perubahan kapasitas.

Skenario pengujian:

- Mengubah kapasitas menjadi 0.
- Mengubah kapasitas menjadi 1 ketika terdapat satu peserta.
- Memeriksa hasil perubahan melalui database.

**Bukti pengujian perubahan kapasitas:**

![Perubahan kapasitas](bukti/11-uji-perubahan-kapasitas.png)

#### 4. Pengujian Unit Test

Unit test dilakukan untuk memeriksa aturan transaksi tanpa menghubungkan pengujian secara langsung ke database.

Perintah:

```bash
npm test
```

Pengujian meliputi:

1. Pendaftaran ketika kelas masih tersedia.
2. Penolakan ketika kelas penuh.
3. Penolakan pendaftaran ganda.
4. Penanganan jadwal yang tidak ditemukan.
5. Retry ketika terjadi konflik transaksi.

**Bukti hasil unit test:**

![Unit test](bukti/12-unit-test.png)

#### 5. Pengujian Database Test

Database test dilakukan untuk memeriksa transaksi dan relasi secara langsung pada database.

Perintah PowerShell:

```powershell
$env:RUN_DB_TESTS="1"
npm test
```

**Bukti hasil database test:**

![Database test](bukti/13-database-test.png)

### E. Tabel Hasil Pengujian

| No. | Skenario | Hasil yang Diharapkan |
|---|---|---|
| 1 | Database aktif | MySQL berjalan |
| 2 | Backend aktif | API berjalan |
| 3 | Health check | HTTP 200 |
| 4 | Membuat jadwal | Jadwal berhasil dibuat |
| 5 | Pendaftaran pertama | Peserta berhasil terdaftar |
| 6 | Pendaftaran ganda | Ditolak HTTP 409 |
| 7 | Pembatalan peserta | Pendaftaran berhasil dihapus |
| 8 | Penghapusan jadwal | Data peserta terkait ikut terhapus |
| 9 | Kapasitas 1 dengan dua akun | Akun kedua ditolak |
| 10 | Mengubah kapasitas menjadi 0 | Perubahan ditolak |
| 11 | Mengubah kapasitas menjadi 1 | Perubahan diterima jika memenuhi aturan |
| 12 | Unit test | Pengujian berjalan sesuai skenario |
| 13 | Database test | Pengujian database berjalan sesuai skenario |

Catatan: Hasil aktual setiap pengujian diisi setelah pengujian benar-benar dilakukan.

### F. Pertanyaan Penjelasan Kode

#### 1. Dari mana input fitur ini berasal, dan di file mana input tersebut diperiksa?

Input fitur pendaftaran berasal dari HTTP request yang dikirimkan pengguna melalui endpoint API.

Identitas pengguna diperoleh dari token autentikasi JWT, sedangkan ID jadwal diperoleh dari parameter request.

Pemeriksaan autentikasi, validasi data, dan hak akses dilakukan pada bagian middleware dan handler API. Selanjutnya, proses pendaftaran diteruskan ke fungsi `daftarPeserta()` pada file service.

#### 2. Fungsi mana yang mengubah data atau state, dan kapan respons ditampilkan kepada pengguna?

Fungsi yang mengubah data adalah `daftarPeserta()`.

Fungsi ini memeriksa jadwal, memeriksa pendaftaran ganda, menghitung jumlah peserta, dan menyimpan data pendaftaran menggunakan operasi database.

Respons diberikan kepada pengguna setelah transaksi database berhasil diselesaikan.

#### 3. Apa yang terjadi jika request gagal sebelum dan sesudah penyimpanan?

Apabila request gagal sebelum penyimpanan, misalnya jadwal tidak ditemukan atau kapasitas sudah penuh, data pendaftaran tidak akan ditambahkan.

Apabila terjadi kesalahan ketika transaksi belum berhasil di-commit, database akan melakukan rollback sehingga perubahan tidak tersimpan secara permanen.

Namun, jika transaksi sudah berhasil di-commit tetapi respons gagal dikirimkan, data tetap tersimpan di database.

### G. Analisis dan Pembahasan

#### 1. Relasi Database

Relasi antara User, Jadwal, dan Peserta digunakan untuk menghubungkan data pengguna dengan jadwal yang dipilih.

#### 2. Transaksi Serializable

Serializable membantu menjaga konsistensi data ketika beberapa pengguna melakukan pendaftaran secara bersamaan.

#### 3. Validasi Pendaftaran

Validasi dilakukan untuk memastikan jadwal tersedia, pengguna belum terdaftar, dan kapasitas masih mencukupi.

#### 4. Unique Constraint dan Foreign Key

Unique constraint mencegah pendaftaran ganda, sedangkan foreign key menjaga hubungan antartabel agar tetap valid.

#### 5. Retry Transaksi

Retry digunakan untuk mengulangi transaksi ketika terjadi konflik tertentu sehingga proses dapat dicoba kembali.

#### 6. Cascade Delete

Cascade delete membantu menghapus data yang memiliki hubungan dengan data utama sehingga tidak meninggalkan data terkait yang tidak diperlukan.

#### 7. Pengujian Sistem

Pengujian dilakukan untuk memastikan seluruh proses berjalan sesuai aturan, mulai dari pendaftaran, validasi kapasitas, pembatalan, hingga pengujian transaksi database.

### H. Kesimpulan

Berdasarkan praktikum Pertemuan 06, dapat disimpulkan bahwa relasi database dan transaksi memiliki peran penting dalam menjaga konsistensi data pada proses pendaftaran peserta.

Penerapan transaksi Serializable membantu menjaga konsistensi ketika beberapa pengguna melakukan pendaftaran secara bersamaan.

Selain itu, penggunaan unique constraint, foreign key, retry, dan cascade delete membantu menjaga integritas data serta mencegah terjadinya kesalahan dalam pengelolaan database.

Melalui praktikum ini, mahasiswa dapat memahami penerapan relasi antartabel, transaksi database, validasi kapasitas, dan pengujian sistem backend secara lebih terstruktur.
