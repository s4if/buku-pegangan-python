# File, Path, dan Command-Line Dasar

## Pendahuluan

Sejauh ini, semua program yang kita buat hanya berinteraksi dengan pengguna melalui `input()` dan `print()`. Data yang dimasukkan hilang begitu program selesai dijalankan. Di dunia nyata, program perlu menyimpan data secara permanen ke **file**, membaca data dari file yang sudah ada, dan berinteraksi dengan sistem operasi (seperti mengecek folder, membuat direktori, atau menjalankan perintah sistem).

Bab ini akan membahas tiga kemampuan dasar yang menjadi fondasi untuk scripting, scraping, dan automation:

1. **File I/O** — membaca dan menulis file teks
2. **Path handling** — bekerja dengan path file dan folder
3. **CLI arguments** — menerima argumen dari command line

## Membaca dan Menulis File Teks

Python menyediakan fungsi `open()` untuk membuka file. Fungsi ini mengembalikan sebuah **file object** yang bisa digunakan untuk membaca atau menulis.

### Membaca Seluruh Isi File

```python
file = open("data.txt", "r")  # "r" = mode read (baca)
isi = file.read()
file.close()
print(isi)
```

**Penjelasan:**

- `open("data.txt", "r")` membuka file `data.txt` dalam mode baca (`r` = read)
- `.read()` membaca seluruh isi file menjadi satu string
- `.close()` menutup file — **penting** agar resource sistem dibebaskan
- Jika file tidak ditemukan, Python akan menampilkan `FileNotFoundError`

### Membaca File Baris per Baris

```python
file = open("data.txt", "r")
for baris in file:
    print(baris.strip())  # .strip() menghapus newline di akhir
file.close()
```

Membaca baris per baris lebih hemat memori untuk file berukuran besar karena tidak memuat seluruh file sekaligus.

### Menulis ke File

```python
file = open("output.txt", "w")  # "w" = mode write (tulis)
file.write("Baris pertama\\n")
file.write("Baris kedua\\n")
file.close()
```

**Penjelasan:**

- Mode `"w"` akan **menimpa** file jika sudah ada, atau membuat file baru jika belum ada
- `.write()` menulis string ke file (tidak otomatis menambah newline)
- Mode lain: `"a"` (append — menambah di akhir tanpa menimpa)

### Menggunakan `with` (Context Manager)

Cara yang lebih aman dan direkomendasikan untuk bekerja dengan file adalah menggunakan statement `with`. Dengan `with`, file otomatis ditutup bahkan jika terjadi error:

```python
with open("data.txt", "r") as file:
    isi = file.read()
    print(isi)
# File otomatis tertutup di sini — tidak perlu .close()
```

```python
# Membaca baris per baris dengan with
with open("data.txt", "r") as file:
    for nomor, baris in enumerate(file, start=1):
        print(f"Baris {nomor}: {baris.strip()}")
```

**Output (contoh jika file berisi 3 baris):**

```text
Baris 1: Halo dunia
Baris 2: Belajar Python
Baris 3: Sangat menyenangkan
```

## Bekerja dengan JSON

**JSON** (_JavaScript Object Notation_) adalah format pertukaran data yang sangat populer. JSON sangat mirip dengan dictionary di Python, sehingga mudah digunakan.

### Menyimpan Data ke JSON

```python
import json

data = {
    "nama": "Budi",
    "usia": 17,
    "hobi": ["membaca", "coding", "sepak bola"]
}

with open("data.json", "w") as file:
    json.dump(data, file, indent=4)

print("Data berhasil disimpan ke data.json")
```

**Output (isi file `data.json`):**

```json
{
    "nama": "Budi",
    "usia": 17,
    "hobi": [
        "membaca",
        "coding",
        "sepak bola"
    ]
}
```

Parameter `indent=4` membuat file JSON rapi dan mudah dibaca manusia.

### Membaca Data dari JSON

```python
import json

with open("data.json", "r") as file:
    data = json.load(file)

print(f"Nama: {data['nama']}")
print(f"Usia: {data['usia']}")
print(f"Hobi: {', '.join(data['hobi'])}")
```

**Output:**

```text
Nama: Budi
Usia: 17
Hobi: membaca, coding, sepak bola
```

`json.load()` mengubah string JSON menjadi dictionary Python, siap untuk diproses.

## Bekerja dengan CSV

**CSV** (_Comma-Separated Values_) adalah format tabular sederhana yang sering digunakan untuk spreadsheet dan data export. Python memiliki modul `csv` bawaan.

### Menulis CSV

```python
import csv

data = [
    ["Nama", "Kelas", "Nilai"],
    ["Budi", "10 TKJ", 85],
    ["Siti", "10 MM", 92],
    ["Andi", "10 RPL", 78],
]

with open("siswa.csv", "w", newline="") as file:
    writer = csv.writer(file)
    for baris in data:
        writer.writerow(baris)

print("Data berhasil ditulis ke siswa.csv")
```

### Membaca CSV

```python
import csv

with open("siswa.csv", "r") as file:
    reader = csv.reader(file)
    for baris in reader:
        print(f"{baris[0]:10} | {baris[1]:10} | {baris[2]:5}")
```

**Output:**

```text
Nama       | Kelas      | Nilai
Budi       | 10 TKJ     | 85
Siti       | 10 MM      | 92
Andi       | 10 RPL     | 78
```

### Membaca CSV sebagai Dictionary

Cara ini lebih mudah dibaca karena tiap kolom diakses berdasarkan nama header:

```python
import csv

with open("siswa.csv", "r") as file:
    reader = csv.DictReader(file)
    for row in reader:
        print(f"{row['Nama']} dari kelas {row['Kelas']} mendapat nilai {row['Nilai']}")
```

## Bekerja dengan Path dan Folder

Modul `pathlib` (tersedia sejak Python 3.4) adalah cara modern untuk menangani path file dan folder.

### Cek Keberadaan File atau Folder

```python
from pathlib import Path

# Cek apakah file ada
if Path("data.txt").exists():
    print("File data.txt ditemukan!")
else:
    print("File data.txt tidak ditemukan.")

# Cek apakah folder ada
if Path("hasil").exists():
    print("Folder 'hasil' sudah ada.")
else:
    print("Folder 'hasil' belum ada.")
```

### Membuat Folder

```python
from pathlib import Path

Path("hasil_scraping").mkdir(exist_ok=True)
print("Folder hasil_scraping siap digunakan.")
```

Parameter `exist_ok=True` mencegah error jika folder sudah ada.

### Menelusuri Isi Folder

```python
from pathlib import Path

folder = Path(".")
print("Isi folder saat ini:")
for item in folder.iterdir():
    tipe = "Folder" if item.is_dir() else "File"
    print(f"  [{tipe}] {item.name}")
```

### Menggabungkan Path

```python
from pathlib import Path

folder = Path("hasil_scraping")
file = folder / "data.json"  # Path digabung otomatis

print(file)  # Output: hasil_scraping/data.json

# Menulis ke path hasil gabungan
import json
data = {"status": "sukses"}
with open(file, "w") as f:
    json.dump(data, f, indent=4)
```

## Menerima Argumen dari Command Line

Program Python bisa menerima argumen langsung dari command line melalui `sys.argv`. Ini sangat berguna untuk membuat tool yang fleksibel tanpa harus menggunakan `input()`.

### sys.argv Dasar

Buat file `tool.py`:

```python
import sys

print(f"Jumlah argumen: {len(sys.argv)}")
print(f"Argumen: {sys.argv}")

if len(sys.argv) >= 2:
    print(f"Nama file: {sys.argv[0]}")
    for i, arg in enumerate(sys.argv[1:], start=1):
        print(f"  Argumen ke-{i}: {arg}")
```

Jalankan dari terminal:

```bash
python tool.py halo dunia 123
```

**Output:**

```text
Jumlah argumen: 4
Argumen: ['tool.py', 'halo', 'dunia', '123']
Nama file: tool.py
  Argumen ke-1: halo
  Argumen ke-2: dunia
  Argumen ke-3: 123
```

### Studi Kasus: File Reader Sederhana

Mari gabungkan semua yang sudah dipelajari untuk membuat program yang membaca dan menampilkan file dari command line:

```python
import sys
from pathlib import Path

def baca_file(nama_file):
    path = Path(nama_file)
    
    if not path.exists():
        print(f"Error: File '{nama_file}' tidak ditemukan.")
        return
    
    if not path.is_file():
        print(f"Error: '{nama_file}' bukan sebuah file.")
        return
    
    print(f"=== Isi file: {nama_file} ===")
    with open(path, "r") as f:
        for nomor, baris in enumerate(f, start=1):
            print(f"{nomor:4} | {baris.rstrip()}")

# Main
if __name__ == "__main__":
    if len(sys.argv) < 2:
        print("Cara pakai: python baca_file.py <nama_file>")
        print("Contoh  : python baca_file.py data.txt")
    else:
        baca_file(sys.argv[1])
```

**Cara pakai di terminal:**

```bash
python baca_file.py data.txt
```

## Studi Kasus: Manajer Tugas Sederhana

Mari kita buat program manajer tugas yang menyimpan data ke file JSON, menggabungkan konsep file I/O, JSON, dan menu CLI yang sudah dipelajari:

```python
import json
from pathlib import Path

FILE_TUGAS = "tugas.json"

def muat_tugas():
    """Membaca daftar tugas dari file JSON"""
    if Path(FILE_TUGAS).exists():
        with open(FILE_TUGAS, "r") as f:
            return json.load(f)
    return []

def simpan_tugas(tugas_list):
    """Menyimpan daftar tugas ke file JSON"""
    with open(FILE_TUGAS, "w") as f:
        json.dump(tugas_list, f, indent=4)

def main():
    tugas_list = muat_tugas()
    
    while True:
        print("\\n=== MANAJER TUGAS ===")
        print("1. Lihat semua tugas")
        print("2. Tambah tugas baru")
        print("3. Tandai tugas selesai")
        print("4. Hapus tugas")
        print("5. Keluar")
        
        pilihan = input("Pilih menu (1-5): ")
        
        if pilihan == "1":
            if not tugas_list:
                print(">> Belum ada tugas.")
            else:
                for i, t in enumerate(tugas_list, start=1):
                    status = "[✓]" if t.get("selesai") else "[ ]"
                    print(f"  {i}. {status} {t['nama']}")
        
        elif pilihan == "2":
            nama = input(">> Nama tugas: ")
            tugas_list.append({"nama": nama, "selesai": False})
            simpan_tugas(tugas_list)
            print(f">> Tugas '{nama}' ditambahkan!")
        
        elif pilihan == "3":
            if not tugas_list:
                print(">> Belum ada tugas.")
                continue
            for i, t in enumerate(tugas_list, start=1):
                status = "[✓]" if t.get("selesai") else "[ ]"
                print(f"  {i}. {status} {t['nama']}")
            no = int(input(">> Nomor tugas yang selesai: "))
            if 1 <= no <= len(tugas_list):
                tugas_list[no-1]["selesai"] = True
                simpan_tugas(tugas_list)
                print(">> Tugas ditandai selesai!")
        
        elif pilihan == "4":
            if not tugas_list:
                print(">> Belum ada tugas.")
                continue
            for i, t in enumerate(tugas_list, start=1):
                print(f"  {i}. {t['nama']}")
            no = int(input(">> Nomor tugas yang dihapus: "))
            if 1 <= no <= len(tugas_list):
                dihapus = tugas_list.pop(no-1)
                simpan_tugas(tugas_list)
                print(f">> Tugas '{dihapus['nama']}' dihapus!")
        
        elif pilihan == "5":
            print(">> Sampai jumpa!")
            break
        
        else:
            print(">> Pilihan tidak valid!")

if __name__ == "__main__":
    main()
```

Program ini menyimpan data tugas ke `tugas.json` sehingga data tetap ada meskipun program sudah ditutup.

## Kesimpulan

Dalam bab ini, kita telah mempelajari tiga kemampuan penting:

1. **File I/O** — Membaca dan menulis file teks menggunakan `open()`, `with`, dan berbagai mode (`r`, `w`, `a`)
2. **Format data** — Bekerja dengan JSON (`json.dump`/`json.load`) dan CSV (`csv.writer`/`csv.reader`) untuk menyimpan dan membaca data terstruktur
3. **Path & folder** — Menggunakan `pathlib` untuk mengecek, membuat, dan menelusuri file dan folder
4. **CLI arguments** — Menerima argumen dari command line dengan `sys.argv` untuk membuat tool yang fleksibel

Kemampuan ini adalah fondasi untuk automation, scripting, scraping, dan hampir semua aplikasi Python di dunia nyata.

> **Loncat ke depan:** File JSON dan CSV cocok untuk data kecil. Ketika data bertambah banyak, saling berhubungan, atau perlu dicari dengan cepat, kita akan beralih ke **basis data relasional** — lihat **Bab 19** tentang SQLite dan SQL.

## Latihan

1. Buat program yang membaca file teks dan menghitung jumlah kata, jumlah baris, dan jumlah karakter di dalamnya
2. Buat program yang meminta data siswa (nama, kelas, nilai) dan menyimpannya ke file CSV, lalu bisa dibaca kembali
3. Buat program CLI yang menerima nama folder sebagai argumen dan menampilkan daftar semua file di dalam folder tersebut beserta ukurannya
4. Modifikasi program Manajer Tugas di atas agar bisa menyimpan tanggal deadline untuk setiap tugas
5. Buat program "catatan harian" sederhana yang menyimpan catatan per tanggal dalam format JSON
