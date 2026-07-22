# Web Backend Sederhana dengan Flask

## Pendahuluan

Sejauh ini program kita hanya berjalan di terminal (CLI). Bagaimana jika kita ingin membuat aplikasi yang bisa diakses lewat browser — seperti website atau REST API?

**Flask** adalah framework web Python yang ringan dan mudah dipelajari. Dengan Flask, kita bisa membuat:

- **Website dinamis** — halaman yang berubah sesuai data
- **REST API** — endpoint yang mengembalikan data JSON (digunakan oleh aplikasi mobile, frontend JS, atau program lain)
- **Web dashboard** — antarmuka visual untuk tool yang sudah kita buat

Instalasi:

```bash
pip install flask
```

## Aplikasi Flask Pertama

```python
# app.py
from flask import Flask

app = Flask(__name__)

@app.route("/")
def halaman_utama():
    return "<h1>Halo Dunia!</h1><p>Ini adalah web pertama saya dengan Flask.</p>"

@app.route("/tentang")
def tentang():
    return "<h1>Tentang</h1><p>Website ini dibuat untuk belajar Flask.</p>"

if __name__ == "__main__":
    app.run(debug=True)
```

Jalankan:

```bash
python app.py
```

Buka browser di `http://127.0.0.1:5000` — kamu akan melihat halaman web yang kamu buat!

**Penjelasan:**

- `app = Flask(__name__)` membuat instance aplikasi Flask. `__name__` adalah nama modul/file saat ini — Flask memakainya untuk **mengetahui lokasi proyek**, sehingga ia tahu di mana mencari folder `templates/` dan `static/` (kita pakai sebentar lagi). Inilah mengapa letak folder penting: jika salah tempat, Flask tidak akan menemukannya.
- `@app.route("/")` adalah **decorator** (lihat Bab 9). Flask memakainya untuk **mendaftarkan rute**: tiap kali decorator ini dipanggil, Flask mencatat pasangan *"URL ini → fungsi Python ini"* ke dalam tabel internal. Saat browser meminta `/`, Flask mencari di tabel itu dan menjalankan fungsi yang sesuai. Tanpa decorator, kita harus mendaftarkan tiap rute secara manual — decorator membuatnya rapi dan berdekatan dengan kodenya.
- Fungsi yang terdaftar mengembalikan string (biasanya HTML) yang dikirim ke browser sebagai respons.
- `debug=True` mengaktifkan mode debug: auto-reload saat kode berubah dan halaman error yang informatif. **Gunakan hanya saat development** — di mode ini halaman error bisa menampilkan kode sumber dan variabel, yang berbahaya bila bocor ke pengguna nyata (lihat bagian Deployment).

## Sekilas HTML dan CSS

Sebelum membuat halaman web yang serius, kita perlu sedikit mengenal **HTML** dan **CSS** — dua bahasa yang menjadi tulang punggung setiap halaman web. Kamu tidak perlu menjadi ahli desain web; pemahaman dasar sudah cukup untuk membangun aplikasi dengan Flask.

### HTML — Struktur Halaman

**HTML** (_Hypertext Markup Language_) mendeskripsikan **struktur** sebuah halaman dengan menggunakan **tag**. Tag ditulis diapit tanda kurung siku, misalnya `<h1>` untuk judul, `<p>` untuk paragraf, dan `<a>` untuk tautan.

```html
<!DOCTYPE html>
<html>
  <head>
    <title>Judul Tab Browser</title>
  </head>
  <body>
    <h1>Judul Utama</h1>
    <p>Ini sebuah paragraf.</p>
    <a href="https://python.org">Tautan ke Python</a>
  </body>
</html>
```

Beberapa tag yang sering dipakai:

| Tag                             | Kegunaan                                              |
| ------------------------------- | ----------------------------------------------------- |
| `<h1>` ... `<h6>`               | Judul (heading) bertingkat                            |
| `<p>`                           | Paragraf teks                                         |
| `<a href="...">`                | Tautan (hyperlink)                                    |
| `<ul>`, `<ol>`, `<li>`          | Daftar tak berurut / berurut / item daftar            |
| `<div>`                         | Wadah (container) generik untuk mengelompokkan elemen |
| `<span>`                        | Wadah sebaris (inline)                                |
| `<img src="...">`               | Gambar                                                |
| `<form>`, `<input>`, `<button>` | Formulir input pengguna                               |
| `<table>`, `<tr>`, `<td>`       | Tabel                                                 |

Sebagian besar tag berpasangan: tag pembuka `<p>` dan tag penutup `</p>`. Beberapa tag "menutup diri" seperti `<img src="...">`.

### CSS — Tampilan dan Gaya

**CSS** (_Cascading Style Sheets_) mengatur **tampilan** — warna, ukuran, tata letak, dan sebagainya. CSS bekerja dengan memilih elemen lewat **selector**, lalu menerapkan gaya.

Cara termudah memakai CSS adalah menuliskannya di dalam tag `<style>` pada bagian `<head>`:

```html
<head>
    <style>
        body {
            font-family: sans-serif;
            background: #f0f0f0;
        }
        h1 {
            color: #2c3e50;
        }
        .kotak {
            border: 1px solid #ccc;
            padding: 10px;
            background: white;
        }
    </style>
</head>
<body>
    <h1>Halo</h1>
    <div class="kotak">Saya di dalam kotak.</div>
</body>
</html>
```

Penjelasan selector:

- `body`, `h1` — memilih elemen berdasarkan **nama tag**.
- `.kotak` — memilih elemen berdasarkan **class** (atribut `class="kotak"`). Diawali titik.
- `#nama` — memilih berdasarkan **id** (atribut `id="nama"`). Diawali pagar.

Di proyek nyata, CSS biasanya disimpan di file terpisah (misal `style.css`) agar rapi. Di Flask, file seperti ini disimpan di folder `static/` (akan dibahas kemudian).

> **Tips cepat tampil rapi:** Library **Bootstrap** ([getbootstrap.com](https://getbootstrap.com)) menyediakan kelas-kelas CSS siap pakai. Cukup sertakan satu baris `<link>` di `<head>`, lalu pakai kelas seperti `btn`, `container`, atau `table` tanpa menulis CSS sendiri. Sangat membantu untuk proyek pemula.

### Inspeksi Halaman dengan Browser

Saat membangun web, alat paling berguna adalah **DevTools** bawaan browser (biasanya dengan menekan `F12` atau klik kanan → "Inspect"). Kamu bisa melihat struktur HTML, mengubah CSS sementara, dan men-debug langsung di browser.

Dengan dasar HTML dan CSS ini, kita siap membuat halaman web yang lebih terstruktur. Karena menulis HTML langsung di dalam string Python tidak praktis, Flask menyediakan **template engine**.

## HTML Templates

Menulis HTML langsung dalam string tidak praktis untuk halaman yang kompleks. Flask menggunakan **Jinja2** template engine yang memisahkan HTML dari kode Python.

Struktur folder:

```text
proyek/
├── app.py
└── templates/
    └── index.html
```

### Template Dasar

`templates/index.html`:

```html
<!DOCTYPE html>
<html>
  <head>
    <title>{{ judul }}</title>
  </head>
  <body>
    <h1>{{ judul }}</h1>
    <p>Selamat datang, {{ nama }}!</p>

    <h2>Daftar Tugas</h2>
    <ul>
      {% for tugas in daftar_tugas %}
      <li>{{ tugas }}</li>
      {% endfor %}
    </ul>
  </body>
</html>
```

`app.py`:

```python
from flask import Flask, render_template

app = Flask(__name__)

@app.route("/")
def index():
    return render_template(
        "index.html",
        judul="Halaman Utama",
        nama="Budi",
        daftar_tugas=["Belajar Flask", "Mengerjakan PR", "Olahraga"]
    )

if __name__ == "__main__":
    app.run(debug=True)
```

**Sintaks Jinja2:**

| Sintaks          | Fungsi                     |
| ---------------- | -------------------------- |
| `{{ variabel }}` | Menampilkan nilai variabel |
| `{% for ... %}`  | Perulangan (loop)          |
| `{% if ... %}`   | Percabangan (conditional)  |
| `{% block %}`    | Template inheritance       |

### Template Inheritance (Pewarisan Template)

Saat sebuah web punya banyak halaman, menulis `<html>`, `<head>`, `<header>`, dan `<footer>` yang sama di setiap file sangat membosankan dan rawan tidak konsisten. Jinja2 mengatasinya dengan **template inheritance**: kita buat satu template **induk** (layout) berisi bagian bersama, lalu setiap halaman anak hanya mengisi bagian yang berbeda.

Template induk `templates/base.html`:

```html
<!DOCTYPE html>
<html>
  <head>
    <title>{% block judul %}Aplikasi{% endblock %}</title>
  </head>
  <body>
    <header><h1>Aplikasi Saya</h1></header>
    <main>{% block isi %}{% endblock %}</main>
    <footer><p>&copy; 2025</p></footer>
  </body>
</html>
```

Template anak `templates/beranda.html`:

```html
{% extends "base.html" %} {% block judul %}Beranda{% endblock %} {% block isi %}
<p>Selamat datang di beranda!</p>
{% endblock %}
```

`{% extends "base.html" %}` menyatakan bahwa file ini mewarisi layout induk. Block `judul` dan `isi` kemudian diisi ulang. Header dan footer otomatis ikut, tanpa ditulis ulang. Inilah penerapan prinsip DRY (_Don't Repeat Yourself_) di tingkat template.

### Menyajikan File Statis (Static Files)

CSS, JavaScript, dan gambar disimpan di folder `static/` dan disajikan otomatis oleh Flask. Gunakan fungsi `url_for('static', filename='...')` agar URL selalu benar:

Struktur folder:

```text
proyek/
├── app.py
├── static/
│   └── style.css
└── templates/
    └── base.html
```

`static/style.css`:

```css
body {
  font-family: sans-serif;
  max-width: 800px;
  margin: 0 auto;
}
h1 {
  color: #2c3e50;
}
```

Di dalam `base.html`, sertakan CSS-nya:

```html
<head>
  <link rel="stylesheet" href="{{ url_for('static', filename='style.css') }}" />
</head>
```

Memisahkan CSS ke file sendiri membuatnya mudah dipelihara dan bisa dipakai ulang di semua halaman.

## Menerima Input dari Pengguna

Flask menyediakan objek `request` untuk membaca data yang dikirim pengguna.

### Query String (GET)

URL: `http://127.0.0.1:5000/sapa?nama=Budi`

```python
from flask import Flask, request

app = Flask(__name__)

@app.route("/sapa")
def sapa():
    nama = request.args.get("nama", "Pengunjung")
    return f"<h1>Halo, {nama}!</h1>"
```

### Form (POST)

`templates/form.html`:

```html
<form method="POST" action="/submit">
  <label>Nama:</label>
  <input type="text" name="nama" />
  <label>Pesan:</label>
  <textarea name="pesan"></textarea>
  <button type="submit">Kirim</button>
</form>
```

```python
from flask import Flask, render_template, request

app = Flask(__name__)

@app.route("/form")
def form():
    return render_template("form.html")

@app.route("/submit", methods=["POST"])
def submit():
    nama = request.form.get("nama")
    pesan = request.form.get("pesan")
    return f"<h1>Terima kasih, {nama}!</h1><p>Pesan kamu: {pesan}</p>"
```

### Pola POST/Redirect/GET dan Flash Messages

Contoh di atas mengembalikan HTML langsung dari rute POST. Ini sebenarnya bukan praktik yang baik: jika pengguna menekan tombol **Refresh** (F5), browser akan mengirim ulang data form — yang bisa menyebabkan data ganda (misalnya, pesan terkirim dua kali).

Praktik yang benar adalah pola **POST/Redirect/GET**: setelah memproses POST, kita **mengalihkan** ke halaman lain lewat `redirect()`. Untuk memberi tahu pengguna bahwa operasi berhasil, kita pakai **flash message** — pesan sekali pakai yang disimpan di session.

```python
from flask import Flask, render_template, request, redirect, url_for, flash

app = Flask(__name__)
app.secret_key = "kunci-rahasia"  # wajib agar flash() bekerja

@app.route("/form")
def form():
    return render_template("form.html")

@app.route("/submit", methods=["POST"])
def submit():
    nama = request.form.get("nama", "").strip()
    pesan = request.form.get("pesan", "").strip()

    # Validasi sisi server
    if not nama or not pesan:
        flash("Nama dan pesan tidak boleh kosong.", "error")
        return redirect(url_for("form"))

    # (di sini biasanya data disimpan — misal ke file atau database)
    flash(f"Terima kasih, {nama}! Pesan kamu tersimpan.", "success")
    return redirect(url_for("hasil"))

@app.route("/hasil")
def hasil():
    return render_template("hasil.html")
```

Untuk menampilkan flash message, tambahkan di template (biasanya di `base.html` agar tampil di semua halaman):

```html
{% with pesan = get_flashed_messages(with_categories=true) %} {% if pesan %} {%
for kategori, isi in pesan %}
<div class="flash flash-{{ kategori }}">{{ isi }}</div>
{% endfor %} {% endif %} {% endwith %}
```

**Poin penting:**

- **Validasi sisi server wajib** — jangan andalkan atribut HTML `required` saja, karena bisa dilewati. Selalu periksa data di Python sebelum memprosesnya.
- `app.secret_key` diperlukan karena flash message memakai session yang harus dienkripsi. Di proyek nyata, simpan kunci ini di environment variable, bukan ditulis langsung di kode.
- Pola POST/Redirect/GET ini akan kita pakai penuh di proyek akhir (Bab 20).

## Membuat REST API

REST API mengembalikan data dalam format JSON (bukan HTML) sehingga bisa digunakan oleh aplikasi lain, termasuk program Python kita sendiri.

```python
from flask import Flask, jsonify, request

app = Flask(__name__)

# Database sederhana (dalam memori) -- Bab 19 & 20 akan mengganti ini dengan SQLite
todos = [
    {"id": 1, "task": "Belajar Flask", "done": False},
    {"id": 2, "task": "Mengerjakan PR", "done": True},
]
next_id = 3

@app.route("/api/todos", methods=["GET"])
def get_todos():
    return jsonify(todos)

@app.route("/api/todos/<int:todo_id>", methods=["GET"])
def get_todo(todo_id):
    todo = next((t for t in todos if t["id"] == todo_id), None)
    if todo:
        return jsonify(todo)
    return jsonify({"error": "Tidak ditemukan"}), 404

@app.route("/api/todos", methods=["POST"])
def add_todo():
    global next_id
    data = request.get_json()

    if not data or "task" not in data:
        return jsonify({"error": "Field 'task' diperlukan"}), 400

    new_todo = {
        "id": next_id,
        "task": data["task"],
        "done": False
    }
    next_id += 1
    todos.append(new_todo)
    return jsonify(new_todo), 201

@app.route("/api/todos/<int:todo_id>", methods=["DELETE"])
def delete_todo(todo_id):
    global todos
    todos = [t for t in todos if t["id"] != todo_id]
    return jsonify({"message": "Dihapus"}), 200

if __name__ == "__main__":
    app.run(debug=True)
```

**Variabel di URL:** Perhatikan rute `@app.route("/api/todos/<int:todo_id>")`. Bagian `<int:todo_id>` adalah **variabel URL**: Flask menangkap segmen URL di posisi itu dan meneruskannya sebagai argumen `todo_id` ke fungsi. `int` adalah **converter** yang mengubah nilai menjadi integer. Beberapa converter yang tersedia:

| Converter  | Tipe                | Contoh URL            |
| ---------- | ------------------- | --------------------- |
| `string`   | teks (bawaan)       | `/<nama>`             |
| `int`      | bilangan bulat      | `/<int:id>`           |
| `float`    | bilangan desimal    | `/<float:harga>`      |
| `path`     | teks boleh ada `/`  | `/<path:subfolder>`   |
| `uuid`     | UUID string         | `/<uuid:uid>`         |

Jika nilainya tidak cocok dengan converter (misal `/api/todos/abc` pada rute `int`), Flask otomatis mengembalikan **404 Not Found**. Kita akan memakai pola yang sama di Bab 20 untuk URL seperti `/ubah/5` dan `/hapus/5`.

**Mengakses API:**

```bash
# GET semua todos
curl http://127.0.0.1:5000/api/todos

# POST todo baru
curl -X POST http://127.0.0.1:5000/api/todos \\
  -H "Content-Type: application/json" \\
  -d '{"task": "Tugas baru"}'

# GET satu todo
curl http://127.0.0.1:5000/api/todos/1

# DELETE todo
curl -X DELETE http://127.0.0.1:5000/api/todos/2
```

Atau dari program Python:

```python
import requests

# GET semua todos
response = requests.get("http://127.0.0.1:5000/api/todos")
print(response.json())

# POST todo baru
response = requests.post(
    "http://127.0.0.1:5000/api/todos",
    json={"task": "Dibuat dari Python client"}
)
print(response.json())
```

## Studi Kasus: Web Dashboard untuk Scraper

Mari gabungkan Flask dengan scraper yang kita buat di bab sebelumnya:

```python
# scraper_dashboard.py
from flask import Flask, render_template, jsonify, request
import requests
from bs4 import BeautifulSoup
import threading

app = Flask(__name__)

# State aplikasi
scraping_status = {"running": False, "results": [], "last_update": None}

def run_scraper():
    """Scraper yang berjalan di background"""
    scraping_status["running"] = True
    scraping_status["results"] = []

    url = "https://quotes.toscrape.com/"
    response = requests.get(url)
    soup = BeautifulSoup(response.text, "html.parser")

    for quote in soup.select(".quote"):
        scraping_status["results"].append({
            "text": quote.select_one(".text").text,
            "author": quote.select_one(".author").text
        })

    scraping_status["running"] = False
    scraping_status["last_update"] = "Baru saja"

@app.route("/")
def dashboard():
    return render_template("dashboard.html", status=scraping_status)

@app.route("/api/start_scrape", methods=["POST"])
def start_scrape():
    if scraping_status["running"]:
        return jsonify({"error": "Scraping sedang berjalan"}), 409

    thread = threading.Thread(target=run_scraper)
    thread.start()
    return jsonify({"message": "Scraping dimulai"}), 202

@app.route("/api/status")
def status():
    return jsonify(scraping_status)

if __name__ == "__main__":
    app.run(debug=True)
```

> **Catatan tentang thread:** Scraping memerlukan permintaan jaringan yang bisa lambat. Jika `run_scraper()` dipanggil langsung di dalam rute, pengguna harus menunggu hingga selesai sebelum mendapat respons. Karena itu kita menjalankannya dengan `threading.Thread` agar scraping berjalan **di latar belakang** sementara rute langsung membalas "scraping dimulai". Konkurensi (thread/proses) adalah topik lanjutan — di sini kita hanya memakai satu pola sederhana. Untuk aplikasi production yang serius, pertimbangkan _task queue_ seperti Celery.

`templates/dashboard.html`:

```html
<!DOCTYPE html>
<html>
  <head>
    <title>Scraper Dashboard</title>
    <style>
      body {
        font-family: sans-serif;
        max-width: 800px;
        margin: 0 auto;
        padding: 20px;
      }
      .result {
        border: 1px solid #ddd;
        padding: 10px;
        margin: 5px 0;
        border-radius: 5px;
      }
      button {
        padding: 10px 20px;
        font-size: 16px;
        cursor: pointer;
      }
    </style>
  </head>
  <body>
    <h1>Scraper Dashboard</h1>

    <p>
      Status: {% if status.running %}
      <strong style="color: orange;">Sedang berjalan...</strong>
      {% else %}
      <strong style="color: green;">Idle</strong>
      {% endif %}
    </p>

    <button onclick="startScrape()" {% if status.running %}disabled{% endif %}>
      Mulai Scraping
    </button>

    <h2>Hasil ({{ status.results|length }} item)</h2>
    <div id="results">
      {% for item in status.results %}
      <div class="result">
        <p>"{{ item.text }}"</p>
        <em>— {{ item.author }}</em>
      </div>
      {% endfor %}
    </div>

    <script>
      async function startScrape() {
        const btn = document.querySelector("button");
        btn.disabled = true;
        btn.textContent = "Scraping...";

        await fetch("/api/start_scrape", { method: "POST" });
        location.reload();
      }
    </script>
  </body>
</html>
```

## Penanganan Error di Flask

Aplikasi nyata tidak selalu berjalan mulus: jaringan bisa gagal, file bisa hilang, atau pengguna membuka URL yang tidak ada. Seperti yang kita pelajari di **Bab 14**, error harus ditangani dengan anggun — bukan dibiarkan meledak. Flask menyediakan dua cara penting.

### Membungkus Operasi yang Rawan Gagal

Permintaan `requests.get()` di scraper di atas bisa gagal (server mati, tidak ada internet). Mari bungkus bagian scraping dengan `try/except`:

```python
def run_scraper():
    scraping_status["running"] = True
    scraping_status["results"] = []
    try:
        response = requests.get("https://quotes.toscrape.com/", timeout=10)
        response.raise_for_status()  # anggap error bila status 4xx/5xx
        soup = BeautifulSoup(response.text, "html.parser")
        for quote in soup.select(".quote"):
            scraping_status["results"].append({
                "text": quote.select_one(".text").text,
                "author": quote.select_one(".author").text,
            })
        scraping_status["last_update"] = "Berhasil"
    except requests.RequestException as e:
        scraping_status["last_update"] = f"Gagal: {e}"
    finally:
        scraping_status["running"] = False
```

Sekarang jika scraping gagal, `last_update` diisi pesan error — bukan membuat aplikasi crash. `timeout=10` dan `raise_for_status()` adalah praktik baik yang sudah dibahas di Bab 15.

### Error Handler Kustom

Saat `debug=False` (mode production), Flask menampilkan halaman error generik yang dingin. Saat `debug=True`, sebaliknya ia menampilkan halaman debug yang **menampilkan kode sumber dan nilai variabel** — sangat berguna saat development, tetapi **berbahaya bila bocor ke pengguna nyata**. Kita bisa mengganti keduanya dengan `@app.errorhandler`:

```python
@app.errorhandler(404)
def tidak_ditemukan(e):
    return "<h1>404</h1><p>Halaman tidak ditemukan.</p>", 404

@app.errorhandler(500)
def server_error(e):
    # Di sini biasanya kita mencatat error ke log (lihat Bab 14)
    return "<h1>500</h1><p>Maaf, ada masalah di server kami.</p>", 500
```

Setiap kali error 404 atau 500 terjadi, Flask memanggil fungsi di atas alih-alih menampilkan halaman bawaan. (Ganti string HTML dengan `render_template("error.html", ...)` bila ingin halaman error yang lebih cantik.) **Intinya:** di production, matikan `debug=True` dan sediakan error handler agar pengguna melihat pesan yang ramah, bukan traceback yang membingungkan.

## Flask vs FastAPI

| Flask                                | FastAPI                           |
| ------------------------------------ | --------------------------------- |
| Lebih simpel, lebih banyak tutorial  | Lebih modern, lebih cepat         |
| Cocok untuk belajar dan proyek kecil | Cocok untuk API production        |
| Tidak ada validasi otomatis          | Validasi otomatis dengan Pydantic |
| Template engine Jinja2 bawaan       | Template opsional (Jinja2Templates) |

Untuk belajar web backend, **mulai dari Flask**. FastAPI adalah langkah selanjutnya jika kamu serius mengembangkan API.

## Deployment Sederhana

Untuk development, Flask berjalan di `http://127.0.0.1:5000`. Untuk production, gunakan **Gunicorn**:

```bash
pip install gunicorn
gunicorn -w 4 -b 0.0.0.0:8000 app:app
```

Atau deploy gratis ke:

- **Render.com** — Deploy Flask app gratis dengan beberapa klik
- **PythonAnywhere** — Hosting Python gratis untuk pemula
- **Vercel** — Dengan adapter Python/Flask

## Kesimpulan

Dalam bab ini kita telah mempelajari:

1. **HTML & CSS dasar** — Struktur halaman web dengan tag dan styling
2. **Flask dasar** — Routing, request handling, dan HTML response
3. **Template (Jinja2)** — Memisahkan HTML dari kode Python, termasuk template inheritance dan file statis
4. **Form dan user input** — GET query string, POST form data, validasi sisi server, pola POST/Redirect/GET, dan flash messages
5. **REST API** — Mengembalikan JSON, metode HTTP (GET/POST/DELETE)
6. **Integrasi** — Menggabungkan Flask dengan scraper dan threading

Data REST API di atas masih disimpan di memori (hilang saat server dimatikan). Di **Bab 19** kita akan belajar menyimpan data secara permanen dengan SQLite, dan di **Bab 20** kita akan menggabungkan Flask + SQLite menjadi aplikasi web lengkap.

Kemampuan membuat web backend membuka pintu ke pengembangan aplikasi web, mobile backend, dan service API yang digunakan oleh jutaan pengguna.

## Latihan

1. Buat halaman web yang menampilkan data dari file JSON hasil scraping yang sudah ada
2. Tambahkan endpoint API baru: `PUT /api/todos/<id>` untuk meng-update status todo
3. Buat form upload file di Flask dan simpan file yang di-upload ke folder `uploads/`
4. Buat API sederhana yang menerima teks, mengirimkannya ke LLM lokal (lihat Bab 21), dan mengembalikan hasilnya
5. Deploy aplikasi Flask kamu ke Render.com atau PythonAnywhere
