# Basis Data Relasional dan SQL dengan SQLite

## Pendahuluan

Pada Bab 11, kita belajar menyimpan data ke file — teks, JSON, dan CSV. Pendekatan itu sudah cukup untuk program kecil. Tetapi bayangkan sebuah aplikasi catatan yang dipakai ratusan orang, atau sistem nilai sekolah dengan ribuan siswa, banyak mata pelajaran, dan banyak semester. Jika datanya disimpan di satu file JSON, kita akan menghadapi beberapa masalah:

- **Sulit mencari data dengan cepat** — harus memuat seluruh file ke memori lalu memfilter dengan loop.
- **Berisiko tidak konsisten** — jika dua proses menulis bersamaan, data bisa saling menimpa.
- **Sulit merepresentasikan hubungan** — misalnya "satu siswa memiliki banyak nilai", atau "satu penulis memiliki banyak artikel".
- **Boros memori** — data yang sama ditulis berulang kali (duplikasi).

Solusi yang digunakan industri adalah **basis data (database)**, khususnya **basis data relasional (Relational Database)**. Bab ini memperkenalkan konsep basis data relasional, bahasa **SQL** untuk berinteraksi dengannya, dan **SQLite** — jenis basis data paling sederhana yang langsung tersedia di dalam Python tanpa perlu instalasi server.

## Mengapa SQLite?

Ada banyak sistem manajemen basis data (DBMS): MySQL, PostgreSQL, Microsoft SQL Server, Oracle, dan lainnya. Sebagian besar bersifat **client-server** — kita harus menginstal dan menjalankan sebuah _server_ database, lalu program kita berbicara dengan server itu melalui jaringan. Konfigurasinya cukup rumit, terutama untuk pemula dan untuk lab dengan sistem operasi campuran (Windows, Linux, macOS).

**SQLite** berbeda. Ia bersifat **serverless** (tanpa server) dan **self-contained** (berdiri sendiri). Seluruh basis data disimpan dalam **satu file** biasa di disk. Tidak ada server yang harus dijalankan, tidak ada konfigurasi jaringan, tidak perlu login. Karena itulah SQLite dipakai di hampir semua perangkat modern — browser, aplikasi mobile, sistem operasi — dan sangat cocok untuk belajar.

Yang paling penting: **modul `sqlite3` sudah menjadi bagian dari standard library Python**. Artinya, begitu Python terpasang, kita langsung bisa membuat dan mengakses basis data SQLite. Tidak perlu `pip install` apa-apa. Modul ini bekerja identik di Windows, Linux, dan macOS.

> **Catatan:** Konsep SQL yang kita pelajari di sini berlaku universal. Jika nanti kamu pindah ke MySQL atau PostgreSQL, 90% sintaksnya tetap sama. SQLite adalah pintu masuk yang ideal.

## Alat Bantu: DB Browser for SQLite

Untuk belajar, sangat membantu jika kita bisa **melihat** isi basis data secara visual — bukan hanya lewat teks. Alat GUI yang direkomendasikan adalah **DB Browser for SQLite** (singkat: DB4S).

- **Situs resmi:** [https://sqlitebrowser.org](https://sqlitebrowser.org)
- **Gratis dan open source**, tersedia untuk Windows, Linux, dan macOS.
- Dengan DB4S kita bisa membuat tabel, mengisi data, menjalankan query SQL, dan melihat hasilnya dalam bentuk tabel yang rapi — tanpa menulis kode Python sama sekali.

Selama praktik, kita disarankan memakai dua hal bersamaan:

1. **Python `sqlite3`** — untuk menulis program yang memanipulasi data.
2. **DB Browser for SQLite** — untuk memeriksa file `.db` yang dihasilkan program kita secara visual.

Saat file `.db` sedang dibuka oleh program Python yang sedang berjalan, tutup dulu (atau "Write Changes"/"Revert Changes") di DB Browser agar tidak terjadi konflik kunci file.

## Konsep Basis Data Relasional

### Tabel, Baris, dan Kolom

Basis data relasional menyimpan data dalam **tabel**, mirip seperti spreadsheet. Contoh tabel `siswa`:

| id  | nama | kelas  | jurusan |
| --- | ---- | ------ | ------- |
| 1   | Budi | 10 TKJ | TKJ     |
| 2   | Siti | 10 RPL | RPL     |
| 3   | Andi | 10 TKJ | TKJ     |

- **Tabel** (table) — satu "lembar", misalnya `siswa`.
- **Kolom** (column / field) — satu kategori data, misalnya `nama`, `kelas`.
- **Baris** (row / record) — satu entri data utuh, misalnya data Budi.

### Primary Key

Setiap tabel sebaiknya memiliki **primary key** — kolom yang nilainya **unik** untuk setiap baris dan bisa dipakai sebagai pembeda. Pada contoh di atas, `id` adalah primary key. Tidak boleh ada dua siswa dengan `id` yang sama.

### Relasi dan Foreign Key

Kekuatan utama basis data relasional adalah kemampuan menghubungkan tabel satu sama lewat **foreign key**. Contoh skema sederhana untuk sebuah blog:

```text
Tabel users              Tabel posts
─────────────            ───────────────────────────
id    (PK)               id          (PK)
nama                      judul
email                     isi
                          user_id    (FK -> users.id)
```

Kolom `user_id` di tabel `posts` adalah **foreign key** yang menunjuk ke `id` di tabel `users`. Artinya: setiap artikel ditulis oleh tepat satu pengguna, dan satu pengguna bisa menulis banyak artikel. Ini disebut hubungan **one-to-many** (satu-ke-banyak).

Dengan struktur begini, kita **tidak perlu menyimpan nama penulis di setiap artikel** (yang akan menduplikasi data). Cukup simpan `user_id`, dan saat menampilkan, kita "gabungkan" kedua tabel dengan perintah `JOIN` (akan dibahas kemudian).

## Membuat Basis Data Pertama dari Python

Kita mulai dengan contoh sederhana: membuat basis data dan sebuah tabel `siswa`.

```python
import sqlite3

# Membuka (atau membuat) file basis data
conn = sqlite3.connect("sekolah.db")

# Membuat cursor untuk menjalankan perintah SQL
cur = conn.cursor()

# Menjalankan perintah SQL membuat tabel
cur.execute("""
    CREATE TABLE IF NOT EXISTS siswa (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        nama TEXT NOT NULL,
        kelas TEXT NOT NULL,
        jurusan TEXT NOT NULL
    )
""")

# Simpan perubahan dan tutup koneksi
conn.commit()
conn.close()

print("Basis data sekolah.db dan tabel siswa berhasil dibuat.")
```

**Penjelasan:**

- `sqlite3.connect("sekolah.db")` — membuka file `sekolah.db`. Jika file belum ada, Python membuatnya otomatis. Jika kita panggil `connect(":memory:")`, basis data dibuat di RAM saja (hilang saat program selesai — berguna untuk pengujian).
- `cursor()` — objek yang dipakai untuk **menjalankan** perintah SQL.
- `cur.execute("...")` — menjalankan satu perintah SQL. Perhatikan bahwa perintah SQL ditulis sebagai string (bisa beberapa baris dengan triple-quote `"""`).
- `conn.commit()` — **menyimpan** perubahan secara permanen. Tanpa `commit`, perubahan tidak benar-benar ditulis ke file.
- `conn.close()` — menutup koneksi. Selalu tutup setelah selesai, seperti menutup file.

> Konsep `IF NOT EXISTS` mencegah error jika tabel sudah ada. Ini praktik yang baik saat membuat tabel.

Setelah menjalankan kode di atas, kamu akan melihat file `sekolah.db` muncul di folder yang sama. Coba buka file itu dengan **DB Browser for SQLite** — kamu akan melihat tabel `siswa` dengan strukturnya, meskipun masih kosong.

## Bahasa SQL — Operasi Dasar (CRUD)

**CRUD** adalah singkatan dari **C**reate, **R**ead, **U**pdate, **D**elete — empat operasi dasar pada data. Kita akan membahas masing-masing.

### 1. Create — INSERT (Menambah Data)

```python
import sqlite3

conn = sqlite3.connect("sekolah.db")
cur = conn.cursor()

# Menambah satu baris
cur.execute("""
    INSERT INTO siswa (nama, kelas, jurusan)
    VALUES (?, ?, ?)
""", ("Budi", "10 TKJ", "TKJ"))

conn.commit()
conn.close()
print("Data siswa ditambahkan.")
```

**Penjelasan penting tentang `?`:**

Tanda `?` adalah **placeholder**. Nilai sebenarnya (`"Budi"`, `"10 TKJ"`, `"TKJ"`) diberikan sebagai tuple di parameter kedua `execute()`. Ini disebut **parameterized query** dan adalah satu-satunya cara yang benar dan aman untuk memasukkan data dinamis ke SQL.

> **JANGAN PERNAH** menyusun SQL dengan f-string atau `+` seperti `f"INSERT ... VALUES ('{nama}')"` ketika data berasal dari pengguna. Ini rentan terhadap serangan **SQL Injection** yang bisa menghancurkan basis data. Topik keamanan ini berkaitan dengan Bab 17. Selalu pakai placeholder `?`.

Untuk menambah banyak data sekaligus, gunakan `executemany()`:

```python
data_siswa = [
    ("Siti", "10 RPL", "RPL"),
    ("Andi", "10 TKJ", "TKJ"),
    ("Dewi", "10 MM", "MM"),
    ("Eko", "10 RPL", "RPL"),
]

cur.executemany("""
    INSERT INTO siswa (nama, kelas, jurusan)
    VALUES (?, ?, ?)
""", data_siswa)
conn.commit()
```

### 2. Read — SELECT (Membaca Data)

Mengambil seluruh data:

```python
import sqlite3

conn = sqlite3.connect("sekolah.db")
cur = conn.cursor()

cur.execute("SELECT * FROM siswa")
semua_baris = cur.fetchall()

for baris in semua_baris:
    print(baris)

conn.close()
```

**Output:**

```text
(1, 'Budi', '10 TKJ', 'TKJ')
(2, 'Siti', '10 RPL', 'RPL')
(3, 'Andi', '10 TKJ', 'TKJ')
(4, 'Dewi', '10 MM', 'MM')
(5, 'Eko', '10 RPL', 'RPL')
```

**Penjelasan:**

- `SELECT *` artinya "pilih semua kolom". `*` adalah wildcard.
- `fetchall()` mengembalikan list berisi semua baris hasil. Tiap baris berupa **tuple**.
- `fetchone()` mengembalikan satu baris saja (baris pertama).
- Jika tidak ada data, `fetchall()` mengembalikan list kosong `[]`.

#### Memilih Kolom Tertentu

```python
cur.execute("SELECT nama, jurusan FROM siswa")
for baris in cur.fetchall():
    print(baris)
```

**Output:**

```text
('Budi', 'TKJ')
('Siti', 'RPL')
...
```

#### Filter dengan WHERE

```python
jurusan_dicari = "TKJ"
cur.execute("SELECT nama, kelas FROM siswa WHERE jurusan = ?", (jurusan_dicari,))
print(f"Siswa jurusan {jurusan_dicari}:")
for baris in cur.fetchall():
    print(" ", baris)
```

**Output:**

```text
Siswa jurusan TKJ:
  ('Budi', '10 TKJ')
  ('Andi', '10 TKJ')
```

#### Urutkan dan Batasi Hasil

```sql
-- Urutkan berdasarkan nama (A-Z)
SELECT * FROM siswa ORDER BY nama ASC;

-- Urutkan dari Z-A
SELECT * FROM siswa ORDER BY nama DESC;

-- Ambil 3 siswa pertama berdasarkan id
SELECT * FROM siswa ORDER BY id ASC LIMIT 3;
```

Operator yang umum dipakai dalam `WHERE`:

| Operator             | Arti               | Contoh                                    |
| -------------------- | ------------------ | ----------------------------------------- |
| `=`                  | Sama dengan        | `WHERE jurusan = 'RPL'`                   |
| `<>` atau `!=`       | Tidak sama dengan  | `WHERE kelas <> '10 TKJ'`                 |
| `>`, `<`, `>=`, `<=` | Perbandingan       | `WHERE id > 2`                            |
| `AND`                | Dan (kedua syarat) | `WHERE jurusan='RPL' AND kelas='10 RPL'`  |
| `OR`                 | Atau               | `WHERE jurusan='RPL' OR jurusan='TKJ'`    |
| `IN`                 | Anggota daftar     | `WHERE jurusan IN ('RPL','TKJ')`          |
| `LIKE`               | Cari pola teks     | `WHERE nama LIKE 'A%'` (nama diawali 'A') |

### 3. Update — UPDATE (Mengubah Data)

```python
conn = sqlite3.connect("sekolah.db")
cur = conn.cursor()

# Budi pindah kelas
cur.execute("""
    UPDATE siswa
    SET kelas = ?
    WHERE nama = ?
""", ("11 TKJ", "Budi"))

conn.commit()
conn.close()
print("Data Budi diperbarui.")
```

> **Peringatan:** Selalu sertakan klausa `WHERE` pada `UPDATE`. Tanpa `WHERE`, **semua baris** akan diubah! Kebiasaan baik: cek dulu dengan `SELECT ... WHERE ...`, pastikan hanya baris yang benar yang terpilih, baru jalankan `UPDATE` dengan `WHERE` yang sama.

### 4. Delete — DELETE (Menghapus Data)

```python
cur.execute("DELETE FROM siswa WHERE nama = ?", ("Eko",))
conn.commit()
```

Sama seperti `UPDATE`, **selalu pakai `WHERE`** pada `DELETE`. Tanpa `WHERE`, seluruh isi tabel akan terhapus.

## Menggabungkan Tabel dengan JOIN

Inilah kekuatan sejati basis data relasional. Misalkan kita punya dua tabel:

```python
import sqlite3

conn = sqlite3.connect("sekolah.db")
cur = conn.cursor()

cur.execute("""
    CREATE TABLE IF NOT EXISTS mapel (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        nama TEXT NOT NULL
    )
""")

cur.execute("""
    CREATE TABLE IF NOT EXISTS nilai (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        siswa_id INTEGER NOT NULL,
        mapel_id INTEGER NOT NULL,
        skor INTEGER NOT NULL,
        FOREIGN KEY (siswa_id) REFERENCES siswa(id),
        FOREIGN KEY (mapel_id) REFERENCES mapel(id)
    )
""")

# Isi beberapa mapel
cur.executemany("INSERT INTO mapel (nama) VALUES (?)",
                [("Matematika",), ("Bahasa Inggris",), ("Pemrograman",)])

# Isi beberapa nilai (siswa_id, mapel_id, skor)
cur.executemany(
    "INSERT INTO nilai (siswa_id, mapel_id, skor) VALUES (?, ?, ?)",
    [(1, 1, 85), (1, 3, 90), (2, 1, 78), (2, 2, 92), (3, 3, 88)]
)

conn.commit()
```

Sekarang kita ingin menampilkan **nama siswa, nama mapel, dan skor** — data yang tersebar di tiga tabel. Kita gabungkan dengan `JOIN`:

```python
cur.execute("""
    SELECT siswa.nama, mapel.nama, nilai.skor
    FROM nilai
    JOIN siswa ON nilai.siswa_id = siswa.id
    JOIN mapel ON nilai.mapel_id = mapel.id
    ORDER BY siswa.nama, mapel.nama
""")

print(f"{'Siswa':12} {'Mapel':18} {'Skor'}")
print("-" * 40)
for baris in cur.fetchall():
    print(f"{baris[0]:12} {baris[1]:18} {baris[2]}")

conn.close()
```

**Output:**

```text
Siswa        Mapel             Skor
----------------------------------------
Andi         Pemrograman       88
Budi         Matematika        85
Budi         Pemrograman       90
Siti         Bahasa Inggris    92
Siti         Matematika        78
```

**Penjelasan:**

- `FROM nilai` — kita mulai dari tabel `nilai` sebagai tabel utama.
- `JOIN siswa ON nilai.siswa_id = siswa.id` — gabungkan dengan tabel `siswa` dengan syarat `siswa_id` cocok dengan `id`.
- `JOIN mapel ON ...` — gabungkan lagi dengan tabel `mapel`.
- Karena kolom `nama` ada di dua tabel, kita tulis `siswa.nama` dan `mapel.nama` agar tidak ambigu.

Bayangkan melakukan hal yang sama dengan file JSON — kita harus menulis loop bersarang dan mencocokkan id secara manual. SQL menyelesaikannya dalam satu perintah.

## Agregat dan GROUP BY

SQL punya fungsi bawaan untuk merangkum data:

| Fungsi                      | Arti                      |
| --------------------------- | ------------------------- |
| `COUNT(*)`                  | Menghitung jumlah baris   |
| `SUM(kolom)`                | Menjumlahkan nilai        |
| `AVG(kolom)`                | Rata-rata                 |
| `MIN(kolom)` / `MAX(kolom)` | Nilai terkecil / terbesar |

Contoh — jumlah siswa per jurusan:

```python
cur.execute("""
    SELECT jurusan, COUNT(*) as jumlah
    FROM siswa
    GROUP BY jurusan
    ORDER BY jumlah DESC
""")
for baris in cur.fetchall():
    print(f"{baris[0]:8} : {baris[1]} siswa")
```

**Output:**

```text
TKJ      : 2 siswa
RPL      : 2 siswa
MM       : 1 siswa
```

Contoh — rata-rata skor tiap siswa:

```python
cur.execute("""
    SELECT siswa.nama, AVG(nilai.skor) as rata
    FROM nilai
    JOIN siswa ON nilai.siswa_id = siswa.id
    GROUP BY siswa.id
""")
for baris in cur.fetchall():
    print(f"{baris[0]:8} : rata-rata {baris[1]:.1f}")
```

## Menggunakan Row Factory (Akses Berdasarkan Nama Kolom)

Secara default, baris hasil query berupa tuple yang diakses lewat indeks angka (`baris[0]`, `baris[1]`). Ini kurang terbaca. Kita bisa mengaturnya supaya baris bisa diakses **berdasarkan nama kolom**, seperti dictionary:

```python
conn = sqlite3.connect("sekolah.db")
conn.row_factory = sqlite3.Row
cur = conn.cursor()

cur.execute("SELECT * FROM siswa WHERE nama = ?", ("Budi",))
baris = cur.fetchone()

if baris:
    print(baris["nama"], "—", baris["kelas"], "—", baris["jurusan"])

conn.close()
```

Menggunakan `baris["nama"]` jauh lebih jelas daripada `baris[1]`, terutama saat tabel memiliki banyak kolom.

## Context Manager untuk Koneksi

Sama seperti membuka file, membuka basis data sebaiknya memakai `with` agar koneksi selalu ditutup meskipun terjadi error:

```python
import sqlite3

with sqlite3.connect("sekolah.db") as conn:
    cur = conn.cursor()
    cur.execute("SELECT COUNT(*) FROM siswa")
    jumlah = cur.fetchone()[0]
    print(f"Total siswa: {jumlah}")
# conn otomatis ditutup di sini
```

> Catatan: blok `with` pada koneksi sqlite3 otomatis melakukan `commit` jika tidak ada error, dan `rollback` jika ada exception. Praktik yang aman dan ringkas.

## Studi Kasus: Manajer Kontak Sederhana

Mari kita gabungkan semua konsep menjadi sebuah program CLI manajer kontak yang menyimpan data ke SQLite. Program ini sengaja dibuat mirip dengan Manajer Tugas di Bab 11 (yang memakai JSON) — agar kamu bisa membandingkan sendiri perbedaannya.

```python
import sqlite3
from pathlib import Path

DB_FILE = "kontak.db"

def init_db():
    """Membuat tabel jika belum ada."""
    with sqlite3.connect(DB_FILE) as conn:
        conn.execute("""
            CREATE TABLE IF NOT EXISTS kontak (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                nama TEXT NOT NULL,
                telepon TEXT NOT NULL,
                kategori TEXT
            )
        """)

def tambah_kontak(nama, telepon, kategori):
    with sqlite3.connect(DB_FILE) as conn:
        conn.execute(
            "INSERT INTO kontak (nama, telepon, kategori) VALUES (?, ?, ?)",
            (nama, telepon, kategori)
        )
    print(f"Kontak '{nama}' ditambahkan.")

def lihat_semua():
    with sqlite3.connect(DB_FILE) as conn:
        hasil = conn.execute(
            "SELECT id, nama, telepon, kategori FROM kontak ORDER BY nama"
        ).fetchall()
    if not hasil:
        print("Belum ada kontak.")
        return
    print(f"\n{'ID':4} {'Nama':15} {'Telepon':15} {'Kategori'}")
    print("-" * 50)
    for b in hasil:
        print(f"{b[0]:<4} {b[1]:15} {b[2]:15} {b[3] or ''}")

def cari_kontak(keyword):
    pola = f"%{keyword}%"
    with sqlite3.connect(DB_FILE) as conn:
        hasil = conn.execute(
            "SELECT nama, telepon FROM kontak WHERE nama LIKE ? OR kategori LIKE ?",
            (pola, pola)
        ).fetchall()
    if not hasil:
        print("Tidak ditemukan.")
        return
    for b in hasil:
        print(f"  {b[0]:15} {b[1]}")

def hapus_kontak(id_kontak):
    with sqlite3.connect(DB_FILE) as conn:
        cur = conn.execute("DELETE FROM kontak WHERE id = ?", (id_kontak,))
        if cur.rowcount == 0:
            print(f"Tidak ada kontak dengan id {id_kontak}.")
        else:
            print(f"Kontak id {id_kontak} dihapus.")

def main():
    init_db()
    while True:
        print("\n=== MANAJER KONTAK ===")
        print("1. Lihat semua kontak")
        print("2. Tambah kontak")
        print("3. Cari kontak")
        print("4. Hapus kontak")
        print("5. Keluar")
        pilihan = input("Pilih menu (1-5): ")

        if pilihan == "1":
            lihat_semua()
        elif pilihan == "2":
            nama = input("Nama   : ")
            telp = input("Telepon: ")
            kat  = input("Kategori (opsional): ")
            tambah_kontak(nama, telp, kat if kat else None)
        elif pilihan == "3":
            kw = input("Kata kunci: ")
            cari_kontak(kw)
        elif pilihan == "4":
            lihat_semua()
            try:
                idk = int(input("ID kontak yang dihapus: "))
                hapus_kontak(idk)
            except ValueError:
                print("ID harus berupa angka.")
        elif pilihan == "5":
            print("Sampai jumpa!")
            break
        else:
            print("Pilihan tidak valid.")

if __name__ == "__main__":
    main()
```

**Contoh interaksi:**

```text
=== MANAJER KONTAK ===
Pilih menu (1-5): 2
Nama   : Pak Bambang
Telepon: 08123456789
Kategori (opsional): Guru
Kontak 'Pak Bambang' ditambahkan.

Pilih menu (1-5): 1

ID  Nama            Telepon         Kategori
--------------------------------------------------
1   Pak Bambang     08123456789     Guru

Pilih menu (1-5): 3
Kata kunci: bambang
  Pak Bambang      08123456789
```

Bandingkan dengan versi JSON di Bab 11: di sini kita tidak perlu memuat seluruh data ke memori, pencarian dilakukan oleh mesin SQLite yang cepat, dan struktur tabel memaksa data selalu konsisten (misalnya kolom telepon selalu ada).

## Merancang Skema yang Baik

Beberapa prinsip dasar saat merancang basis data:

1. **Satu fakta disimpan di satu tempat** — jangan mengulang nama jurusan di setiap baris siswa jika bisa dibuat tabel `jurusan` terpisah. Prinsip ini disebut **normalisasi**.
2. **Gunakan primary key** untuk setiap tabel.
3. **Gunakan foreign key** untuk menghubungkan tabel, bukan menduplikasi data.
4. **Pilih tipe data yang tepat** — `TEXT` untuk teks, `INTEGER` untuk bilangan bulat, `REAL` untuk pecahan.
5. **Tambahkan constraint** seperti `NOT NULL` (kolom wajib diisi) atau `UNIQUE` (nilai tidak boleh ganda) untuk menjaga kualitas data.

## Kesimpulan

Dalam bab ini kita telah mempelajari:

1. **Konsep basis data relasional** — tabel, baris, kolom, primary key, foreign key, dan relasi one-to-many.
2. **SQLite** — basis data serverless yang sudah ada di dalam Python lewat modul `sqlite3`, bekerja sama di semua sistem operasi.
3. **Alat bantu DB Browser for SQLite** untuk memeriksa data secara visual.
4. **Operasi CRUD dengan SQL** — `INSERT`, `SELECT` (dengan `WHERE`, `ORDER BY`, `LIMIT`), `UPDATE`, dan `DELETE`.
5. **`JOIN`** untuk menggabungkan banyak tabel, serta **fungsi agregat** (`COUNT`, `AVG`) dengan `GROUP BY`.
6. **Parameterized query** (`?`) — cara aman memasukkan data dinamis dan mencegah SQL injection.

Kemampuan basis data ini melengkapi keterampilan file I/O dari Bab 11 dan menjadi fondasi penting untuk hampir semua aplikasi nyata. Di bab berikutnya, kita akan menggabungkan basis data ini dengan web backend (Flask dari Bab 18) untuk membangun sebuah aplikasi web lengkap.

## Latihan

1. Buat basis data `perpustakaan.db` dengan tabel `buku` (id, judul, penulis, tahun, status). Isi dengan minimal 5 buku, lalu tampilkan semua buku yang berstatus "tersedia".
2. Tambahkan tabel `peminjam` dan `pinjam` (dengan foreign key ke `buku` dan `peminjam`). Buat query `JOIN` yang menampilkan siapa meminjam buku apa.
3. Modifikasi Manajer Kontak di atas agar bisa **mengubah** data kontak (operasi Update yang belum ada di menu).
4. Buat query yang menampilkan jumlah kontak per kategori, diurutkan dari yang terbanyak (gunakan `GROUP BY` dan `COUNT`).
5. Eksperimen dengan SQL injection: tulis program yang **tidak** aman (memakai f-string) lalu tunjukkan bagaimana input seperti `' OR '1'='1` bisa membocorkan seluruh data. Lalu perbaiki dengan placeholder `?`.
