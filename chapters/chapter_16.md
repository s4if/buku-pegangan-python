# Pemrograman Berorientasi Objek (OOP) di Python

## Pendahuluan

Dalam bab-bab sebelumnya, kita telah menulis program dengan pendekatan **prosedural/fungsional** — program dibangun dari fungsi-fungsi yang mengolah data. Pendekatan ini bekerja baik untuk program kecil, tetapi saat program semakin besar dan kompleks, kita membutuhkan cara yang lebih terstruktur untuk mengorganisir kode.

**Object-Oriented Programming (OOP)** memandang program sebagai kumpulan **objek** yang saling berinteraksi. Setiap objek:
- Memiliki **data** (disebut *attribute* atau *property*)
- Memiliki **perilaku** (disebut *method*)

Pendekatan ini lebih alami karena merepresentasikan cara kita memandang dunia — segala sesuatu adalah objek dengan sifat dan kemampuan tertentu.

## Mengapa OOP? Sebuah Ilustrasi

Mari bandingkan pendekatan prosedural vs OOP untuk kasus sederhana: mengelola data scraper.

### Pendekatan Prosedural

```python
# Data terpisah dari fungsi
scraper_config = {
    "url": "https://quotes.toscrape.com",
    "headers": {"User-Agent": "MyBot/1.0"},
    "delay": 2
}

def fetch_page(config):
    import requests
    from time import sleep
    sleep(config["delay"])
    return requests.get(config["url"], headers=config["headers"])

def save_results(data, filename):
    import json
    with open(filename, "w") as f:
        json.dump(data, f, indent=4)
```

**Masalah:** Data dan fungsi terpisah. `scraper_config` bisa diubah dari mana saja. Fungsi-fungsi tidak "tahu" bahwa mereka adalah bagian dari sebuah scraper.

### Pendekatan OOP

```python
import requests
import json
from time import sleep

class Scraper:
    def __init__(self, url, delay=2):
        self.url = url
        self.delay = delay
        self.headers = {"User-Agent": "MyBot/1.0"}
        self.results = []
    
    def fetch(self):
        sleep(self.delay)
        response = requests.get(self.url, headers=self.headers)
        response.raise_for_status()
        return response
    
    def save_results(self, filename):
        with open(filename, "w") as f:
            json.dump(self.results, f, indent=4)
        print(f"Hasil disimpan ke {filename}")

# Menggunakan kelas
scraper = Scraper("https://quotes.toscrape.com", delay=1)
response = scraper.fetch()
scraper.save_results("output.json")
```

Data dan fungsi sekarang **bersatu dalam satu objek**. Lebih rapi, lebih jelas kepemilikannya.

## Konsep Dasar OOP

### Kelas dan Objek

**Kelas** (_class_) adalah cetak biru (blueprint) untuk membuat objek. **Objek** adalah instance (perwujudan konkret) dari kelas.

> **Analogi:** Kelas adalah resep kue. Objek adalah kue yang dibuat dari resep tersebut. Satu resep bisa menghasilkan banyak kue.

```python
class Mahasiswa:
    def __init__(self, nama, nim, jurusan):
        self.nama = nama
        self.nim = nim
        self.jurusan = jurusan
    
    def perkenalan(self):
        return f"Halo, saya {self.nama} dari jurusan {self.jurusan}"

# Membuat objek (instance)
mhs1 = Mahasiswa("Budi", "2024001", "RPL")
mhs2 = Mahasiswa("Siti", "2024002", "TKJ")

print(mhs1.perkenalan())  # Halo, saya Budi dari jurusan RPL
print(mhs2.perkenalan())  # Halo, saya Siti dari jurusan TKJ
```

- `__init__` adalah **constructor** — dipanggil otomatis saat objek dibuat
- `self` merujuk pada objek itu sendiri (mirip `this` di bahasa lain)
- `nama`, `nim`, `jurusan` adalah **attribute** (data objek)
- `perkenalan` adalah **method** (fungsi yang dimiliki objek)

### Attribute vs Method

```python
class Cuaca:
    def __init__(self, kota, suhu):
        self.kota = kota          # attribute
        self.suhu = suhu          # attribute
    
    def status(self):             # method
        if self.suhu > 30:
            return "Panas"
        elif self.suhu < 20:
            return "Dingin"
        return "Sejuk"

cuaca_jkt = Cuaca("Jakarta", 33)
print(f"{cuaca_jkt.kota}: {cuaca_jkt.suhu}°C — {cuaca_jkt.status()}")
```

## Inheritance (Pewarisan)

Inheritance memungkinkan kita membuat kelas baru yang **mewarisi** attribute dan method dari kelas yang sudah ada. Ini menghindari duplikasi kode.

```python
class Scraper:
    """Scraper dasar - bisa digunakan untuk website apa pun"""
    def __init__(self, url, delay=2):
        self.url = url
        self.delay = delay
        self.headers = {"User-Agent": "PythonOOPBot/1.0"}
        self.results = []
    
    def fetch(self):
        import requests
        from time import sleep
        sleep(self.delay)
        response = requests.get(self.url, headers=self.headers)
        response.raise_for_status()
        return response
    
    def save(self, filename):
        import json
        with open(filename, "w") as f:
            json.dump(self.results, f, indent=4)

# Kelas turunan: QuotesScraper mewarisi semua dari Scraper
class QuotesScraper(Scraper):
    """Scraper khusus untuk quotes.toscrape.com"""
    def parse(self):
        from bs4 import BeautifulSoup
        response = self.fetch()
        soup = BeautifulSoup(response.text, "html.parser")
        
        for quote in soup.select(".quote"):
            self.results.append({
                "text": quote.select_one(".text").text,
                "author": quote.select_one(".author").text
            })
        return len(self.results)

# Kelas turunan: BooksScraper — scraper khusus untuk situs buku
class BooksScraper(Scraper):
    def __init__(self, url, delay=2):
        super().__init__(url, delay)  # Panggil constructor parent
        self.max_price = 50.0
    
    def parse(self):
        from bs4 import BeautifulSoup
        response = self.fetch()
        soup = BeautifulSoup(response.text, "html.parser")
        
        for book in soup.select(".product_pod"):
            price_text = book.select_one(".price_color").text
            price = float(price_text.replace("£", ""))
            
            if price <= self.max_price:
                self.results.append({
                    "title": book.select_one("h3 a")["title"],
                    "price": price
                })
        return len(self.results)
```

`QuotesScraper` dan `BooksScraper` **tidak perlu menulis ulang** kode `fetch()` dan `save()` — mereka mewarisinya dari `Scraper`.

## Polymorphism (Polimorfisme)

Polymorphism berarti "banyak bentuk". Method dengan nama yang sama bisa berperilaku berbeda di kelas yang berbeda.

```python
# Menggunakan polymorphism: semua scraper dipanggil dengan cara yang sama
def jalankan_scraper(scraper, output_file):
    """Fungsi ini bisa menerima QuotesScraper ATAU BooksScraper"""
    jumlah = scraper.parse()
    scraper.save(output_file)
    print(f"Scraping selesai: {jumlah} item -> {output_file}")
    return jumlah

# Buat objek dari kelas berbeda
quotes = QuotesScraper("https://quotes.toscrape.com/", delay=1)
books = BooksScraper("https://books.toscrape.com/", delay=1)

# Panggil dengan interface yang sama
jalankan_scraper(quotes, "quotes.json")
jalankan_scraper(books, "books.json")
```

Kedua scraper punya method `parse()` dan `save()`, tapi implementasinya berbeda. Fungsi `jalankan_scraper` tidak perlu tahu detailnya — cukup panggil dengan interface yang sama.

## Abstraction (Abstraksi)

Abstraction menyembunyikan detail implementasi dan hanya menampilkan fungsionalitas esensial. Python mendukung abstraction melalui **abstract base class**:

```python
from abc import ABC, abstractmethod

class APIClient(ABC):
    """Kelas abstrak untuk API client — tidak bisa dibuat objek langsung"""
    
    @abstractmethod
    def get_data(self, endpoint):
        """Semua child class HARUS implementasi method ini"""
        pass
    
    @abstractmethod
    def process(self, data):
        pass

class WeatherClient(APIClient):
    def __init__(self, api_key):
        self.api_key = api_key
        self.base_url = "https://api.openweathermap.org/data/2.5"
    
    def get_data(self, endpoint):
        import requests
        url = f"{self.base_url}/{endpoint}"
        params = {"q": "Jakarta", "appid": self.api_key, "units": "metric"}
        return requests.get(url, params=params).json()
    
    def process(self, data):
        return {
            "kota": data["name"],
            "suhu": data["main"]["temp"],
            "kondisi": data["weather"][0]["description"]
        }

# client = APIClient()  # ERROR! Tidak bisa instansiasi kelas abstrak
weather = WeatherClient("demo_key")
```

Kelas abstrak `APIClient` memaksa semua turunannya untuk mengimplementasikan `get_data` dan `process`. Ini menjamin konsistensi.

## Studi Kasus: Sistem Scraper dengan OOP

Mari buat sistem scraper lengkap yang menggabungkan semua pilar OOP:

```python
from abc import ABC, abstractmethod
import requests
from bs4 import BeautifulSoup
import csv
import json
from time import sleep
from pathlib import Path

# === Kelas Abstrak ===
class BaseScraper(ABC):
    def __init__(self, url, delay=2):
        self.url = url
        self.delay = delay
        self.headers = {"User-Agent": "PythonOOP/1.0"}
        self.results = []
    
    def fetch(self):
        sleep(self.delay)
        response = requests.get(self.url, headers=self.headers)
        response.raise_for_status()
        return BeautifulSoup(response.text, "html.parser")
    
    @abstractmethod
    def parse(self):
        """Implementasi spesifik untuk tiap jenis scraper"""
        pass
    
    def save_json(self, filename):
        Path(filename).parent.mkdir(parents=True, exist_ok=True)
        with open(filename, "w") as f:
            json.dump(self.results, f, indent=4, ensure_ascii=False)
        return filename
    
    def save_csv(self, filename, fieldnames):
        with open(filename, "w", newline="", encoding="utf-8") as f:
            writer = csv.DictWriter(f, fieldnames=fieldnames)
            writer.writeheader()
            writer.writerows(self.results)
        return filename
    
    def report(self):
        return {"total": len(self.results), "url": self.url}

# === Kelas Turunan ===
class QuoteScraper(BaseScraper):
    def parse(self):
        soup = self.fetch()
        for q in soup.select(".quote"):
            self.results.append({
                "text": q.select_one(".text").text,
                "author": q.select_one(".author").text,
                "tags": ", ".join(t.text for t in q.select(".tag"))
            })

class NewsTitleScraper(BaseScraper):
    def parse(self):
        soup = self.fetch()
        for link in soup.select("a[href]"):
            text = link.text.strip()
            href = link.get("href", "")
            if text and len(text) > 20:  # Judul biasanya > 20 karakter
                self.results.append({"title": text, "link": href})

# === Factory Function (pola umum di OOP) ===
def create_scraper(tipe, url):
    scrapers = {
        "quote": QuoteScraper,
        "news": NewsTitleScraper,
    }
    cls = scrapers.get(tipe)
    if cls is None:
        raise ValueError(f"Tipe scraper '{tipe}' tidak dikenal")
    return cls(url)

# === Penggunaan ===
if __name__ == "__main__":
    # Cara pemakaian
    scraper = create_scraper("quote", "https://quotes.toscrape.com/")
    scraper.parse()
    
    report = scraper.report()
    print(f"Total data: {report['total']}")
    print(f"URL sumber: {report['url']}")
    
    scraper.save_csv("hasil/quotes.csv", ["text", "author", "tags"])
    print("Data tersimpan.")
```

## Kelebihan dan Kelemahan OOP

### Kelebihan
- **Modularitas**: Kode terpecah menjadi objek independen
- **Reusability**: Inheritance menghindari duplikasi kode
- **Maintainability**: Perubahan di satu kelas tidak selalu memengaruhi kelas lain
- **Real-world modeling**: Lebih natural untuk merepresentasikan entitas dunia nyata

### Kelemahan
- **Learning curve**: Konsep OOP perlu waktu untuk dipahami
- **Overhead**: Untuk program sangat sederhana, OOP bisa berlebihan
- **Kompleksitas desain**: Perlu merancang hierarki kelas dengan baik

## Kapan Menggunakan OOP?

Gunakan OOP ketika:
- Program memiliki banyak entitas berbeda dengan perilaku mirip (scraper, API client, data processor)
- Kode akan dikembangkan dalam jangka panjang
- Ada beberapa developer yang bekerja bersama
- Kamu ingin membangun library atau tool yang reusable

Tetap gunakan pendekatan fungsional ketika:
- Program sederhana (kurang dari 200 baris)
- Hanya ada satu alur logika
- Membuat skrip sekali pakai

## Kesimpulan

Dalam bab ini kita telah mempelajari tiga pilar OOP:

1. **Inheritance** — Pewarisan attribute/method dari kelas induk ke kelas anak
2. **Polymorphism** — Method dengan nama sama, perilaku berbeda
3. **Abstraction** — Menyembunyikan detail dan hanya menampilkan interface

Study kasus yang kita bangun (sistem scraper dengan OOP) adalah contoh nyata bagaimana OOP digunakan di industri — bukan hanya untuk game, tapi untuk tool produktivitas sesungguhnya.

## Latihan

1. Buat kelas `JsonFileStorage` dan `CsvFileStorage` yang mewarisi dari kelas abstrak `FileStorage`, masing-masing dengan method `save(data, filename)`
2. Tambahkan kelas `WeatherScraper` yang mewarisi `BaseScraper` dan melakukan scraping data cuaca dari website/menggunakan API
3. Buat kelas `ScraperManager` yang bisa menjalankan banyak scraper sekaligus dan menggabungkan hasilnya
4. Terapkan error handling (try/except) di dalam method `fetch()` agar scraper tetap berjalan meski ada request yang gagal
5. Buat sistem plugin sederhana: scraper baru bisa didaftarkan ke `ScraperManager` tanpa mengubah kode manager
