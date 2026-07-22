# HTTP, API, dan Web Scraping

## Pendahuluan

Sebagian besar aplikasi modern berkomunikasi melalui internet. Entah itu mengambil data cuaca, mengirim pesan ke chatbot AI, atau mengekstrak informasi dari website — semuanya melibatkan **HTTP** (Hypertext Transfer Protocol), protokol yang menjadi fondasi komunikasi web.

Bab ini membahas tiga kemampuan penting:

1. **HTTP Basics** — Cara kerja request dan response
2. **API (Application Programming Interface)** — Mengambil data terstruktur dari layanan web
3. **Web Scraping** — Mengekstrak data dari halaman HTML

## Konsep Dasar HTTP

HTTP adalah protokol request-response antara **client** (program kita) dan **server** (komputer di internet).

### Metode HTTP Utama

| Metode        | Fungsi             | Analogi             |
| ------------- | ------------------ | ------------------- |
| **GET**       | Mengambil data     | Melihat halaman web |
| **POST**      | Mengirim data baru | Mengisi formulir    |
| **PUT/PATCH** | Mengubah data      | Mengedit data       |
| **DELETE**    | Menghapus data     | Menghapus data      |

### Status Code

Server selalu merespon dengan kode status:

| Kode    | Arti         | Contoh                    |
| ------- | ------------ | ------------------------- |
| **200** | OK - Sukses  | Data berhasil diambil     |
| **201** | Created      | Data berhasil dibuat      |
| **301** | Moved        | URL sudah pindah permanen |
| **400** | Bad Request  | Request tidak valid       |
| **401** | Unauthorized | Perlu login               |
| **403** | Forbidden    | Akses ditolak             |
| **404** | Not Found    | Halaman tidak ditemukan   |
| **500** | Server Error | Server sedang bermasalah  |

## Bekerja dengan `requests`

Library `requests` adalah HTTP client paling populer di Python. Instal dengan:

```bash
pip install requests
```

### GET Request Sederhana

```python
import requests

response = requests.get("https://jsonplaceholder.typicode.com/posts/1")

print(f"Status Code : {response.status_code}")
print(f"Content-Type: {response.headers['content-type']}")
print(f"\\nBody:\\n{response.text}")
```

**Output:**

```text
Status Code : 200
Content-Type: application/json; charset=utf-8

Body:
{
  "userId": 1,
  "id": 1,
  "title": "sunt aut facere repellat...",
  "body": "quia et suscipit..."
}
```

### Memproses JSON Response

Kebanyakan API mengembalikan data dalam format JSON. `requests` bisa otomatis mengubahnya ke dictionary:

```python
import requests

response = requests.get("https://jsonplaceholder.typicode.com/posts/1")
data = response.json()  # Otomatis jadi dictionary

print(f"Judul  : {data['title']}")
print(f"User ID: {data['userId']}")
```

### GET dengan Parameter

```python
import requests

# Parameter query string
params = {"userId": 1}
response = requests.get("https://jsonplaceholder.typicode.com/posts", params=params)
posts = response.json()

print(f"Jumlah post user 1: {len(posts)}")
for post in posts[:3]:
    print(f"  - {post['title']}")
```

**Output:**

```text
Jumlah post user 1: 10
  - sunt aut facere repellat...
  - qui est esse...
  - ea molestias quasi...
```

### POST Request (Mengirim Data)

```python
import requests

data_baru = {
    "title": "Belajar Python",
    "body": "Python sangat menyenangkan untuk dipelajari",
    "userId": 1
}

response = requests.post(
    "https://jsonplaceholder.typicode.com/posts",
    json=data_baru
)

print(f"Status: {response.status_code}")
print(f"ID baru: {response.json()['id']}")
```

### Error Handling pada HTTP Request

```python
import requests

try:
    response = requests.get("https://jsonplaceholder.typicode.com/posts/9999")
    response.raise_for_status()  # Akan raise exception jika status >= 400
    print(response.json())
except requests.exceptions.HTTPError as err:
    print(f"HTTP Error: {err}")
except requests.exceptions.ConnectionError:
    print("Gagal terhubung ke server. Cek koneksi internet.")
except requests.exceptions.Timeout:
    print("Request timeout. Server terlalu lambat.")
```

### Studi Kasus: Cek Cuaca dengan OpenWeatherMap API

Banyak layanan menyediakan API gratis (dengan limitasi) yang bisa kita gunakan. Berikut contoh mengambil data cuaca:

```python
import requests
import os

API_KEY = os.environ.get("OWM_API_KEY", "demo_key_anda")
KOTA = "Jakarta"

url = "https://api.openweathermap.org/data/2.5/weather"
params = {
    "q": KOTA,
    "appid": API_KEY,
    "units": "metric",
    "lang": "id"
}

response = requests.get(url, params=params)

if response.status_code == 200:
    data = response.json()
    suhu = data["main"]["temp"]
    kondisi = data["weather"][0]["description"]
    print(f"Cuaca di {KOTA}:")
    print(f"  Suhu    : {suhu}°C")
    print(f"  Kondisi : {kondisi}")
else:
    print(f"Gagal mengambil data: {response.status_code}")
```

**Hal Penting tentang API Key:**

- **Jangan pernah** hard-code API key di kode
- Simpan di environment variable atau file `.env` (menggunakan `python-dotenv`)
- Jangan commit API key ke Git repository

## Web Scraping dengan BeautifulSoup

Web scraping adalah teknik mengekstrak data dari halaman website yang tidak menyediakan API. Library `beautifulsoup4` memudahkan parsing HTML.

Instal:

```bash
pip install beautifulsoup4
```

### Scraping Dasar

```python
import requests
from bs4 import BeautifulSoup

# Ambil halaman web
url = "https://quotes.toscrape.com/"
response = requests.get(url)
response.raise_for_status()

# Parse HTML
soup = BeautifulSoup(response.text, "html.parser")

# Ekstrak semua quote
quotes = soup.find_all("div", class_="quote")
print(f"Ditemukan {len(quotes)} quotes:\\n")

for quote in quotes[:5]:
    teks = quote.find("span", class_="text").text
    penulis = quote.find("small", class_="author").text
    print(f'"{teks}"')
    print(f"  — {penulis}\\n")
```

**Output:**

```text
Ditemukan 10 quotes:

"The world as we have created it is a process of our thinking..."
  — Albert Einstein

"It is our choices, Harry, that show what we truly are..."
  — J.K. Rowling

...
```

### CSS Selector

Cara yang lebih ringkas untuk mencari elemen adalah menggunakan CSS selector:

```python
import requests
from bs4 import BeautifulSoup

url = "https://quotes.toscrape.com/"
soup = BeautifulSoup(requests.get(url).text, "html.parser")

# Cara 1: find_all dengan class
quotes1 = soup.find_all("span", class_="text")

# Cara 2: CSS selector (lebih ringkas)
quotes2 = soup.select(".quote .text")
tags = soup.select(".tags .tag")

print("Tags populer:")
for tag in tags[:5]:
    print(f"  #{tag.text}")
```

### Scraping Multi-Halaman

```python
import requests
from bs4 import BeautifulSoup

base_url = "https://quotes.toscrape.com"
halaman = 1
semua_quote = []

while True:
    url = f"{base_url}/page/{halaman}/"
    response = requests.get(url)

    if response.status_code != 200:
        break

    soup = BeautifulSoup(response.text, "html.parser")
    quotes = soup.select(".quote .text")

    if not quotes:
        break

    for q in quotes:
        semua_quote.append(q.text)

    print(f"Halaman {halaman}: {len(quotes)} quotes")
    halaman += 1

print(f"\\nTotal quotes terkumpul: {len(semua_quote)}")
```

### Menyimpan Hasil Scraping ke CSV

```python
import csv
import requests
from bs4 import BeautifulSoup

url = "https://quotes.toscrape.com/"
soup = BeautifulSoup(requests.get(url).text, "html.parser")
quotes = soup.select(".quote")

with open("quotes.csv", "w", newline="", encoding="utf-8") as f:
    writer = csv.writer(f)
    writer.writerow(["Quote", "Penulis", "Tags"])

    for quote in quotes:
        teks = quote.select_one(".text").text
        penulis = quote.select_one(".author").text
        tags = ", ".join(t.text for t in quote.select(".tag"))
        writer.writerow([teks, penulis, tags])

print("Data berhasil disimpan ke quotes.csv")
```

## Etika Web Scraping

Sebelum melakukan scraping, perhatikan etika berikut:

1. **Cek `robots.txt`** — Kunjungi `https://namasitus.com/robots.txt` untuk melihat aturan scraping situs tersebut
2. **Jangan spam** — Beri jeda (`time.sleep()`) antar request agar tidak membebani server
3. **Gunakan User-Agent yang jelas** — Identifikasi bot kamu dengan user-agent yang informatif
4. **Hormati hak cipta** — Data yang di-scrape mungkin dilindungi hak cipta
5. **Cek Terms of Service** — Beberapa situs melarang scraping di ToS mereka

```python
import time
import requests

headers = {
    "User-Agent": "Mozilla/5.0 (compatible; BelajarPythonBot/1.0; untuk pembelajaran)"
}

for halaman in range(1, 4):
    response = requests.get(f"https://contoh.com/page/{halaman}", headers=headers)
    # ... proses data ...
    time.sleep(2)  # Jeda 2 detik antar request
```

## Studi Kasus: Scraper Berita Sederhana

Mari gabungkan semua konsep untuk membuat scraper berita sederhana:

```python
import requests
import csv
import time
from bs4 import BeautifulSoup
from pathlib import Path

HEADERS = {
    "User-Agent": "BelajarPythonScraper/1.0"
}

def ambil_halaman(url):
    response = requests.get(url, headers=HEADERS, timeout=10)
    response.raise_for_status()
    return BeautifulSoup(response.text, "html.parser")

def scrape_halaman_utama():
    """Scrape halaman utama untuk judul berita"""
    url = "https://quotes.toscrape.com/"
    soup = ambil_halaman(url)

    artikel_list = []
    for quote in soup.select(".quote"):
        artikel_list.append({
            "judul": quote.select_one(".text").text[:50] + "...",
            "penulis": quote.select_one(".author").text,
            "tags": ", ".join(t.text for t in quote.select(".tag"))
        })

    return artikel_list

def simpan_ke_csv(data, nama_file):
    Path(nama_file).parent.mkdir(parents=True, exist_ok=True)
    with open(nama_file, "w", newline="", encoding="utf-8") as f:
        writer = csv.DictWriter(f, fieldnames=["judul", "penulis", "tags"])
        writer.writeheader()
        writer.writerows(data)

def main():
    print("Memulai scraping...")

    artikel = scrape_halaman_utama()
    print(f"Ditemukan {len(artikel)} artikel")

    simpan_ke_csv(artikel, "hasil/artikel.csv")
    print("Data disimpan ke hasil/artikel.csv")

    print("\\nPratinjau:")
    for a in artikel[:3]:
        print(f"  - {a['judul']}")

if __name__ == "__main__":
    main()
```

## Kesimpulan

Dalam bab ini kita telah mempelajari:

1. **Konsep HTTP** — Metode (GET, POST), status code, dan alur request-response
2. **Library `requests`** — Melakukan HTTP request, memproses JSON, dan error handling
3. **Web Scraping dengan BeautifulSoup** — Parsing HTML, CSS selector, multi-halaman, dan menyimpan hasil
4. **Etika scraping** — robots.txt, rate limiting, user-agent, dan hak cipta

Kemampuan ini membuka pintu ke ribuan API publik dan jutaan website sebagai sumber data untuk program Python kamu.

## Latihan

1. Cari API publik gratis (misal: PokeAPI, Cat Facts, atau Quotes API) dan buat program yang mengambil dan menampilkan data darinya
2. Buat scraper yang mengambil judul berita dari halaman depan sebuah situs berita dan menyimpannya ke CSV
3. Modifikasi scraper multi-halaman agar bisa melanjutkan dari halaman terakhir yang berhasil di-scrape (gunakan file JSON untuk menyimpan state)
4. Buat program yang menerima URL sebagai argumen CLI lalu menampilkan semua link (`<a href>`) yang ditemukan di halaman tersebut
5. Gabungkan dengan API: buat program yang mengambil data cuaca, lalu scrape berita dari website, dan tampilkan keduanya dalam satu laporan
