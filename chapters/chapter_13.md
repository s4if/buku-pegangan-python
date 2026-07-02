# Integrasi Fungsi, Struktur Data, dan File I/O dalam Python

## Pendahuluan

Pada bab ini, kita akan melihat bagaimana sebuah program dapat berkembang dari skrip sederhana menjadi tool yang terstruktur dan mudah dikembangkan. Proses ini disebut **refactoring** (merapikan kode tanpa mengubah fungsionalitas) dan **evolusi kode**.

Kita akan membangun sebuah **File Organizer** — tool CLI yang mengorganisir file-file di sebuah folder berdasarkan jenisnya. Ini adalah kasus nyata yang sering dibutuhkan: memisahkan gambar, dokumen, video, dan file lainnya ke dalam subfolder masing-masing.

Melalui proses ini, kamu akan melihat bagaimana fungsi, struktur kontrol, struktur data, dan file I/O terintegrasi dalam satu program nyata.

## Langkah 1: Versi Dasar File Organizer

**Tujuan:** Membuat skrip sederhana yang memindahkan file berdasarkan ekstensi.

**Kode:**

```python
import os
import shutil
from pathlib import Path

# Folder target
folder = Path("downloads")
folder.mkdir(exist_ok=True)

# Kategori file
ekstensi_gambar = ['.jpg', '.jpeg', '.png', '.gif', '.bmp']
ekstensi_dokumen = ['.pdf', '.doc', '.docx', '.txt', '.xlsx']
ekstensi_video = ['.mp4', '.mkv', '.avi', '.mov']

# Proses setiap file
for item in folder.iterdir():
    if item.is_file():
        ekstensi = item.suffix.lower()
        
        if ekstensi in ekstensi_gambar:
            target = folder / "gambar"
            target.mkdir(exist_ok=True)
            shutil.move(str(item), str(target / item.name))
            print(f"  [GAMBAR] {item.name}")
            
        elif ekstensi in ekstensi_dokumen:
            target = folder / "dokumen"
            target.mkdir(exist_ok=True)
            shutil.move(str(item), str(target / item.name))
            print(f"  [DOKUMEN] {item.name}")
            
        elif ekstensi in ekstensi_video:
            target = folder / "video"
            target.mkdir(exist_ok=True)
            shutil.move(str(item), str(target / item.name))
            print(f"  [VIDEO] {item.name}")
            
        else:
            target = folder / "lainnya"
            target.mkdir(exist_ok=True)
            shutil.move(str(item), str(target / item.name))
            print(f"  [LAINNYA] {item.name}")

print("\\nOrganisasi selesai!")
```

**Penjelasan:**

Kode di atas berfungsi, tapi memiliki beberapa masalah:
1. **Duplikasi kode** — logika pemindahan file ditulis berulang untuk tiap kategori
2. **Sulit menambah kategori baru** — harus menambah blok `elif` baru
3. **Kategori hard-coded** — ekstensi ditulis langsung di kode

Mari kita rapikan.

## Langkah 2: Refactoring dengan Fungsi

**Tujuan:** Memecah kode menjadi fungsi-fungsi yang jelas tanggung jawabnya.

**Kode:**

```python
import shutil
from pathlib import Path

# Kategori file (sekarang dalam bentuk dictionary)
KATEGORI = {
    "gambar": ['.jpg', '.jpeg', '.png', '.gif', '.bmp'],
    "dokumen": ['.pdf', '.doc', '.docx', '.txt', '.xlsx', '.pptx'],
    "video": ['.mp4', '.mkv', '.avi', '.mov'],
    "musik": ['.mp3', '.wav', '.flac', '.aac'],
    "coding": ['.py', '.js', '.html', '.css', '.json', '.csv'],
}

def dapatkan_kategori(ekstensi):
    """Mencari kategori berdasarkan ekstensi file"""
    for kategori, ekstensi_list in KATEGORI.items():
        if ekstensi in ekstensi_list:
            return kategori
    return "lainnya"

def pindahkan_file(file_path, folder_tujuan, kategori):
    """Memindahkan file ke folder kategori-nya"""
    target_folder = folder_tujuan / kategori
    target_folder.mkdir(exist_ok=True)
    shutil.move(str(file_path), str(target_folder / file_path.name))
    return kategori

def organisasi_folder(folder_path):
    """Mengorganisir semua file dalam folder"""
    folder = Path(folder_path)
    
    if not folder.exists():
        print(f"Error: Folder '{folder_path}' tidak ditemukan.")
        return
    
    statistik = {}
    total = 0
    
    for item in folder.iterdir():
        if item.is_file():
            ekstensi = item.suffix.lower()
            kategori = dapatkan_kategori(ekstensi)
            pindahkan_file(item, folder, kategori)
            
            statistik[kategori] = statistik.get(kategori, 0) + 1
            total += 1
    
    return statistik, total

def tampilkan_laporan(statistik, total):
    """Menampilkan laporan hasil organisasi"""
    print("\\n=== LAPORAN ORGANISASI FILE ===")
    print(f"Total file diproses: {total}")
    print("-" * 30)
    for kategori, jumlah in sorted(statistik.items()):
        print(f"  {kategori:12} : {jumlah:3} file")
    print("=" * 35)

# Main
def main():
    folder_target = input("Masukkan path folder: ").strip()
    hasil = organisasi_folder(folder_target)
    
    if hasil:
        statistik, total = hasil
        tampilkan_laporan(statistik, total)
        print("\\nOrganisasi selesai!")

if __name__ == "__main__":
    main()
```

**Penjelasan 'Bagaimana' dan 'Mengapa':**

- **Fungsi `dapatkan_kategori`**: Bertugas satu hal — menerjemahkan ekstensi ke nama kategori. Menggunakan dictionary `KATEGORI` yang mudah diperluas.
- **Fungsi `pindahkan_file`**: Bertanggung jawab memindahkan satu file. Menerima parameter sehingga bisa digunakan ulang.
- **Fungsi `organisasi_folder`**: Mengatur alur utama — iterasi file, cek kategori, pindahkan, catat statistik. Hasilnya dikembalikan sebagai data, bukan langsung dicetak.
- **Fungsi `tampilkan_laporan`**: Memisahkan logika tampilan dari logika pemrosesan.
- **Prinsip DRY**: Tidak ada lagi kode `shutil.move` yang berulang-ulang.

**Output yang diharapkan:**

```text
Masukkan path folder: downloads

=== LAPORAN ORGANISASI FILE ===
Total file diproses: 15
------------------------------
  coding       :   3 file
  dokumen      :   5 file
  gambar       :   4 file
  lainnya      :   1 file
  video        :   2 file
===================================

Organisasi selesai!
```

## Langkah 3: Evolusi — Menambahkan Fitur Preview dan Konfirmasi

**Tujuan:** Menambahkan fitur preview (melihat file yang akan dipindahkan) dan konfirmasi pengguna sebelum eksekusi.

**Kode:**

```python
import shutil
from pathlib import Path
import argparse

KATEGORI = {
    "gambar": ['.jpg', '.jpeg', '.png', '.gif', '.bmp', '.svg'],
    "dokumen": ['.pdf', '.doc', '.docx', '.txt', '.xlsx', '.pptx'],
    "video": ['.mp4', '.mkv', '.avi', '.mov', '.webm'],
    "musik": ['.mp3', '.wav', '.flac', '.aac', '.ogg'],
    "coding": ['.py', '.js', '.html', '.css', '.json', '.csv', '.md'],
    "arsip": ['.zip', '.rar', '.7z', '.tar', '.gz'],
}

def dapatkan_kategori(ekstensi):
    for kategori, ekstensi_list in KATEGORI.items():
        if ekstensi in ekstensi_list:
            return kategori
    return "lainnya"

def preview_organisasi(folder_path):
    """Melihat file mana saja yang akan dipindahkan"""
    folder = Path(folder_path)
    if not folder.exists():
        print(f"Error: Folder '{folder_path}' tidak ditemukan.")
        return None
    
    rencana = {}
    for item in folder.iterdir():
        if item.is_file():
            ekstensi = item.suffix.lower()
            kategori = dapatkan_kategori(ekstensi)
            if kategori not in rencana:
                rencana[kategori] = []
            rencana[kategori].append(item.name)
    
    print("\\n=== RENCANA ORGANISASI ===")
    for kategori in sorted(rencana.keys()):
        print(f"\\n[DIR] {kategori}/")
        for nama in rencana[kategori]:
            print(f"   ↳ {nama}")
    
    total = sum(len(files) for files in rencana.values())
    print(f"\\nTotal: {total} file akan dipindahkan.")
    return rencana

def eksekusi_organisasi(folder_path):
    """Menjalankan pemindahan file"""
    folder = Path(folder_path)
    statistik = {}
    
    for item in folder.iterdir():
        if item.is_file():
            ekstensi = item.suffix.lower()
            kategori = dapatkan_kategori(ekstensi)
            
            target_folder = folder / kategori
            target_folder.mkdir(exist_ok=True)
            shutil.move(str(item), str(target_folder / item.name))
            
            statistik[kategori] = statistik.get(kategori, 0) + 1
    
    return statistik

def tampilkan_laporan(statistik):
    total = sum(statistik.values())
    print("\\n=== HASIL ORGANISASI ===")
    for kategori, jumlah in sorted(statistik.items()):
        print(f"  {kategori:12} : {jumlah:3} file dipindahkan")
    print(f"  {'TOTAL':12} : {total:3} file")

def main():
    parser = argparse.ArgumentParser(description="File Organizer - Atur file berdasarkan jenisnya")
    parser.add_argument("folder", help="Path folder yang akan diorganisir")
    parser.add_argument("-y", "--yes", action="store_true", help="Langsung eksekusi tanpa konfirmasi")
    args = parser.parse_args()
    
    rencana = preview_organisasi(args.folder)
    if rencana is None:
        return
    
    if args.yes:
        statistik = eksekusi_organisasi(args.folder)
        tampilkan_laporan(statistik)
    else:
        konfirmasi = input("\\nLanjutkan pemindahan? (y/n): ").strip().lower()
        if konfirmasi == 'y':
            statistik = eksekusi_organisasi(args.folder)
            tampilkan_laporan(statistik)
        else:
            print("Operasi dibatalkan.")

if __name__ == "__main__":
    main()
```

**Contoh menjalankan di terminal:**

```bash
python organizer.py downloads
```

```text
=== RENCANA ORGANISASI ===

[DIR] coding/
   ↳ main.py
   ↳ config.json
   ↳ README.md

[DIR] dokumen/
   ↳ laporan.docx
   ↳ presentasi.pptx
   ↳ catatan.txt

[DIR] gambar/
   ↳ foto_profil.jpg
   ↳ logo.png

Total: 8 file akan dipindahkan.

Lanjutkan pemindahan? (y/n): y

=== HASIL ORGANISASI ===
  coding       :   3 file dipindahkan
  dokumen      :   3 file dipindahkan
  gambar       :   2 file dipindahkan
  TOTAL        :   8 file
```

Atau langsung eksekusi tanpa konfirmasi:

```bash
python organizer.py downloads -y
```

## Pelajaran dari Evolusi Kode

1. **Langkah 1 (Dasar):** Kode berfungsi tapi tidak modular. Duplikasi di mana-mana dan sulit dikembangkan.

2. **Langkah 2 (Refactoring):** Fungsi-fungsi dibuat dengan tanggung jawab yang jelas. Kategori dipindahkan ke dictionary sehingga mudah diperluas. Fungsi `pindahkan_file` dan `dapatkan_kategori` bisa digunakan ulang. Statistik dikembalikan sebagai data, bukan langsung dicetak — ini penting untuk fleksibilitas.

3. **Langkah 3 (Evolusi):** Fitur baru (preview dan konfirmasi) ditambahkan tanpa mengubah fungsi inti yang sudah ada. Program sekarang bisa dipanggil dari command line dengan argumen — lebih profesional.

**Prinsip penting yang dipelajari:**
- **Pisahkan logika dari tampilan**: Fungsi inti mengembalikan data, fungsi terpisah menangani output
- **Gunakan struktur data yang tepat**: Dictionary memudahkan mapping ekstensi → kategori
- **Gunakan library bawaan**: `argparse`, `pathlib`, `shutil` — semuanya sudah tersedia tanpa install
- **Mulai sederhana, lalu refactor**: Bangun dulu yang berfungsi, rapikan setelahnya

## Keterbatasan untuk Pengembangan Lebih Lanjut

Tool ini sudah berfungsi baik, tetapi masih bisa dikembangkan:

1. **Membaca konfigurasi dari file eksternal** — Misal `kategori.json` yang bisa diedit tanpa mengubah kode
2. **Mendukung nested folder** — Memproses file di subfolder
3. **Undo operasi** — Menyimpan log pemindahan sehingga bisa dikembalikan
4. **Menggunakan OOP** — Membungkus logika ke dalam kelas `FileOrganizer`

Poin-poin di atas akan dieksplorasi di bab-bab selanjutnya saat kita mempelajari OOP.

## Ringkasan

Dalam bab ini, kita telah melihat bagaimana sebuah tool CLI nyata (File Organizer) dibangun dan dievolusi:

1. Dari kode prosedural sederhana
2. Menjadi kode modular dengan fungsi
3. Hingga tool CLI lengkap dengan argumen dan fitur preview

Pola pengembangan ini — mulai sederhana → refactor → tambah fitur — adalah cara kerja profesional di industri. Dengan fondasi fungsi, struktur data, dan file I/O yang sudah kita kuasai, kita siap melangkah ke topik yang lebih kompleks.

## Latihan

1. Tambahkan dukungan untuk `--dry-run` — menampilkan rencana tanpa benar-benar memindahkan file
2. Modifikasi agar bisa membaca kategori dari file konfigurasi JSON eksternal
3. Tambahkan fitur log: simpan riwayat pemindahan ke file `organizer.log`
4. Buat agar tool bisa memproses file di subfolder secara rekursif
5. Tambahkan opsi `--undo` yang membaca file log dan mengembalikan file ke posisi semula
