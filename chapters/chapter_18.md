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

- `Flask(__name__)` membuat instance aplikasi Flask
- `@app.route("/")` adalah **decorator** — mendaftarkan URL path dan fungsi yang menanganinya
- Fungsi yang terdaftar mengembalikan HTML string yang akan ditampilkan di browser
- `debug=True` mengaktifkan mode debug: auto-reload saat kode berubah dan error page yang informatif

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

| Sintaks | Fungsi |
|---------|--------|
| `{{ variabel }}` | Menampilkan nilai variabel |
| `{% for ... %}` | Perulangan (loop) |
| `{% if ... %}` | Percabangan (conditional) |
| `{% block %}` | Template inheritance |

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
    <input type="text" name="nama">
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

## Membuat REST API

REST API mengembalikan data dalam format JSON (bukan HTML) sehingga bisa digunakan oleh aplikasi lain, termasuk program Python kita sendiri.

```python
from flask import Flask, jsonify, request

app = Flask(__name__)

# Database sederhana (dalam memori)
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

`templates/dashboard.html`:

```html
<!DOCTYPE html>
<html>
<head>
    <title>Scraper Dashboard</title>
    <style>
        body { font-family: sans-serif; max-width: 800px; margin: 0 auto; padding: 20px; }
        .result { border: 1px solid #ddd; padding: 10px; margin: 5px 0; border-radius: 5px; }
        button { padding: 10px 20px; font-size: 16px; cursor: pointer; }
    </style>
</head>
<body>
    <h1>Scraper Dashboard</h1>
    
    <p>Status: 
        {% if status.running %}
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
            const btn = document.querySelector('button');
            btn.disabled = true;
            btn.textContent = 'Scraping...';
            
            await fetch('/api/start_scrape', { method: 'POST' });
            location.reload();
        }
    </script>
</body>
</html>
```

## Flask vs FastAPI

| Flask | FastAPI |
|-------|---------|
| Lebih simpel, lebih banyak tutorial | Lebih modern, lebih cepat |
| Cocok untuk belajar dan proyek kecil | Cocok untuk API production |
| Tidak ada validasi otomatis | Validasi otomatis dengan Pydantic |
| Template engine (Jinja2) | Tidak punya template engine |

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

1. **Flask dasar** — Routing, request handling, dan HTML response
2. **Template (Jinja2)** — Memisahkan HTML dari kode Python
3. **Form dan user input** — GET query string dan POST form data
4. **REST API** — Mengembalikan JSON, metode HTTP (GET/POST/DELETE)
5. **Integrasi** — Menggabungkan Flask dengan scraper dan threading

Kemampuan membuat web backend membuka pintu ke pengembangan aplikasi web, mobile backend, dan service API yang digunakan oleh jutaan pengguna.

## Latihan

1. Buat halaman web yang menampilkan data dari file JSON hasil scraping yang sudah ada
2. Tambahkan endpoint API baru: `PUT /api/todos/<id>` untuk meng-update status todo
3. Buat form upload file di Flask dan simpan file yang di-upload ke folder `uploads/`
4. Buat API sederhana yang menerima teks, mengirimkannya ke OpenAI API (bab selanjutnya), dan mengembalikan hasilnya
5. Deploy aplikasi Flask kamu ke Render.com atau PythonAnywhere
