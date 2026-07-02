# Proyek Akhir: CLI Chatbot dengan Memory

## Selamat!

Kamu sudah menempuh perjalanan panjang — dari konsep dasar computational thinking, variabel dan tipe data, hingga web scraping, API, dan integrasi AI. Sekarang saatnya menggabungkan semua skill tersebut dalam satu proyek besar.

Proyek akhir ini adalah **CLI Chatbot dengan Memory** — sebuah tool chat interaktif yang:
1. Mengakses LLM lokal (llama.cpp dari Bab 19)
2. Mendukung percakapan multi-turn dengan riwayat penuh
3. Menyimpan dan memuat sesi chat ke file JSON
4. Mencari keyword di riwayat percakapan
5. Mengekspor sesi ke file teks yang mudah dibaca

> **Mengapa proyek ini?** Chat adalah tugas paling dasar dan paling cocok untuk LLM berukuran 2B–9B. Output konsisten, bisa didemonstrasikan langsung di kelas, dan konsep yang dipelajari langsung bisa dipakai untuk use-case nyata.

## Arsitektur Proyek

```text
chatbot/
├── main.py              # Entry point CLI (argparse + subcommands)
├── ai_client.py         # Komunikasi dengan llama.cpp
├── chat_manager.py      # Manajemen state percakapan
├── storage.py           # Simpan/muat sesi ke JSON
├── reporter.py          # Tampilan di terminal
├── requirements.txt     # Daftar library
└── sessions/            # Folder hasil simpan sesi
    └── *.json
```

Kita akan membangunnya modul per modul.

## Langkah 1: `ai_client.py` — Komunikasi dengan LLM

Modul ini menghubungkan aplikasi ke llama.cpp server yang sudah berjalan di `localhost:8080` (lihat Bab 19 untuk setup).

```python
"""Modul AI client - komunikasi dengan llama.cpp server"""
from openai import OpenAI

class ChatAI:
    def __init__(self, base_url="http://localhost:8080/v1", temperature=0.7, max_tokens=500):
        self.client = OpenAI(
            base_url=base_url,
            api_key="not-needed"
        )
        self.temperature = temperature
        self.max_tokens = max_tokens

    def chat(self, messages):
        """Kirim riwayat percakapan, terima respons AI"""
        response = self.client.chat.completions.create(
            messages=messages,
            temperature=self.temperature,
            max_tokens=self.max_tokens
        )

        return {
            "teks": response.choices[0].message.content,
            "tokens": response.usage.total_tokens
        }
```

**Penjelasan:**
- `base_url` mengarah ke llama.cpp server lokal
- Method `chat()` menerima list `messages` (format OpenAI) dan mengembalikan teks + statistik token
- `temperature` dan `max_tokens` bisa dikustomisasi per instance

## Langkah 2: `chat_manager.py` — Manajemen Sesi Chat

Modul ini mengelola **state** percakapan: system prompt, riwayat pesan, dan operasi chat.

```python
"""Modul chat manager - mengelola sesi percakapan"""
from datetime import datetime

class ChatSession:
    def __init__(self, system_prompt=None, judul=None):
        self.judul = judul or "Chat"
        self.dibuat = datetime.now().isoformat()
        self.riwayat = []

        if system_prompt:
            self.riwayat.append({"role": "system", "content": system_prompt})

    def kirim_pesan(self, ai_client, teks_user):
        """Kirim pesan user, dapatkan respons AI, simpan ke riwayat"""
        self.riwayat.append({"role": "user", "content": teks_user})

        hasil = ai_client.chat(self.riwayat)

        self.riwayat.append({"role": "assistant", "content": hasil["teks"]})
        return hasil

    def jumlah_pesan(self):
        """Hitung jumlah giliran percakapan (1 giliran = user + ai)"""
        pesan_user = [m for m in self.riwayat if m["role"] == "user"]
        return len(pesan_user)

    def to_dict(self):
        """Ekspor sesi ke dictionary (untuk disimpan ke JSON)"""
        return {
            "judul": self.judul,
            "dibuat": self.dibuat,
            "riwayat": self.riwayat
        }

    @classmethod
    def from_dict(cls, data):
        """Buat ulang sesi dari dictionary (dimuat dari JSON)"""
        sesi = cls(judul=data["judul"])
        sesi.dibuat = data.get("dibuat", "")
        sesi.riwayat = data.get("riwayat", [])
        return sesi
```

**Penjelasan:**
- `riwayat` adalah list of dict dengan format `{"role": ..., "content": ...}` — format standar OpenAI
- `kirim_pesan()` menambahkan pesan user, memanggil AI, lalu menyimpan jawaban
- `to_dict()` / `from_dict()` digunakan untuk serialisasi ke/dari JSON
- `@classmethod` memungkinkan kita membuat instance dari data yang dimuat

## Langkah 3: `storage.py` — Persistensi Sesi

Modul ini menangani penyimpanan sesi ke file JSON dan operasi pencarian.

```python
"""Modul storage - menyimpan dan memuat sesi chat"""
import json
from pathlib import Path
from chat_manager import ChatSession

class SessionStore:
    def __init__(self, folder="sessions"):
        self.folder = Path(folder)
        self.folder.mkdir(exist_ok=True)

    def _nama_file(self, judul):
        nama_bersih = judul.lower().replace(" ", "_")
        return f"{nama_bersih}.json"

    def simpan(self, sesi):
        """Simpan sesi ke file JSON"""
        file_path = self.folder / self._nama_file(sesi.judul)
        with open(file_path, "w") as f:
            json.dump(sesi.to_dict(), f, indent=4, ensure_ascii=False)
        return file_path

    def muat(self, nama_file):
        """Muat sesi dari file JSON"""
        file_path = self.folder / nama_file
        if not file_path.exists():
            raise FileNotFoundError(f"Sesi '{nama_file}' tidak ditemukan")

        with open(file_path, "r") as f:
            data = json.load(f)

        return ChatSession.from_dict(data)

    def daftar_sesi(self):
        """Kembalikan daftar semua file sesi yang tersimpan"""
        return sorted(
            [f.name for f in self.folder.glob("*.json")],
            reverse=True
        )

    def cari_keyword(self, keyword):
        """Cari keyword di seluruh sesi, kembalikan list hasil"""
        hasil = []
        keyword_lower = keyword.lower()

        for file_path in self.folder.glob("*.json"):
            with open(file_path, "r") as f:
                data = json.load(f)

            for msg in data.get("riwayat", []):
                if keyword_lower in msg["content"].lower():
                    hasil.append({
                        "sesi": file_path.name,
                        "role": msg["role"],
                        "cuplikan": msg["content"][:150]
                    })

        return hasil

    def hapus(self, nama_file):
        """Hapus file sesi"""
        file_path = self.folder / nama_file
        if file_path.exists():
            file_path.unlink()
            return True
        return False
```

**Penjelasan:**
- Nama file diambil dari judul sesi (lowercase + underscore)
- `cari_keyword()` membuka setiap file JSON dan mencari kata kunci di semua pesan
- `ensure_ascii=False` penting untuk menyimpan teks Bahasa Indonesia dengan benar

## Langkah 4: `reporter.py` — Tampilan Terminal

Modul ini mengatur semua output ke terminal agar rapi dan informatif.

```python
"""Modul reporter - tampilan rapi di terminal"""

class Reporter:
    SEPARATOR = "=" * 55

    @staticmethod
    def header(judul, jumlah_pesan=0):
        print(f"\n{Reporter.SEPARATOR}")
        print(f"  CHATBOT AI")
        print(f"  Sesi: {judul}")
        if jumlah_pesan > 0:
            print(f"  Riwayat: {jumlah_pesan} giliran percakapan")
        print(Reporter.SEPARATOR)

    @staticmethod
    def petunjuk():
        print("\n  :simpan    Simpan sesi saat ini")
        print("  :cari      Cari keyword di sesi ini")
        print("  :ringkasan Minta AI merangkum percakapan")
        print("  :exit      Keluar (auto-save)\n")

    @staticmethod
    def chat_bubble(role, teks, max_width=60):
        prefix = "[Kamu]" if role == "user" else "[AI]"
        print(f"{prefix} {teks}\n")

    @staticmethod
    def daftar_sesi(file_list):
        if not file_list:
            print("Belum ada sesi tersimpan.")
            return

        print(f"\n[LIST] Sesi Tersimpan ({len(file_list)}):")
        for i, nama in enumerate(file_list, 1):
            # Tampilkan tanpa ekstensi .json
            judul = nama.replace(".json", "").replace("_", " ")
            print(f"  {i}. {judul}")

    @staticmethod
    def hasil_cari(hasil_list):
        if not hasil_list:
            print("Tidak ditemukan.")
            return

        print(f"\n[FOUND] Ditemukan di {len(hasil_list)} tempat:")
        for i, item in enumerate(hasil_list, 1):
            role_icon = "[USER]" if item["role"] == "user" else "[BOT]"
            print(f"\n  {i}. [{item['sesi']}] {role_icon} {item['role']}")
            print(f"     \"{item['cuplikan']}...\"")

    @staticmethod
    def sukses(pesan):
        print(f"✅ {pesan}")

    @staticmethod
    def error(pesan):
        print(f"❌ {pesan}")

    @staticmethod
    def footer():
        print(f"\n{Reporter.SEPARATOR}")
        print(f"  Sampai jumpa!")
        print(Reporter.SEPARATOR)
```

## Langkah 5: `main.py` — Entry Point

Ini adalah pusat kendali aplikasi. Menggabungkan semua modul dan menyediakan CLI dengan `argparse`.

```python
"""CLI Chatbot dengan Memory - Entry Point"""
import argparse
import sys
from ai_client import ChatAI
from chat_manager import ChatSession
from storage import SessionStore
from reporter import Reporter

# ─── Fungsi Utama ───────────────────────────────────────────

def chat_interaktif(sesi, ai_client, store):
    """Loop chat interaktif dengan perintah khusus"""
    reporter = Reporter()
    reporter.header(sesi.judul, sesi.jumlah_pesan())
    reporter.petunjuk()

    while True:
        try:
            user_input = input("[Kamu] ").strip()
        except (EOFError, KeyboardInterrupt):
            print()
            break

        if not user_input:
            continue

        # Perintah khusus (dimulai dengan ":")
        if user_input.startswith(":"):
            perintah = user_input.lower()

            if perintah == ":exit":
                break

            elif perintah == ":simpan":
                path = store.simpan(sesi)
                reporter.sukses(f"Sesi disimpan: {path}")

            elif perintah == ":cari":
                keyword = input("  Kata kunci: ").strip()
                if keyword:
                    for msg in sesi.riwayat:
                        if keyword.lower() in msg["content"].lower():
                            role = "Kamu" if msg["role"] == "user" else "AI"
                            cuplikan = msg["content"][:120]
                            print(f"  [{role}] ...{cuplikan}...")

            elif perintah == ":ringkasan":
                sesi.riwayat.append({
                    "role": "user",
                    "content": "Tolong rangkum percakapan kita sejauh ini dalam 3-5 poin. Gunakan Bahasa Indonesia."
                })
                hasil = ai_client.chat(sesi.riwayat)
                sesi.riwayat.append({"role": "assistant", "content": hasil["teks"]})
                reporter.chat_bubble("assistant", hasil["teks"])

            else:
                reporter.error(f"Perintah tidak dikenal: {user_input}")
            continue

        # Kirim ke AI
        try:
            hasil = sesi.kirim_pesan(ai_client, user_input)
            reporter.chat_bubble("assistant", hasil["teks"])
        except Exception as e:
            reporter.error(f"Gagal menghubungi LLM: {e}")
            reporter.error("Pastikan llama.cpp server berjalan di terminal lain.")
            break

    # Auto-save saat keluar
    store.simpan(sesi)
    reporter.sukses(f"Sesi auto-saved: {sesi.judul}")
    reporter.footer()


def perintah_new(args):
    """Subcommand: new - mulai chat baru"""
    reporter = Reporter()
    ai = ChatAI(temperature=args.temperature, max_tokens=args.max_tokens)
    store = SessionStore()

    system_prompt = args.system or None
    sesi = ChatSession(system_prompt=system_prompt, judul=args.judul)

    reporter.sukses(f"Memulai sesi baru: '{sesi.judul}'")
    if system_prompt:
        print(f"  System prompt: \"{system_prompt}\"")

    chat_interaktif(sesi, ai, store)


def perintah_resume(args):
    """Subcommand: resume - lanjutkan sesi tersimpan"""
    reporter = Reporter()
    ai = ChatAI()
    store = SessionStore()

    try:
        sesi = store.muat(args.nama_file)
        reporter.sukses(f"Melanjutkan sesi: '{sesi.judul}'")
        chat_interaktif(sesi, ai, store)
    except FileNotFoundError as e:
        reporter.error(str(e))
        reporter.error("Gunakan 'python main.py list' untuk lihat sesi yang tersedia.")


def perintah_list(args):
    """Subcommand: list - tampilkan daftar sesi"""
    reporter = Reporter()
    store = SessionStore()
    reporter.daftar_sesi(store.daftar_sesi())


def perintah_search(args):
    """Subcommand: search - cari keyword di semua sesi"""
    reporter = Reporter()
    store = SessionStore()
    hasil = store.cari_keyword(args.keyword)
    reporter.hasil_cari(hasil)


def perintah_export(args):
    """Subcommand: export - ekspor sesi ke file teks"""
    reporter = Reporter()
    store = SessionStore()

    try:
        sesi = store.muat(args.nama_file)
        nama_txt = args.nama_file.replace(".json", ".txt")
        file_path = store.folder / nama_txt

        with open(file_path, "w") as f:
            f.write(f"Sesi: {sesi.judul}\n")
            f.write(f"Dibuat: {sesi.dibuat}\n")
            f.write(f"{'=' * 55}\n\n")
            for msg in sesi.riwayat:
                role = "[Kamu]" if msg["role"] == "user" else "[AI]"
                if msg["role"] == "system":
                    role = "[System]"
                f.write(f"{role} {msg['content']}\n\n")

        reporter.sukses(f"Diekspor ke: {file_path}")
    except FileNotFoundError as e:
        reporter.error(str(e))


def perintah_delete(args):
    """Subcommand: delete - hapus sesi"""
    reporter = Reporter()
    store = SessionStore()
    if store.hapus(args.nama_file):
        reporter.sukses(f"Sesi '{args.nama_file}' dihapus.")
    else:
        reporter.error(f"Sesi '{args.nama_file}' tidak ditemukan.")


# ─── Argparse ──────────────────────────────────────────────

def main():
    parser = argparse.ArgumentParser(
        description="CLI Chatbot dengan Memory",
        epilog="Contoh: python main.py new --judul belajar_python"
    )

    subparsers = parser.add_subparsers(dest="command", help="Perintah")

    # new
    p_new = subparsers.add_parser("new", help="Mulai chat baru")
    p_new.add_argument("--judul", default="chat", help="Judul sesi (default: chat)")
    p_new.add_argument("--system", help="System prompt (opsional)")
    p_new.add_argument("--temperature", type=float, default=0.7, help="Kreativitas AI (0.0-2.0)")
    p_new.add_argument("--max-tokens", type=int, default=500, help="Batas panjang jawaban")

    # resume
    p_resume = subparsers.add_parser("resume", help="Lanjutkan sesi tersimpan")
    p_resume.add_argument("nama_file", help="Nama file sesi (contoh: belajar_python.json)")

    # list
    subparsers.add_parser("list", help="Lihat daftar sesi")

    # search
    p_search = subparsers.add_parser("search", help="Cari keyword di semua sesi")
    p_search.add_argument("keyword", help="Kata kunci pencarian")

    # export
    p_export = subparsers.add_parser("export", help="Ekspor sesi ke file .txt")
    p_export.add_argument("nama_file", help="Nama file sesi (contoh: belajar_python.json)")

    # delete
    p_delete = subparsers.add_parser("delete", help="Hapus sesi")
    p_delete.add_argument("nama_file", help="Nama file sesi yang akan dihapus")

    args = parser.parse_args()

    if args.command is None:
        parser.print_help()
        return

    commands = {
        "new": perintah_new,
        "resume": perintah_resume,
        "list": perintah_list,
        "search": perintah_search,
        "export": perintah_export,
        "delete": perintah_delete,
    }

    commands[args.command](args)


if __name__ == "__main__":
    main()
```

**Penjelasan struktur:**
- Setiap subcommand punya fungsi handler sendiri (`perintah_new`, `perintah_resume`, dll.)
- `chat_interaktif()` adalah loop utama yang menangani input user, perintah `:`, dan komunikasi AI
- Auto-save terjadi saat user keluar (`:exit`) — sesi selalu tersimpan
- Error handling terpisah: koneksi ke LLM di-catch dengan pesan jelas

## `requirements.txt`

```text
openai>=1.12.0
```

> `requests`, `beautifulsoup4`, `python-dotenv` **tidak diperlukan** — tidak ada scraping dan tidak ada API key.

## Cara Menjalankan

### Persiapan

Pastikan llama.cpp server sudah berjalan di terminal terpisah (lihat Bab 19):

```bash
# Terminal 1 — jalankan LLM server (biarkan berjalan)
cd ~/Documents/llama-cpp
./llama-server -m model.gguf --port 8080 -ngl 0
```

```bash
# Terminal 2 — setup project
cd chatbot
python -m venv venv
source venv/bin/activate      # Linux/Mac
# venv\Scripts\activate        # Windows

pip install -r requirements.txt
```

### Perintah Dasar

```bash
# Mulai chat baru (judul default: "chat")
python main.py new

# Mulai chat dengan judul kustom
python main.py new --judul belajar_python

# Mulai chat dengan system prompt
python main.py new --judul tutor --system "Kamu adalah tutor Python yang sabar. Jawab dalam Bahasa Indonesia."

# Atur kreativitas dan panjang jawaban
python main.py new --judul kreatif --temperature 1.2 --max-tokens 300

# Lanjutkan sesi yang sudah disimpan
python main.py resume belajar_python.json

# Lihat semua sesi tersimpan
python main.py list

# Cari keyword di semua sesi
python main.py search "list comprehension"

# Ekspor sesi ke file teks
python main.py export belajar_python.json

# Hapus sesi
python main.py delete belajar_python.json
```

### Dalam Chat Interaktif

Setelah masuk mode chat, kamu bisa mengetik perintah khusus:

```
:simpan     Simpan sesi secara manual
:cari       Cari keyword di percakapan saat ini
:ringkasan  Minta AI merangkum percakapan sejauh ini
:exit       Keluar (sesi otomatis tersimpan)
```

**Contoh sesi:**

```text
$ python main.py new --judul belajar_python --system "Kamu adalah tutor Python. Jawab singkat dalam Bahasa Indonesia."

✅ Memulai sesi baru: 'belajar_python'
  System prompt: "Kamu adalah tutor Python. Jawab singkat dalam Bahasa Indonesia."

=======================================================
  CHATBOT AI
  Sesi: belajar_python
=======================================================

  :simpan    Simpan sesi saat ini
  :cari      Cari keyword di sesi ini
  :ringkasan Minta AI merangkum percakapan
  :exit      Keluar (auto-save)

[Kamu] Apa itu decorator di Python?
[AI] Decorator adalah fungsi yang membungkus fungsi lain untuk menambah
perilaku tanpa mengubah kode aslinya. Ditulis dengan @ di atas fungsi.

[Kamu] :ringkasan
[AI] Ringkasan percakapan:
  1. Kamu bertanya tentang decorator di Python
  2. Saya menjelaskan bahwa decorator adalah fungsi pembungkus

[Kamu] :simpan
✅ Sesi disimpan: sessions/belajar_python.json

[Kamu] :exit
✅ Sesi auto-saved: belajar_python
=======================================================
  Sampai jumpa!
=======================================================
```

```bash
$ python main.py list

[LIST] Sesi Tersimpan (2):
  1. belajar_python
  2. tutor
```

```bash
$ python main.py search "decorator"

[FOUND] Ditemukan di 2 tempat:

  1. [belajar_python.json] [USER] user
     "Apa itu decorator di Python?..."

  2. [belajar_python.json] [BOT] assistant
     "Decorator adalah fungsi yang membungkus fungsi lain..."
```

## Ide Pengembangan Lanjutan

1. **Multiple personas** — Simpan beberapa system prompt sebagai "persona" (tutor, reviewer kode, penerjemah) dan pilih saat `new`
2. **Export ke format lain** — Markdown, HTML, atau PDF (`reportlab`)
3. **Statistik sesi** — Hitung rata-rata token, durasi chat, kata per respons
4. **Scrollback** — Navigasi riwayat chat dengan arrow key (library `readline`)
5. **Database** — Ganti JSON dengan SQLite untuk performa lebih baik dengan ribuan sesi
6. **AI Code Reviewer** — Mode khusus yang membaca file `.py` dan mengirimnya ke AI untuk review (lihat latihan Bab 19)
7. **Web UI** — Gunakan Flask (Bab 18) untuk membuat antarmuka chat berbasis web
8. **Streaming response** — Tambahkan opsi `--stream` untuk menampilkan respons kata per kata

## Pelajaran dari Proyek Akhir Ini

Proyek ini menggabungkan hampir semua skill yang telah kamu pelajari:

| Skill | Di mana digunakan |
|-------|-------------------|
| **Struktur kontrol & fungsi** | `main.py`, loop chat, semua handler |
| **Struktur data** | List/dict untuk riwayat chat, hasil pencarian |
| **File I/O** | Menyimpan/memuat JSON, ekspor TXT |
| **Modul & import** | Arsitektur 5 modul terpisah |
| **Error handling** | Try/except di koneksi LLM dan file I/O |
| **CLI (argparse)** | 6 subcommands: `new`, `resume`, `list`, `search`, `export`, `delete` |
| **OOP** | Class `ChatAI`, `ChatSession`, `SessionStore` |
| **Class method** | `ChatSession.from_dict()` |
| **AI integration** | OpenAI-compatible API ke llama.cpp server |
| **Serialisasi** | `json.dump` / `json.load` dengan struktur nested |
| **Virtual environment** | `venv` dan `requirements.txt` |

## Penutup

Kamu telah menyelesaikan perjalanan belajar Python dari nol hingga membangun aplikasi AI yang berfungsi nyata. Ini bukan akhir — ini adalah awal dari eksplorasimu di dunia pemrograman.

Beberapa langkah selanjutnya yang bisa kamu ambil:
- **Kontribusi open source** — Cari proyek Python di GitHub yang menarik
- **Bangun portofolio** — Kembangkan proyek-proyek pribadi dan upload ke GitHub
- **Pelajari testing** — `pytest` untuk menulis automated test
- **Pelajari database** — SQLite, PostgreSQL
- **Pelajari deployment** — Docker, cloud (AWS/GCP/Railway)
- **Pelajari framework** — Django, FastAPI, Streamlit

Ingat: **programming adalah skill yang diasah dengan praktik, bukan hanya teori**. Teruslah coding, teruslah belajar, dan yang terpenting — teruslah membangun sesuatu.

Selamat berkarya!
