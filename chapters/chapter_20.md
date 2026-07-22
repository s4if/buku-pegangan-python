# Proyek Akhir: Aplikasi Web Catatan dengan Flask dan SQLite

## Selamat!

Kamu sudah menempuh perjalanan panjang — dari berpikir komputasional, variabel, perulangan, fungsi, struktur data, file I/O, error handling, OOP, hingga basis data dan web backend. Sekarang saatnya menggabungkan semuanya dalam satu proyek nyata.

Proyek akhir ini adalah **Catatan Web** — sebuah aplikasi web untuk mencatat dan mengelola catatan pribadi. Aplikasi ini memiliki:

1. **Antarmuka berbasis browser** yang bisa diakses lewat Flask (Bab 18).
2. **Penyimpanan permanen** menggunakan SQLite (Bab 19).
3. **Operasi CRUD lengkap** — membuat, membaca, mengubah, dan menghapus catatan.
4. **Validasi form** dan pesan umpan balik (flash messages).
5. **Struktur kode yang rapi** dengan kelas pembantu basis data (OOP dari Bab 16).

> **Mengapa proyek ini?** Membangun aplikasi CRUD (Create-Read-Update-Delete) adalah keterampilan paling fundamental dalam pengembangan web. Hampir semua aplikasi nyata — blog, toko online, sistem inventaris, media sosial — pada dasarnya adalah aplikasi CRUD. Dengan menyelesaikan proyek ini, kamu memahami pola yang digunakan industri.

## Arsitektur Proyek

```text
catatan_web/
├── app.py              # Aplikasi Flask + kelas Database
├── catatan.db          # File basis data SQLite (dibuat otomatis)
├── requirements.txt    # Daftar library
├── static/
│   └── style.css       # Styling halaman
└── templates/
    ├── base.html       # Template induk (layout)
    ├── index.html      # Halaman daftar catatan
    └── form.html       # Form tambah/edit catatan
```

Kita akan membangunnya langkah demi langkah.

## Langkah 1: Persiapan Proyek

Buat folder proyek dan virtual environment:

```bash
mkdir catatan_web
cd catatan_web

# Buat virtual environment
python -m venv venv

# Aktifkan (Linux/macOS)
source venv/bin/activate
# Aktifkan (Windows)
# venv\Scripts\activate

# Pasang Flask
pip install flask
```

Buat file `requirements.txt`:

```text
flask
```

## Langkah 2: Skema Basis Data

Kita butuh satu tabel `catatan` untuk menyimpan catatan. Setiap catatan memiliki judul, isi, dan tanggal pembuatan. Kita bungkus logika basis data dalam sebuah kelas `Database` (memanfaatkan OOP dari Bab 16) agar rapi dan mudah digunakan ulang.

Inilah inti dari `app.py` — bagian kelas basis data:

```python
import sqlite3
from datetime import datetime
from pathlib import Path

class Database:
    """Membungkus semua operasi basis data catatan."""

    def __init__(self, db_file="catatan.db"):
        self.db_file = db_file
        self._init_db()

    def _connect(self):
        conn = sqlite3.connect(self.db_file)
        conn.row_factory = sqlite3.Row  # akses baris berdasarkan nama kolom
        return conn

    def _init_db(self):
        """Membuat tabel jika belum ada."""
        with self._connect() as conn:
            conn.execute("""
                CREATE TABLE IF NOT EXISTS catatan (
                    id INTEGER PRIMARY KEY AUTOINCREMENT,
                    judul TEXT NOT NULL,
                    isi TEXT NOT NULL,
                    dibuat TEXT NOT NULL
                )
            """)

    def semua_catatan(self):
        """Mengembalikan semua catatan, terbaru di atas."""
        with self._connect() as conn:
            return conn.execute(
                "SELECT * FROM catatan ORDER BY id DESC"
            ).fetchall()

    def satu_catatan(self, id_catatan):
        """Mengembalikan satu catatan berdasarkan id, atau None."""
        with self._connect() as conn:
            return conn.execute(
                "SELECT * FROM catatan WHERE id = ?", (id_catatan,)
            ).fetchone()

    def tambah(self, judul, isi):
        """Menambah catatan baru."""
        with self._connect() as conn:
            conn.execute(
                "INSERT INTO catatan (judul, isi, dibuat) VALUES (?, ?, ?)",
                (judul, isi, datetime.now().strftime("%Y-%m-%d %H:%M"))
            )

    def ubah(self, id_catatan, judul, isi):
        """Mengubah catatan yang sudah ada."""
        with self._connect() as conn:
            conn.execute(
                "UPDATE catatan SET judul = ?, isi = ? WHERE id = ?",
                (judul, isi, id_catatan)
            )

    def hapus(self, id_catatan):
        """Menghapus catatan berdasarkan id."""
        with self._connect() as conn:
            conn.execute("DELETE FROM catatan WHERE id = ?", (id_catatan,))
```

**Penjelasan:**

- Kelas `Database` **membungkus** semua detail SQL sehingga bagian Flask nantinya cukup memanggil metode seperti `db.tambah(...)` tanpa menyentuh SQL langsung. Ini adalah penerapan prinsip **pemisahan tanggung jawab** (separation of concerns).
- Setiap metode membuka koneksinya sendiri lewat `with self._connect()`, sehingga koneksi selalu ditutup otomatis.
- `row_factory = sqlite3.Row` membuat hasil query bisa diakses berdasarkan nama kolom (`catatan["judul"]`), jauh lebih jelas daripada indeks angka.
- Semua query memakai placeholder `?` — aman dari SQL injection (lihat Bab 19).
- `_init_db` diawali dengan garis bawah — konvensi Python untuk menandai metode "internal" yang tidak dimaksudkan dipanggil dari luar kelas.

## Langkah 3: Template Induk (Layout)

Dengan **template inheritance** Jinja2, kita buat satu template induk yang berisi layout bersama (header, footer, CSS), lalu setiap halaman hanya mengisi bagian yang berbeda. Ini menghindari duplikasi HTML.

`templates/base.html`:

```html
<!DOCTYPE html>
<html lang="id">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>{% block judul %}Catatan Web{% endblock %}</title>
    <link
      rel="stylesheet"
      href="{{ url_for('static', filename='style.css') }}"
    />
  </head>
  <body>
    <header>
      <h1><a href="{{ url_for('index') }}">Catatan Web</a></h1>
    </header>

    <main>
      {% with pesan = get_flashed_messages(with_categories=true) %} {% if pesan
      %}
      <div class="flash-container">
        {% for kategori, isi in pesan %}
        <div class="flash flash-{{ kategori }}">{{ isi }}</div>
        {% endfor %}
      </div>
      {% endif %} {% endwith %} {% block isi %}{% endblock %}
    </main>

    <footer>
      <p>Dibuat dengan Flask &amp; SQLite</p>
    </footer>
  </body>
</html>
```

**Penjelasan:**

- `{% block judul %}` dan `{% block isi %}` adalah "lubang" yang akan diisi oleh template anak.
- `get_flashed_messages()` menampilkan pesan satu kali (flash message) — cocok untuk konfirmasi "catatan ditambahkan", dll.
- `url_for('static', filename='style.css')` menghasilkan URL menuju berkas statis di folder `static/`.

## Langkah 4: Styling Dasar

`static/style.css`:

```css
* {
  box-sizing: border-box;
}
body {
  font-family: sans-serif;
  max-width: 800px;
  margin: 0 auto;
  padding: 20px;
  background: #f5f5f5;
  color: #222;
}
header h1 a {
  color: #2c3e50;
  text-decoration: none;
}
.catatan {
  background: white;
  border: 1px solid #ddd;
  border-radius: 6px;
  padding: 15px;
  margin-bottom: 12px;
}
.catatan h3 {
  margin-top: 0;
}
.catatan .meta {
  color: #888;
  font-size: 0.85em;
}
.aksi a,
.aksi button {
  font-size: 0.85em;
  margin-right: 8px;
}
form label {
  display: block;
  margin-top: 10px;
  font-weight: bold;
}
form input,
form textarea {
  width: 100%;
  padding: 8px;
  margin-top: 4px;
  border: 1px solid #ccc;
  border-radius: 4px;
}
form textarea {
  min-height: 150px;
}
button,
.btn {
  background: #2c3e50;
  color: white;
  border: none;
  padding: 8px 16px;
  border-radius: 4px;
  cursor: pointer;
  text-decoration: none;
  display: inline-block;
}
button:hover,
.btn:hover {
  background: #1a252f;
}
.btn-danger {
  background: #c0392b;
}
.btn-danger:hover {
  background: #922b21;
}
.flash {
  padding: 10px 15px;
  border-radius: 4px;
  margin-bottom: 12px;
}
.flash-success {
  background: #d4edda;
  color: #155724;
}
.flash-error {
  background: #f8d7da;
  color: #721c24;
}
.kosong {
  color: #888;
  font-style: italic;
  text-align: center;
  padding: 30px;
}
```

Kamu bebas memodifikasi CSS ini. Tujuannya hanya agar aplikasi terlihat rapi, bukan menjadi desainer web.

## Langkah 5: Halaman Daftar Catatan (Read)

`templates/index.html`:

```html
{% extends "base.html" %} {% block judul %}Daftar Catatan{% endblock %} {% block
isi %}
<a href="{{ url_for('form_tambah') }}" class="btn">+ Tambah Catatan</a>

{% if catatan_list %} {% for c in catatan_list %}
<div class="catatan">
  <h3>{{ c.judul }}</h3>
  <div class="meta">Dibuat: {{ c.dibuat }}</div>
  <p>{{ c.isi }}</p>
  <div class="aksi">
    <a href="{{ url_for('form_ubah', id_catatan=c.id) }}">Ubah</a>
    <form
      action="{{ url_for('hapus', id_catatan=c.id) }}"
      method="post"
      style="display:inline;"
      onsubmit="return confirm('Hapus catatan ini?');"
    >
      <button type="submit" class="btn-danger">Hapus</button>
    </form>
  </div>
</div>
{% endfor %} {% else %}
<p class="kosong">Belum ada catatan. Buat catatan pertamamu!</p>
{% endif %} {% endblock %}
```

**Penjelasan:**

- `{% extends "base.html" %}` — mewarisi layout dari template induk.
- `{% for c in catatan_list %}` — mengulang setiap catatan. Variabel `catatan_list` dikirim dari Flask.
- Tombol hapus memakai form `POST` (bukan link `GET`) — ini aturan penting: **operasi yang mengubah data selalu lewat POST**, bukan GET.
- `onsubmit="return confirm(...)"` menampilkan dialog konfirmasi sebelum menghapus.

## Langkah 6: Form Tambah dan Ubah (Create & Update)

Satu template `form.html` dipakai untuk kedua operasi karena mirip:

`templates/form.html`:

```html
{% extends "base.html" %} {% block judul %}{{ judul_halaman }}{% endblock %} {%
block isi %}
<h2>{{ judul_halaman }}</h2>

<form method="post">
  <label for="judul">Judul</label>
  <input
    type="text"
    id="judul"
    name="judul"
    value="{{ catatan.judul if catatan else '' }}"
    required
  />

  <label for="isi">Isi Catatan</label>
  <textarea id="isi" name="isi" required>
{{ catatan.isi if catatan else '' }}</textarea>

  <div style="margin-top: 15px;">
    <button type="submit">Simpan</button>
    <a href="{{ url_for('index') }}" class="btn">Batal</a>
  </div>
</form>
{% endblock %}
```

**Penjelasan:**

- `value="{{ catatan.judul if catatan else '' }}"` — saat mengubah, form diisi dengan data catatan yang ada. Saat menambah, dikosongkan.
- Template ini dipakai ulang untuk dua rute berbeda — contoh manfaat template inheritance.

## Langkah 7: Merangkai Semua di Flask

Sekarang kita tambahkan bagian Flask ke `app.py` (letakkan setelah kelas `Database`):

```python
import os
from flask import Flask, render_template, request, redirect, url_for, flash

app = Flask(__name__)
app.secret_key = os.environ.get("SECRET_KEY", "kunci-dev-saat-belajar")  # lihat Bab 17
db = Database("catatan.db")

@app.route("/")
def index():
    """Read — menampilkan semua catatan."""
    return render_template("index.html", catatan_list=db.semua_catatan())

@app.route("/tambah", methods=["GET", "POST"])
def form_tambah():
    """Create — menambah catatan baru."""
    if request.method == "POST":
        judul = request.form.get("judul", "").strip()
        isi = request.form.get("isi", "").strip()

        if not judul or not isi:
            flash("Judul dan isi tidak boleh kosong.", "error")
            return redirect(url_for("form_tambah"))

        db.tambah(judul, isi)
        flash("Catatan berhasil ditambahkan.", "success")
        return redirect(url_for("index"))

    return render_template("form.html", judul_halaman="Tambah Catatan", catatan=None)

@app.route("/ubah/<int:id_catatan>", methods=["GET", "POST"])
def form_ubah(id_catatan):
    """Update — mengubah catatan yang sudah ada."""
    catatan = db.satu_catatan(id_catatan)
    if not catatan:
        flash("Catatan tidak ditemukan.", "error")
        return redirect(url_for("index"))

    if request.method == "POST":
        judul = request.form.get("judul", "").strip()
        isi = request.form.get("isi", "").strip()

        if not judul or not isi:
            flash("Judul dan isi tidak boleh kosong.", "error")
            return redirect(url_for("form_ubah", id_catatan=id_catatan))

        db.ubah(id_catatan, judul, isi)
        flash("Catatan berhasil diubah.", "success")
        return redirect(url_for("index"))

    return render_template("form.html", judul_halaman="Ubah Catatan", catatan=catatan)

@app.route("/hapus/<int:id_catatan>", methods=["POST"])
def hapus(id_catatan):
    """Delete — menghapus catatan."""
    db.hapus(id_catatan)
    flash("Catatan dihapus.", "success")
    return redirect(url_for("index"))

if __name__ == "__main__":
    app.run(debug=True)
```

**Penjelasan penting:**

### Pola POST/Redirect/GET

Perhatikan bahwa setelah operasi POST (tambah/ubah/hapus), kita selalu **mengalihkan** ke halaman daftar dengan `redirect(url_for("index"))`. Ini disebut pola **POST/Redirect/GET**. Tujuannya: jika pengguna menekan tombol "Refresh" di browser, operasi tidak akan diulang (yang bisa menyebabkan catatan ganda). Jangan pernah mengembalikan halaman akhir langsung dari POST tanpa redirect.

### Validasi Form

Sebelum menyimpan, kita periksa apakah `judul` dan `isi` tidak kosong. Jika kosong, kita kirim pesan error lewat `flash()` dan kembalikan ke form. Validasi sisi server seperti ini wajib — jangan andalkan validasi HTML (`required`) saja, karena pengguna bisa mem-bypassnya.

### `app.secret_key`

Diperlukan oleh Flask agar fitur `flash()` (yang memakai session) bekerja. Kode di atas membaca kunci dari **environment variable** `SECRET_KEY` (lihat Bab 17 tentang menyimpan konfigurasi dengan aman), dan baru jatuh ke nilai default `"kunci-dev-saat-belajar"` jika variabel itu belum diatur — berguna saat belajar. Di proyek nyata, **jangan** hardcode kunci di dalam kode: setel `SECRET_KEY` di lingkungan deployment dengan nilai acak yang panjang.

### `<int:id_catatan>` di URL

Penulisan `@app.route("/ubah/<int:id_catatan>")` menangkap bagian URL sebagai integer dan meneruskannya sebagai parameter fungsi. Jika nilainya bukan angka (misal `/ubah/abc`), Flask otomatis memberi respons 404.

## Menjalankan Aplikasi

Pastikan struktur folder sudah benar:

```text
catatan_web/
├── app.py
├── requirements.txt
├── static/
│   └── style.css
└── templates/
    ├── base.html
    ├── index.html
    └── form.html
```

Jalankan aplikasi:

```bash
python app.py
```

Buka browser ke `http://127.0.0.1:5000`. Kamu akan melihat halaman catatan yang kosong. Coba tambah beberapa catatan, ubah, dan hapus. File `catatan.db` akan otomatis dibuat dan bisa kamu periksa isinya dengan **DB Browser for SQLite** (Bab 19).

Karena `debug=True`, setiap kali kamu mengubah kode dan menyimpannya, server Flask akan memuat ulang otomatis.

## Mengapa Proyek Ini Penting?

Proyek ini menggabungkan hampir semua keterampilan yang telah kamu pelajari:

| Keterampilan              | Di mana digunakan                                         |
| ------------------------- | --------------------------------------------------------- |
| **Fungsi**                | Setiap rute adalah fungsi; metode kelas `Database`        |
| **Struktur kontrol**      | Validasi `if`, perulangan `{% for %}` di template         |
| **Struktur data**         | Baris hasil SQLite (list of Row)                          |
| **Error handling**        | Validasi form, pengecekan catatan tidak ditemukan         |
| **OOP**                   | Kelas `Database` yang membungkus semua SQL                |
| **File I/O & basis data** | SQLite untuk penyimpanan permanen                         |
| **Web backend (Flask)**   | Routing, template, form, flash message                    |
| **SQL**                   | `SELECT`, `INSERT`, `UPDATE`, `DELETE` dengan placeholder |
| **Template inheritance**  | `base.html` diwarisi semua halaman                        |
| **Keamanan dasar**        | Parameterized query, POST untuk operasi mutasi            |

Pola yang kamu pelajari di sini — kelas pembantu basis data + rute CRUD + template — adalah pola yang dipakai hampir semua framework web, dari Flask ke Django, bahkan ke framework bahasa lain seperti Ruby on Rails atau Laravel.

## Fitur Tambahan untuk Dilatih

Setelah aplikasi dasar berjalan, cobalah kembangkan dengan fitur berikut. Tiap fitur melatih keterampilan berbeda:

1. **Pencarian** — tambahkan form pencarian di halaman utama yang memfilter catatan berdasarkan kata kunci (`SELECT ... WHERE judul LIKE ?`). Ini melatih klausa `WHERE` dari Bab 19.
2. **Kategori atau tag** — tambahkan kolom `kategori` ke tabel, dan tampilkan catatan dikelompokkan per kategori. Ini melatih `GROUP BY`.
3. **Pagination** — tampilkan hanya 5 catatan per halaman dengan parameter `?halaman=2`. Ini melatih klausa `LIMIT` dan `OFFSET`.
4. **Halaman detail** — buat rute `/catatan/<id>` yang menampilkan satu catatan penuh, dan jadikan judul di halaman utama sebagai tautan ke sana.
5. **API JSON** — tambahkan rute `/api/catatan` yang mengembalikan semua catatan dalam format JSON (gabungkan dengan pengetahuan REST API dari Bab 18). Lalu buat program Python lain yang memakai `requests` untuk membaca API tersebut.
6. **Ekspor** — tambahkan tombol untuk mengunduh semua catatan sebagai file teks atau CSV (lihat Bab 11).

## Menggabungkan dengan AI (Bab 21)

Sebagai tantangan lanjutan setelah membaca Bab 21, kamu bisa menambahkan fitur cerdas ke aplikasi ini, misalnya:

- Tombol **"Ringkas dengan AI"** pada setiap catatan, yang mengirim isi catatan ke LLM lokal dan menampilkan ringkasannya.
- Tombol **"Perbaiki ejaan"** yang meminta AI mengoreksi tulisanmu.

Ini menunjukkan bagaimana basis data, web, dan AI bisa bekerja bersama dalam satu aplikasi.

## Penutup

Kamu telah menyelesaikan perjalanan belajar Python dari nol hingga membangun aplikasi web yang berfungsi nyata. Aplikasi Catatan Web ini bukan sekadar latihan — ia adalah cetak biru (blueprint) untuk hampir semua aplikasi berbasis data yang akan kamu bangun selanjutnya.

Langkah-langkah selanjutnya yang bisa kamu ambil:

- **Bangun portofolio** — kembangkan proyek-proyek pribadi dan unggah ke GitHub.
- **Pelajari otentikasi** — sistem login pengguna (library `flask-login` atau `werkzeug` untuk hashing password, lihat Bab 17).
- **Pelajari pengujian** — `pytest` untuk menulis tes otomatis.
- **Pelajari deployment** — unggah aplikasi ke internet (Render, PythonAnywhere, Railway).
- **Pelajari framework yang lebih besar** — Django (sudah menyertakan ORM, admin, dan otentikasi) atau FastAPI untuk API modern.

Ingat: **pemrograman adalah keterampilan yang diasah dengan praktik, bukan hanya teori**. Teruslah membuat sesuatu, pecahkan masalah nyata, dan jangan takut salah. Selamat berkarya!
