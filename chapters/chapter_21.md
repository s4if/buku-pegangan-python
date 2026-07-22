# AI Clients dan Aplikasi dengan Python

## Pendahuluan

Kecerdasan buatan (AI) — khususnya Large Language Models (LLM) — telah mengubah cara kita membangun aplikasi. Sekarang, program Python bisa "berpikir", meringkas teks, menerjemahkan, menulis kode, dan banyak lagi.

Bab ini menggunakan **LLM lokal** melalui llama.cpp — tanpa biaya API, tanpa internet, dan data tetap di komputer. Konsep yang dipelajari tetap berlaku untuk semua LLM, baik lokal maupun cloud.

Bab ini akan membahas:

1. **Konsep dasar AI API** — Cara kerja request ke LLM
2. **Menjalankan llama.cpp server** — Setup LLM lokal (CPU-only)
3. **Mengakses LLM lokal via Python** — Menggunakan library `openai`
4. **Prompt engineering dasar** — Menulis instruksi yang efektif
5. **Membangun aplikasi AI** — CLI chatbot, summarizer, hingga integrasi AI ke aplikasi web

> **Catatan:** Tidak perlu API key atau koneksi internet. Binary `llama-server` dan file model GGUF akan didistribusikan oleh instruktur.

## Bagaimana LLM API Bekerja

```text
┌──────────┐     Request (prompt + parameters)     ┌──────────────────┐
│  Program │ ───────────────────────────────────▶  │   llama.cpp      │
│  Python  │                                       │   Server         │
│  (Client)│ ◀───────────────────────────────────  │ (localhost:8080) │
└──────────┘     Response (completion/text)         └──────────────────┘
```

Kita mengirim:

- **Prompt** — Instruksi atau pertanyaan dalam bahasa alami
- **Parameters** — Pengaturan seperti suhu (kreativitas), max tokens, dll

Server AI mengembalikan:

- **Completion** — Teks yang dihasilkan oleh model
- **Usage** — Statistik penggunaan token

## Persiapan: Menjalankan LLM Lokal

### 1. Siapkan Binary dan Model

Instruktur akan mendistribusikan dua file:

- **`llama-server`** — Binary pre-built llama.cpp (Linux/Mac/Windows)
- **`model.gguf`** — File model GGUF

Tempatkan kedua file di folder terpisah **di luar project** — misalnya di `Documents`:

| OS          | Path yang direkomendasikan             |
| ----------- | -------------------------------------- |
| **Linux**   | `~/Documents/llama-cpp/`               |
| **Mac**     | `~/Documents/llama-cpp/`               |
| **Windows** | `C:\Users\<nama>\Documents\llama-cpp\` |

> Model akan disesuaikan dengan dukungan hardware dan software yang tersedia di lab.

### 2. Struktur Direktori

Pisahkan antara project Python dan folder llama.cpp:

```text
~/Documents/llama-cpp/          ← folder model & binary
├── llama-server
└── model.gguf

~/proyek-ai/                    ← folder project Python
└── chatbot.py                  ← kita akan buat ini
```

### 3. Jalankan llama.cpp Server

Buka **terminal terpisah** (biarkan berjalan sepanjang sesi), lalu arahkan ke folder llama.cpp:

```bash
cd ~/Documents/llama-cpp
./llama-server -m model.gguf --port 8080 -ngl 0
```

- `-m model.gguf` — Path ke file model
- `--port 8080` — Server berjalan di port 8080
- `-ngl 0` — CPU-only, kompatibel dengan semua laptop

Server siap jika muncul:

```text
llama server listening at http://127.0.0.1:8080
```

> **Penting:** Jangan tutup terminal ini. Gunakan terminal lain untuk menulis dan menjalankan kode Python.

### 4. Instal Library Python (di terminal lain)

```bash
pip install openai
```

> **Tidak perlu `python-dotenv` atau API key.** Semuanya berjalan lokal.

## Chat Pertama dengan LLM Lokal

```python
from openai import OpenAI

client = OpenAI(
    base_url="http://localhost:8080/v1",
    api_key="not-needed"
)

response = client.chat.completions.create(
    messages=[
        {"role": "system", "content": "Kamu adalah asisten yang membantu dan menjawab dalam Bahasa Indonesia."},
        {"role": "user", "content": "Apa itu Python? Jelaskan dalam 2 kalimat."}
    ],
    temperature=0.7,
    max_tokens=200
)

jawaban = response.choices[0].message.content
print(jawaban)
print(f"\n--- Token digunakan: {response.usage.total_tokens} ---")
```

**Output:**

```text
Python adalah bahasa pemrograman tingkat tinggi yang mudah dipelajari dan
memiliki sintaks yang bersih dan sederhana. Python banyak digunakan untuk
pengembangan web, analisis data, kecerdasan buatan, dan automasi.

--- Token digunakan: 67 ---
```

**Penjelasan parameter:**

| Parameter     | Fungsi                                         | Rentang                                           |
| ------------- | ---------------------------------------------- | ------------------------------------------------- |
| `model`       | Model AI yang digunakan                        | Diabaikan llama.cpp (model sudah dimuat via GGUF) |
| `messages`    | Riwayat percakapan (system + user + assistant) | List of dict                                      |
| `temperature` | Kreativitas (0 = deterministik, 1+ = kreatif)  | 0.0 - 2.0                                         |
| `max_tokens`  | Batas panjang jawaban                          | 1 - 4096+                                         |

### Message Roles

| Role        | Fungsi                     | Contoh                                 |
| ----------- | -------------------------- | -------------------------------------- |
| `system`    | Mengatur perilaku asisten  | "Kamu adalah tutor Python yang sabar." |
| `user`      | Pesan dari pengguna        | "Jelaskan tentang list comprehension." |
| `assistant` | Jawaban sebelumnya dari AI | (Diisi otomatis oleh API)              |

## Percakapan Multi-Turn (Chat)

```python
from openai import OpenAI

client = OpenAI(
    base_url="http://localhost:8080/v1",
    api_key="not-needed"
)

riwayat = [
    {"role": "system", "content": "Kamu adalah tutor coding yang ramah. Jawab dalam Bahasa Indonesia."}
]

print("=== CHATBOT AI === (ketik 'exit' untuk keluar)\n")

while True:
    user_input = input("Kamu: ")
    if user_input.lower() == "exit":
        break

    riwayat.append({"role": "user", "content": user_input})

    response = client.chat.completions.create(
        messages=riwayat,
        temperature=0.7
    )

    jawaban = response.choices[0].message.content
    riwayat.append({"role": "assistant", "content": jawaban})

    print(f"AI: {jawaban}\n")
```

**Output:**

```text
=== CHATBOT AI === (ketik 'exit' untuk keluar)

Kamu: Apa itu variabel di Python?
AI: Variabel di Python adalah nama yang digunakan untuk menyimpan
nilai/data di memori komputer. Contoh: `nama = "Budi"`.

Kamu: Bagaimana cara menampilkan isinya?
AI: Gunakan fungsi `print()`. Contoh: `print(nama)` akan menampilkan "Budi".

Kamu: exit
```

## Studi Kasus: Text Summarizer

```python
import sys
from openai import OpenAI
from pathlib import Path

client = OpenAI(
    base_url="http://localhost:8080/v1",
    api_key="not-needed"
)

def ringkas_teks(teks, max_kalimat=3):
    """Meringkas teks menggunakan AI"""
    response = client.chat.completions.create(
        messages=[
            {"role": "system", "content": f"Ringkas teks berikut dalam maksimal {max_kalimat} kalimat. Gunakan Bahasa Indonesia."},
            {"role": "user", "content": teks}
        ],
        temperature=0.3,  # Rendah untuk hasil yang konsisten
        max_tokens=300
    )
    return response.choices[0].message.content

def main():
    if len(sys.argv) < 2:
        print("Cara pakai: python summarizer.py <file_teks>")
        print("Contoh  : python summarizer.py artikel.txt")
        return

    file_path = Path(sys.argv[1])

    if not file_path.exists():
        print(f"Error: File '{sys.argv[1]}' tidak ditemukan.")
        return

    with open(file_path, "r") as f:
        teks = f.read()

    print("Meringkas teks...\n")
    ringkasan = ringkas_teks(teks)

    print("=== RINGKASAN ===")
    print(ringkasan)

    # Simpan ke file
    output_file = file_path.stem + "_ringkasan.txt"
    with open(output_file, "w") as f:
        f.write(ringkasan)
    print(f"\nRingkasan disimpan ke: {output_file}")

if __name__ == "__main__":
    main()
```

## Prompt Engineering Dasar

Kualitas output AI sangat bergantung pada kualitas prompt. Berikut beberapa teknik:

### 1. Berikan Role (System Prompt)

```python
# ❌ Prompt biasa
messages = [{"role": "user", "content": "Debug kode ini: ..."}]

# ✅ Dengan system prompt yang spesifik
messages = [
    {"role": "system", "content": "Kamu adalah senior Python developer. Saat mendebug kode, jelaskan masalahnya, penyebabnya, dan solusinya. Gunakan Bahasa Indonesia."},
    {"role": "user", "content": "Debug kode ini: ..."}
]
```

### 2. Berikan Contoh (Few-Shot Prompting)

```python
messages = [
    {"role": "system", "content": "Klasifikasikan sentimen review menjadi: POSITIF, NEGATIF, atau NETRAL."},
    {"role": "user", "content": "Review: 'Produknya bagus, saya suka!'"},
    {"role": "assistant", "content": "POSITIF"},
    {"role": "user", "content": "Review: 'Kecewa, rusak dalam 2 hari.'"},
    {"role": "assistant", "content": "NEGATIF"},
    {"role": "user", "content": "Review: 'Aplikasinya oke buat belajar, pengiriman cepat.'"},
]
```

### 3. Minta Format Output Tertentu

```python
{"role": "user", "content": "Beri 3 ide proyek Python untuk pemula. Output dalam format JSON dengan key: judul, deskripsi, tingkat_kesulitan."}
```

### 4. Step-by-Step Reasoning

```python
{"role": "user", "content": "Pecahkan soal ini langkah demi langkah: Jika 3x + 5 = 20, berapa nilai x?"}
```

## Streaming Response (Seperti ChatGPT)

Untuk UX yang lebih baik, kita bisa menampilkan response kata per kata:

```python
from openai import OpenAI

client = OpenAI(
    base_url="http://localhost:8080/v1",
    api_key="not-needed"
)

def streaming_chat(prompt):
    stream = client.chat.completions.create(
        messages=[
            {"role": "system", "content": "Jawab dalam Bahasa Indonesia."},
            {"role": "user", "content": prompt}
        ],
        stream=True  # Aktifkan streaming
    )

    print("AI: ", end="", flush=True)
    for chunk in stream:
        if chunk.choices[0].delta.content:
            print(chunk.choices[0].delta.content, end="", flush=True)
    print("\n")

streaming_chat("Jelaskan tentang Python decorator dalam 3 paragraf pendek.")
```

## Counting Tokens

Token adalah satuan yang digunakan LLM untuk menghitung biaya. Kira-kira:

- 1 token ≈ 4 karakter (Bahasa Inggris)
- 1 token ≈ 2-3 karakter (Bahasa Indonesia)
- 1000 token ≈ 750 kata

> **Catatan untuk LLM lokal:** llama.cpp server juga melaporkan `usage.total_tokens` di setiap response — tidak perlu `tiktoken`.

Kita bisa menghitung token sebelum mengirim request:

```python
import tiktoken  # pip install tiktoken

def hitung_token(teks, model="gpt-4o-mini"):
    encoding = tiktoken.encoding_for_model(model)
    return len(encoding.encode(teks))

teks = "Python adalah bahasa pemrograman yang sangat populer."
print(f"Jumlah token: {hitung_token(teks)}")
```

## LLM Lokal vs Cloud

### Perbandingan

| Aspek        | LLM Lokal (llama.cpp)  | LLM Cloud (OpenAI, dll)     |
| ------------ | ---------------------- | --------------------------- |
| **Biaya**    | Gratis                 | Berbayar per token          |
| **Internet** | Tidak perlu            | Wajib                       |
| **Privasi**  | Data tetap di komputer | Data dikirim ke server      |
| **Performa** | Terbatas CPU (2B–9B)   | Sangat powerful (ratusan B) |
| **Setup**    | Download model GGUF    | Cukup API key               |

### Model GGUF Populer (2B–9B, CPU-Friendly)

| Model            | Ukuran      | Catatan                       |
| ---------------- | ----------- | ----------------------------- |
| **Qwen2.5 7B**   | 7B params   | Support Bahasa Indonesia baik |
| **Llama 3.2 3B** | 3B params   | Ringan, cepat di CPU          |
| **Gemma 2 9B**   | 9B params   | Google, performa kuat         |
| **Phi-3.5 Mini** | 3.8B params | Microsoft, reasoning bagus    |

> Model yang akan digunakan disesuaikan dengan dukungan hardware dan software yang tersedia di lab.

### Jika Suatu Saat Ingin Mencoba Cloud API

Semua kode di bab ini kompatibel dengan OpenAI API — cukup ubah client:

```python
import os
from dotenv import load_dotenv
from openai import OpenAI

load_dotenv()
client = OpenAI(api_key=os.getenv("OPENAI_API_KEY"))

# ... sisanya persis sama
```

### Provider Cloud Lainnya

| Provider      | Python Library        | Keunggulan                         |
| ------------- | --------------------- | ---------------------------------- |
| **Anthropic** | `anthropic`           | Claude — bagus untuk reasoning     |
| **Google**    | `google-generativeai` | Gemini — integrasi Google          |
| **Groq**      | `groq`                | Inference super cepat, gratis tier |
| **DeepSeek**  | `openai` (compatible) | Model open-source, murah           |

## Studi Kasus: AI di dalam Aplikasi Web dengan Flask

AI menjadi jauh lebih berguna ketika diintegrasikan ke antarmuka web, bukan hanya berjalan di terminal. Karena llama.cpp server menyediakan API kompatibel OpenAI di `localhost`, kita bisa memanggilnya dari rute Flask — persis seperti memanggil API publik lainnya.

Contoh berikut menambahkan fitur **"Ringkas"** ke sebuah halaman web: pengguna menempelkan teks panjang di form, lalu server meminta LLM untuk meringkasnya dan menampilkan hasilnya.

Struktur folder (lihat Bab 18 untuk dasar Flask):

```text
ai_web/
├── app.py
└── templates/
    └── ringkas.html
```

`app.py`:

```python
from flask import Flask, render_template, request
from openai import OpenAI

app = Flask(__name__)

# Koneksi ke llama.cpp server lokal (jalankan terpisah, lihat bagian sebelumnya)
ai = OpenAI(base_url="http://localhost:8080/v1", api_key="not-needed")

@app.route("/", methods=["GET", "POST"])
def ringkas():
    hasil = None
    if request.method == "POST":
        teks = request.form.get("teks", "").strip()
        if teks:
            response = ai.chat.completions.create(
                messages=[
                    {"role": "system",
                     "content": "Ringkas teks berikut dalam 3 kalimat. Gunakan Bahasa Indonesia."},
                    {"role": "user", "content": teks}
                ],
                temperature=0.3,
                max_tokens=200
            )
            hasil = response.choices[0].message.content
    return render_template("ringkas.html", hasil=hasil)

if __name__ == "__main__":
    app.run(debug=True, port=5000)
```

`templates/ringkas.html`:

```html
<!DOCTYPE html>
<html>
  <head>
    <title>AI Ringkasan</title>
  </head>
  <body style="font-family: sans-serif; max-width: 700px; margin: auto;">
    <h1>AI Ringkasan</h1>
    <form method="post">
      <p>
        <textarea
          name="teks"
          rows="8"
          cols="80"
          placeholder="Tempelkan teks panjang di sini..."
        ></textarea>
      </p>
      <button type="submit">Ringkas</button>
    </form>
    {% if hasil %}
    <h2>Hasil Ringkasan</h2>
    <p>{{ hasil }}</p>
    {% endif %}
  </body>
</html>
```

Jalankan `python app.py`, buka `http://127.0.0.1:5000`, dan coba tempelkan paragraf panjang.

**Pelajaran penting:**

- Memanggil LLM dari rute Flask tidak berbeda dengan memanggilnya dari skrip CLI — yang berubah hanya sumber input (dari `input()` menjadi `request.form`).
- Operasi LLM bisa lambat (beberapa detik di CPU). Untuk aplikasi serius, jalankan di thread terpisah atau gunakan streaming response (lihat bagian sebelumnya) agar antarmuka tidak terasa "macet".
- Karena ini berjalan lokal, tidak ada biaya dan data pengguna tidak meninggalkan komputer.

Kamu bisa memadukan pendekatan ini dengan proyek Catatan Web di Bab 20 — misalnya menambahkan tombol "Ringkas dengan AI" pada setiap catatan, atau "Perbaiki ejaan" yang meminta AI mengoreksi tulisan. Inilah cara AI, basis data, dan web bekerja bersama dalam satu aplikasi.

## Etika Penggunaan AI

1. **Verifikasi output** — AI bisa menghasilkan informasi yang salah (halusinasi)
2. **Transparansi** — Beri tahu pengguna bahwa konten dibuat oleh AI
3. **Privasi lokal** — Dengan llama.cpp, data tidak meninggalkan komputer
4. **Rate limiting** — Jangan spam API, gunakan caching untuk request yang sama
5. **Kreditasi** — Jika menggunakan output AI dalam karya, beri atribusi yang sesuai

## Kesimpulan

Dalam bab ini kita telah mempelajari:

1. **Cara kerja LLM API** — Request prompt, response completion
2. **llama.cpp server** — Menjalankan LLM lokal dengan API kompatibel OpenAI
3. **Chat completion via Python** — Mengakses LLM lokal dengan library `openai`
4. **Multi-turn conversation** — Chatbot dengan riwayat percakapan
5. **Prompt engineering** — Role, few-shot, format output, step-by-step
6. **Aplikasi praktis** — Text summarizer, CLI chatbot, streaming response, dan integrasi AI ke aplikasi web Flask
7. **LLM lokal vs cloud** — Kelebihan dan kekurangan masing-masing

Kemampuan integrasi AI adalah skill yang semakin penting di industri — dan Python adalah bahasa utama untuk mengaksesnya, baik lokal maupun cloud.

## Latihan

1. Buat chatbot CLI yang menyimpan riwayat percakapan ke file JSON
2. Buat tool "AI Code Reviewer" yang membaca file `.py` dan meminta AI untuk mereview kode tersebut
3. Eksperimen dengan temperature: buat 3 response dengan temperature 0, 0.7, dan 1.5 untuk prompt yang sama. Bandingkan hasilnya.
4. Buat "AI Translator" yang menerjemahkan teks dari file, dengan system prompt yang bisa dikonfigurasi untuk bahasa sumber dan target
5. Gabungkan web scraping (Ch 15) dengan AI: scrape artikel berita, kirim ke AI untuk diringkas, simpan ke file
