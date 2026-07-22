# Jaringan dan Keamanan Dasar

## Pendahuluan

Memahami cara kerja jaringan komputer sangat penting — bukan hanya untuk membangun aplikasi web, tetapi juga untuk memahami bagaimana data bergerak di internet dan bagaimana melindunginya. Bab ini membahas:

1. **Konsep Jaringan Dasar** — IP, port, protokol TCP/UDP
2. **Socket Programming** — Komunikasi antar komputer menggunakan Python
3. **Network Scanning** — Memetakan host dan layanan di jaringan
4. **Etika dan Keamanan** — Prinsip ethical hacking

> **Peringatan Penting:** Teknik-teknik yang dibahas di bab ini hanya boleh dipraktikkan di lingkungan yang kamu miliki sendiri (komputer pribadi, lab virtual, atau sistem yang memiliki izin tertulis). Memindai atau mengakses sistem tanpa izin adalah **tindakan ilegal** yang dapat berakibat serius.

## Konsep Jaringan Dasar

### Alamat IP

Setiap perangkat yang terhubung ke jaringan memiliki **alamat IP** (Internet Protocol) — seperti alamat rumah untuk komputer.

| Jenis         | Contoh         | Keterangan                                     |
| ------------- | -------------- | ---------------------------------------------- |
| **IPv4**      | `192.168.1.10` | Format paling umum, 32-bit                     |
| **IPv6**      | `2001:db8::1`  | Format baru, 128-bit                           |
| **Localhost** | `127.0.0.1`    | Alamat loopback — menunjuk ke komputer sendiri |

### Port

Port adalah "pintu" di komputer yang digunakan aplikasi untuk berkomunikasi. Setiap layanan mendengarkan di port tertentu:

| Port  | Layanan    | Keterangan            |
| ----- | ---------- | --------------------- |
| 80    | HTTP       | Web server            |
| 443   | HTTPS      | Web server (secure)   |
| 22    | SSH        | Remote access (Linux) |
| 21    | FTP        | Transfer file         |
| 3306  | MySQL      | Database              |
| 5432  | PostgreSQL | Database              |
| 27017 | MongoDB    | Database              |

Komputer memiliki 65.535 port yang tersedia (0-65535).

### TCP vs UDP

| TCP (Transmission Control Protocol) | UDP (User Datagram Protocol)    |
| ----------------------------------- | ------------------------------- |
| Berorientasi koneksi (handshake)    | Tanpa koneksi (fire-and-forget) |
| Data dijamin sampai                 | Data bisa hilang                |
| Lebih lambat                        | Lebih cepat                     |
| Web (HTTP), Email, SSH              | Streaming, game online, DNS     |

## Socket Programming Dasar

**Socket** adalah endpoint komunikasi antara dua program melalui jaringan. Python menyediakan modul `socket` bawaan.

### TCP Client Sederhana

```python
import socket

# Membuat socket TCP
client = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

# Konek ke server
target_host = "example.com"
target_port = 80

client.connect((target_host, target_port))

# Kirim HTTP request
request = "GET / HTTP/1.1\\r\\nHost: example.com\\r\\n\\r\\n"
client.send(request.encode())

# Terima response
response = client.recv(4096)
print(response.decode())

client.close()
```

**Output (sebagian):**

```text
HTTP/1.1 200 OK
Content-Type: text/html; charset=UTF-8
...

<!doctype html>
<html>
...
```

### TCP Server Sederhana

```python
import socket

server = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
server.bind(("0.0.0.0", 9999))  # Dengarkan di semua interface, port 9999
server.listen(5)  # Antrian maksimal 5 koneksi

print("[*] Menunggu koneksi di 0.0.0.0:9999")

while True:
    client, addr = server.accept()
    print(f"[+] Koneksi diterima dari {addr[0]}:{addr[1]}")

    client.send(b"Selamat datang di server Python!\\n")
    client.send(b"Ketik 'exit' untuk keluar.\\n")

    while True:
        data = client.recv(1024)
        if not data:
            break

        pesan = data.decode().strip()
        print(f"[{addr[0]}] {pesan}")

        if pesan.lower() == "exit":
            client.send(b"Selamat tinggal!\\n")
            break

        client.send(f"Server menerima: {pesan}\\n".encode())

    client.close()
    print(f"[-] Koneksi {addr[0]} ditutup")
```

### Port Scanner Sederhana

Port scanner mengecek port mana saja yang terbuka di sebuah host. Ini adalah tools paling dasar dalam network reconnaissance:

```python
import socket
import sys

def scan_port(host, port, timeout=1):
    """Mengecek apakah port tertentu terbuka"""
    try:
        sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
        sock.settimeout(timeout)
        result = sock.connect_ex((host, port))
        sock.close()
        return result == 0  # 0 berarti sukses (port terbuka)
    except socket.gaierror:
        return None  # Hostname tidak valid
    except Exception:
        return False

def scan_range(host, start_port, end_port):
    """Memindai rentang port di host tertentu"""
    print(f"\\nMemindai {host} (port {start_port}-{end_port})...")
    print("-" * 50)

    open_ports = []

    for port in range(start_port, end_port + 1):
        status = scan_port(host, port)
        if status:
            open_ports.append(port)
            print(f"[+] Port {port:5} : TERBUKA")
        elif status is None:
            print(f"[!] Error: Hostname '{host}' tidak valid")
            return

    print("-" * 50)
    print(f"Total port terbuka: {len(open_ports)}")
    return open_ports

if __name__ == "__main__":
    target = sys.argv[1] if len(sys.argv) > 1 else "127.0.0.1"
    scan_range(target, 1, 1024)
```

Jalankan:

```bash
python port_scanner.py 127.0.0.1
```

### Banner Grabbing

Setelah menemukan port yang terbuka, kita bisa mencoba mengambil "banner" — informasi versi layanan yang berjalan:

```python
import socket

def grab_banner(host, port, timeout=3):
    """Mencoba mengambil banner dari layanan di port tertentu"""
    try:
        sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
        sock.settimeout(timeout)
        sock.connect((host, port))

        # Kirim data kosong atau trigger untuk mendapatkan banner
        sock.send(b"HEAD / HTTP/1.0\\r\\n\\r\\n")

        banner = sock.recv(1024)
        sock.close()
        return banner.decode(errors="ignore").strip()
    except Exception as e:
        return f"Error: {e}"

# Contoh penggunaan
host = "example.com"
common_ports = [22, 80, 443, 8080, 8443]

print(f"Banner grabbing untuk {host}:")
for port in common_ports:
    banner = grab_banner(host, port, timeout=2)
    if not banner.startswith("Error"):
        print(f"  Port {port}: {banner[:100]}...")
```

## Subdomain Enumeration

Subdomain enumeration adalah teknik untuk menemukan subdomain dari sebuah domain. Ini berguna untuk memetakan permukaan serangan (attack surface) sebuah organisasi — dan juga untuk memahami scope pengujian.

```python
import requests
import sys

def cek_subdomain(domain, subdomain, timeout=5):
    """Mengecek apakah subdomain valid"""
    url = f"http://{subdomain}.{domain}"
    try:
        response = requests.get(url, timeout=timeout)
        if response.status_code < 500:
            print(f"[+] Ditemukan: {subdomain}.{domain} (status: {response.status_code})")
            return True
    except requests.ConnectionError:
        pass
    except Exception:
        pass
    return False

def enumerate_subdomain(domain, wordlist):
    """Mencoba wordlist subdomain terhadap domain target"""
    print(f"\\nEnumerasi subdomain untuk {domain}")
    print("-" * 50)

    found = 0
    with open(wordlist, "r") as f:
        for line in f:
            sub = line.strip()
            if sub and cek_subdomain(domain, sub):
                found += 1

    print("-" * 50)
    print(f"Total subdomain ditemukan: {found}")

if __name__ == "__main__":
    domain = sys.argv[1]
    wordlist = sys.argv[2] if len(sys.argv) > 2 else "subdomains.txt"
    enumerate_subdomain(domain, wordlist)
```

Isi `subdomains.txt` (contoh):

```text
www
mail
ftp
admin
api
dev
test
staging
blog
shop
```

## DNS Lookup dengan Python

```python
import socket

def dns_lookup(domain):
    """Melakukan lookup DNS untuk domain"""
    print(f"\\nDNS Lookup: {domain}")
    print("-" * 40)

    try:
        # Mendapatkan alamat IP
        ip = socket.gethostbyname(domain)
        print(f"  IPv4      : {ip}")

        # Mendapatkan semua IP (IPv4)
        ips = socket.gethostbyname_ex(domain)
        print(f"  Hostname  : {ips[0]}")
        print(f"  Aliases   : {', '.join(ips[1]) if ips[1] else '(tidak ada)'}")
        print(f"  Semua IP  : {', '.join(ips[2])}")

        # Mendapatkan FQDN dari IP (reverse lookup)
        hostname = socket.gethostbyaddr(ip)
        print(f"  Reverse   : {hostname[0]}")

    except socket.gaierror:
        print(f"  Error: Tidak bisa resolve {domain}")
    except Exception as e:
        print(f"  Error: {e}")

dns_lookup("google.com")
```

## Prinsip Keamanan Dasar

### CIA Triad (Tiga Pilar Keamanan)

| Pilar               | Arti         | Contoh Implementasi                 |
| ------------------- | ------------ | ----------------------------------- |
| **Confidentiality** | Kerahasiaan  | Enkripsi data, access control       |
| **Integrity**       | Keutuhan     | Hash, digital signature             |
| **Availability**    | Ketersediaan | Backup, redundansi, DDoS protection |

### Password Hashing

Jangan pernah menyimpan password dalam bentuk plaintext. Gunakan hashing:

```python
import hashlib

# Hashing sederhana dengan SHA-256 (untuk belajar, BUKAN untuk production)
password = "rahasiaku123"
hashed = hashlib.sha256(password.encode()).hexdigest()

print(f"Password plain  : {password}")
print(f"Password hash   : {hashed}")
```

**Untuk production, gunakan library khusus** seperti `bcrypt`:

```python
# pip install bcrypt
import bcrypt

password = b"super_secret_password"

# Hash password
hashed = bcrypt.hashpw(password, bcrypt.gensalt())
print(f"Hash: {hashed}")

# Verifikasi password
if bcrypt.checkpw(password, hashed):
    print("Password benar!")
else:
    print("Password salah!")
```

### Menyimpan Konfigurasi dengan Aman

API key, password database, dan kredensial lainnya harus **disimpan terpisah dari kode**:

```python
# File .env (JANGAN PERNAH commit ke Git!)
# OPENAI_API_KEY=sk-xxxxxxxxxxxxxxxxxxxx
# DB_PASSWORD=rahasia_super_aman

import os
from dotenv import load_dotenv  # pip install python-dotenv

load_dotenv()

api_key = os.getenv("OPENAI_API_KEY")
db_pass = os.getenv("DB_PASSWORD")

if not api_key:
    print("PERINGATAN: API key tidak ditemukan!")
```

### Checklist Etika Keamanan

Sebelum melakukan pengujian keamanan:

- [x] Hanya menguji sistem milik sendiri
- [x] Atau sistem yang sudah mendapat izin tertulis
- [ ] Tidak merusak atau mengubah data tanpa izin
- [ ] Melaporkan temuan dengan bertanggung jawab
- [ ] Memahami hukum yang berlaku di wilayah kamu

## Kesimpulan

Dalam bab ini, kita telah mempelajari:

1. **Konsep jaringan** — IP, port, TCP/UDP sebagai fondasi komunikasi internet
2. **Socket programming** — Komunikasi client-server dengan Python
3. **Port scanning** — Memetakan layanan yang berjalan di host
4. **Banner grabbing** — Mengidentifikasi versi layanan
5. **Subdomain enumeration** — Memetakan permukaan domain
6. **Prinsip keamanan** — CIA Triad, password hashing, penyimpanan kredensial

Semua konsep ini adalah fondasi untuk memahami bagaimana aplikasi berbicara satu sama lain di internet — dan bagaimana melindunginya.

## Latihan

1. Buat TCP server yang bisa menerima banyak client sekaligus (gunakan `threading` untuk menangani tiap koneksi di thread terpisah)
2. Modifikasi port scanner agar bisa memindai banyak host sekaligus dan menyimpan hasilnya ke file JSON
3. Buat program "network monitor" sederhana yang mengecek apakah host tertentu online (menggunakan ping via `subprocess` atau `socket`)
4. Riset tentang HTTPS dan TLS — catat perbedaannya dengan HTTP biasa dalam 1 paragraf
5. Implementasikan file `.env` di salah satu program yang sudah kamu buat sebelumnya (misal File Organizer) untuk menyimpan konfigurasi
