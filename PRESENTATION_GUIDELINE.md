# Pedoman Pembuatan Presentasi — Buku Pegangan Python

Panduan ini mendokumentasikan cara membangun slide presentasi untuk proyek ini: aturan, kebutuhan, larangan, dan pola yang sudah terbukti dipakai di deck-deck sebelumnya. Ikuti pedoman ini agar semua deck konsisten dan mudah dirawat.

---

## 1. Konteks & Tujuan

- Presentasi dibuat dari bab-bab buku (`chapters/chapter_NN.md`) untuk dipakai mengajar di kelas (SMK Ihsanul Fikri).
- Bahasa presentasi: **Indonesia** (`<html lang="id">`). Kode Python mengikuti buku, boleh disingkat/disesuaikan agar muat di slide (lihat §7 aturan 2).
- Satu sesi mengajar = **±30 menit** = satu file presentasi (atau dua file jika bab dipecah).
- Audiens: siswa pemula. Prioritas: teks besar, kontras tinggi, analogi, demo kode + output.

## 2. Konvensi File

| Hal             | Aturan                                                                                                                     |
| --------------- | -------------------------------------------------------------------------------------------------------------------------- |
| Lokasi          | `presentation/`                                                                                                            |
| Nama file       | `presentasi-N-slug.html` — nomor urut global, lanjut terus meski ganti bab. Contoh: `presentasi-3-operator.html`           |
| Format          | **Satu file HTML mandiri** (self-contained). Tanpa build step, tanpa npm, tanpa folder aset                                |
| Header komentar | Setiap file wajib punya blok komentar setelah `<title>` berisi: nomor/bab sumber, durasi, layout, palet, petunjuk navigasi |

Contoh blok header:

```html
<!--
  Presentasi 3 — Bab 6 "Operator pada Python"
  Durasi: ±30 menit | Layout: 1280x720 (720p)
  Palet : ivory + merah (aksen utama) + oranye (aksen kedua)
  Navigasi: ← → / spasi · Catatan pembicara: tekan S · Cetak PDF: tambah ?print-pdf
-->
```

## 3. Teknologi (Wajib — Jangan Diubah)

```html
<link
  href="https://fonts.googleapis.com/css2?family=Atkinson+Hyperlegible:ital,wght@0,400;0,700;1,400&family=Fira+Code:wght@400;600&display=swap"
  rel="stylesheet"
/>
<link
  rel="stylesheet"
  href="https://cdn.jsdelivr.net/npm/reveal.js@5.1.0/dist/reveal.css"
/>
...
<script src="https://cdn.jsdelivr.net/npm/reveal.js@5.1.0/dist/reveal.js"></script>
<script src="https://cdn.jsdelivr.net/npm/reveal.js@5.1.0/plugin/highlight/highlight.js"></script>
<script src="https://cdn.jsdelivr.net/npm/reveal.js@5.1.0/plugin/notes/notes.js"></script>
```

- **reveal.js 5.1.0 via jsDelivr** — satu-satunya dependensi eksternal selain Google Fonts.
- Font: **Atkinson Hyperlegible** (teks, aksesibilitas tinggi) + **Fira Code** (kode).
- Dilarang menambah library/framework lain (tanpa build tool: tidak ada Sass, Tailwind, bundler).

### Konfigurasi Reveal (identik di semua deck)

```js
Reveal.initialize({
  width: 1280,
  height: 720, // dioptimalkan untuk layar 720p
  margin: 0.05,
  minScale: 0.1,
  maxScale: 1.5,
  center: false,
  hash: true,
  slideNumber: "c/t",
  transition: "slide",
  progress: true,
  plugins: [RevealHighlight, RevealNotes],
});
```

### Skrip auto-fit (wajib disalin utuh)

Setiap deck menutup dengan fungsi `fitCode()` yang mengecilkan font blok kode yang meluap dari slide, dipanggil pada `ready`, `slidechanged`, `resize`, dan saat mode `?print-pdf`. Salin blok `<script>` penutup dari deck terbaru apa pun tanpa modifikasi.

## 4. Sistem Desain

### 4.1 Palet — struktur tetap, warna bebas

Semua warna hidup di CSS variables `:root` dengan **nama & peran yang sama** di setiap deck:

```css
:root {
  --bg: #faf5e9; /* latar ivory — TIDAK boleh diganti */
  --ink: #3a2620; /* teks utama, gelap hangat */
  --ink-soft: #7a6a5e; /* teks sekunder */
  --accent: #c62828; /* aksen utama */
  --accent-dark: #8e1414; /* varian gelap aksen utama (keyword, judul tabel) */
  --accent-tint: #fbe3df; /* varian muda (latar callout, gradien bg) */
  --accent2: #ef6c00; /* aksen kedua */
  --accent2-dark: #9c4a00;
  --accent2-tint: #fdebd8;
  --code-bg: #fffdf6; /* latar blok kode — TIDAK boleh diganti */
  --terminal-bg: #301b15; /* latar terminal, versi gelap dari palet */
  --terminal-ink: #ffd9a6; /* teks terminal, warna hangat terang */
  --ok: #2e7d32; /* hijau fungsional: contoh valid / True */
  --err: #c62828; /* merah fungsional: error / False */
  --line: rgba(58, 38, 32, 0.16); /* garis border, turunkan dari --ink */
}
```

Aturan palet:

1. **Latar ivory `#FAF5E9`, `--code-bg`, dan font adalah identitas proyek** — jangan diubah.
2. Setiap deck **boleh memilih pasangan aksen sendiri** agar mudah dibedakan. Riwayat:
   - Presentasi 1: hijau `#2E7D32` + cokelat `#795548`
   - Presentasi 2: biru `#1565C0` + kuning `#F0A500`
   - Presentasi 3: merah `#C62828` + oranye `#EF6C00`
   - Presentasi 4: navy `#1A237E` + cyan `#00838F`
   - Presentasi 5–6: cokelat `#795548` + maroon `#800000`
3. Aksen harus cukup gelap untuk teks putih di atasnya (level Material 700–800).
4. `--ok` (hijau) dan `--err` (merah) adalah **warna fungsional**, bukan bagian palet: hijau = benar/valid/True, merah = salah/error/False. Jika aksen utama merah, tetap pertahankan hijau untuk `.ok` agar tidak ambigu.
5. Lampu lalu lintas terminal (`.dot.r/.y/.g`: `#FF5F56 #FFBD2E #27C93F`) **tetap** merah-kuning-hijau di semua deck — itu metafora jendela terminal, bukan bagian palet.
6. Latar `body` memakai dua radial-gradient dari `--accent-tint` dan `--accent2-tint` — sesuaikan nilai rgba-nya saat ganti palet.

### 4.2 Tipografi & ukuran

| Elemen                     | Ukuran                                                                 |
| -------------------------- | ---------------------------------------------------------------------- |
| `h1` (slide judul/penutup) | 66px (penutup boleh 84px)                                              |
| `h2` (judul konten)        | 46px + garis gradasi 150×8px dua warna aksen di bawahnya (`h2::after`) |
| `h3`                       | 30px                                                                   |
| body                       | 30px                                                                   |
| kode                       | 25px, line-height 1.5 (auto-fit boleh mengecilkan sampai 14px)         |
| kicker                     | 21px, uppercase, letter-spacing 3px, warna `--accent`                  |

### 4.3 Komponen siap pakai

Salin CSS komponen dari deck terbaru; jangan menciptakan pola baru jika komponen existing sudah cukup:

| Komponen        | Kelas                                                                             | Kegunaan                                                              |
| --------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------- |
| Layout 2 kolom  | `.cols > .col` (+ `.col-narrow`)                                                  | kode di kiri, output/penjelasan di kanan                              |
| Kartu           | `.cards > .card` (varian `.o`/`.b` untuk aksen kedua)                             | ringkasan, daftar aturan, tugas                                       |
| Callout         | `.callout` (varian `.warn` = oranye)                                              | poin penting, peringatan, jembatan antarbab — selalu awali ikon emoji |
| Chip            | `.chips > .chip` (varian `.o`)                                                    | topik di slide judul, roadmap di penutup                              |
| Agenda          | `.agenda > .item` + `.num`                                                        | daftar topik bernomor                                                 |
| Terminal        | `.terminal` + `.t-head` + `.t-label`; input user pakai `<span class="in">`        | simulasi output program                                               |
| Blok kode       | `pre > code.language-python`                                                      | kode dengan syntax highlight                                          |
| Tabel kebenaran | `table.truth`, header `.r`/`.o`; nilai `.tv` (True, hijau) / `.fv` (False, merah) | tabel logika / tabel referensi                                        |
| Diagram         | inline `<svg viewBox="..." style="width:100%">` dengan warna hex aksen langsung   | alur/pipeline konsep                                                  |
| Transformasi    | `.xform > .box` + `.arr`                                                          | before → after (mis. `a = a + 1 ⟶ a += 1`)                            |

Ikon callout yang sudah dipakai: 💡 🔑 ⚠️ 🧠 🔍 ✏️ 🔮 ⚡ 🏁 🧭 ✖️ 🔗.

## 5. Anatomi Deck (15 ± 1 slide)

Urutan standar untuk sesi ±30 menit:

1. **Judul** — class `slide-center`. Isi: kicker `Buku Pegangan Python · Bab N`, `h1` judul bab, subjudul, terminal teaser (satu interaksi "wow" pendek), chips topik, credit `Durasi ±30 menit · SMK Ihsanul Fikri`.
2. **Agenda/Peta sesi** — agenda grid + callout penghubung ke bab sebelumnya.
   3–11. **Slide konten** — satu konsep per slide, urutan mengikuti buku.
3. **Ringkasan** — kartu per topik + callout "jebakan klasik".
4. **Tugas/Latihan** — kartu bernomor (lingkaran angka), rumus dalam `code.mono`, callout pola umum.
5. **Penutup** — class `slide-center`, "Terima kasih", chips roadmap bab berikutnya, credit.

Jika bab panjang: pecah menjadi **dua file** (`presentasi-N-a-...` tidak dipakai — gunakan penomoran lanjut, mis. Bagian 1/2 dan 2/2 seperti Bab 5). Pecah hanya jika butuh waktu live-coding lebih dari ±30 menit.

## 6. Catatan Pembicara (Wajib)

**Setiap slide tanpa kecuali** wajib punya:

```html
<aside class="notes">
  ⏱ ±2 menit. Tips mengajar, kuis lisan, analogi, hal yang perlu didemokan live.
</aside>
```

Aturan:

- Selalu awali dengan `⏱ ±X menit.` — total semua slide harus ≈ 30 menit.
- Budget waktu: **±2 menit per slide** (slide judul/ringkasan/penutup ±1 menit).
- Isi minimal satu dari: cara membuka topik, kuis kilat untuk kelas, analogi, atau instruksi demo live.

Verifikasi cepat jumlah slide vs catatan:

```bash
rg -c '<section' presentation/presentasi-N-*.html    # harus = jumlah slide
rg -c 'aside class="notes"' presentation/presentasi-N-*.html  # harus sama
```

## 7. Aturan Konten

1. **Escape HTML di blok kode**: `<` → `&lt;`, `>` → `&gt;`, `&` → `&amp;`. Ini berlaku juga di terminal.
2. **Kode & output mengikuti buku sebagai acuan** (variabel, angka, hasil). Boleh dipangkas barisnya; kode contoh juga boleh diubah — mis. prompt/pesan lebih pendek — jika terlalu panjang atau keluar dari dimensi slide. Logika dan hasil tetap harus sama; jika muat, pakai versi buku apa adanya.
3. Terminal menampilkan interaksi nyata: prompt input ditandai `<span class="in">nilai</span>`.
4. **Fragments** (`.fragment.fade-up`) untuk pengungkapan bertahap — maksimal ~4 per slide, jangan fragment-kan kode utama.
5. Kapasitas slide: maksimal ±13 baris kode ATAU 4 kartu ATAU 1 diagram + 1 callout. Jika lebih, pecah slide.
6. Maksimalkan pengulangan visual antardeck: pola "kode kiri → terminal kanan → callout bawah" adalah default.
7. Istilah teknis Python (`if`, `print()`, `int(input())`) selalu dalam `code.mono`.

## 8. Larangan

- ❌ Tidak mengubah konfigurasi `Reveal.initialize` atau skrip `fitCode` antar deck.
- ❌ Tidak menghapus plugin Notes atau dukungan `?print-pdf`.
- ❌ Tidak menambah dependensi eksternal di luar jsDelivr reveal.js 5.1.0 + Google Fonts.
- ❌ Tidak membuat build tooling, file JS/CSS terpisah, atau gambar biner (pakai SVG inline).
- ❌ Tidak mengganti latar ivory, `--code-bg`, atau font.
- ❌ Tidak ada slide tanpa catatan pembicara.
- ❌ Tidak menerjemahkan kode Python; mengubah kode hanya boleh sebatas memangkas agar muat di slide (lihat §7 aturan 2).

## 9. Checklist Membuat Deck Baru

1. Baca bab sumber (`chapters/chapter_NN.md`) dan catat topik + kode + output + tugas.
2. Rancang tabel slide (nomor, judul, isi, menit) — pastikan total ±30 menit, 14–16 slide.
3. Salin deck terbaru sebagai kerangka (CSS + config + fitCode sudah lengkap).
4. Ganti palet aksen (pasangan baru yang belum dipakai), update blok komentar header, title, dan nilai rgba di gradient `body`.
5. Isi slide mengikuti anatomi §5 dan komponen §4.3; tulis catatan ⏱ di setiap slide.
6. Escape semua `<`, `>`, `&` di kode/terminal.
7. Verifikasi: hitung `<section` vs `aside.notes` (harus sama), buka di browser (navigasi ← →, tekan S untuk notes), cek `?print-pdf`.
8. Pastikan tidak ada teks/code yang meluap (auto-fit membantu, tapi jangan andalkan penuh — ringkas konten atau rewrite kode bila perlu).

## 10. Inventaris Deck

| File                                             | Sumber             | Cakupan                                                                          | Palet            |
| ------------------------------------------------ | ------------------ | -------------------------------------------------------------------------------- | ---------------- |
| `presentasi-1-struktur-kode-dasar.html`          | Bab 5 · Bagian 1/2 | Struktur kode dasar: statement, indentasi, komentar, print/input                 | hijau + cokelat  |
| `presentasi-2-variabel-dan-tipe-data.html`       | Bab 5 · Bagian 2/2 | Variabel, aturan nama, tipe data, type(), konversi                               | biru + kuning    |
| `presentasi-3-operator.html`                     | Bab 6              | Operator aritmatika, perbandingan, logika, gabungan + tugas                      | merah + oranye   |
| `presentasi-4-string.html`                       | Bab 7              | String: kutip, indexing/slicing, fungsi string, format, escape                   | navy + cyan      |
| `presentasi-5-struktur-kontrol-percabangan.html` | Bab 8 · Bagian 1/2 | Percabangan: if, if-else, if-elif-else + studi kasus air/nilai/gaji              | cokelat + maroon |
| `presentasi-6-struktur-kontrol-perulangan.html`  | Bab 8 · Bagian 2/2 | Perulangan: while, for, range(), nested loop, break/continue, menu CLI + latihan | cokelat + maroon |
| `presentasi-7-fungsi.html`                       | Bab 9              | Fungsi: def, pemanggilan, parameter (biasa/default/*args/**kwargs), return, best practices, studi kasus kalkulator & data, sekilas decorator — **durasi panjang ±38 menit, 19 slide** | hijau tua + olive |
| `presentasi-8-struktur-data-list.html`           | Bab 10 · Bagian 1/2 | List: deklarasi, indeks, mutable, method tambah/hapus/gabung, program hari/pesanan, list multidimensi | navy + cyan |
| `presentasi-9-tuple-dan-dictionary.html`         | Bab 10 · Bagian 2/2 | Tuple: immutable dan pemilihan struktur; dictionary: key-value, get(), modifikasi, list berisi dictionary, program pesanan | navy + cyan |
| `presentasi-10-file-dan-format-data.html`         | Bab 11 · Bagian 1/2 | File teks: open/read/write, baris per baris, mode r/w/a, context manager with, JSON dump/load, CSV | merah tua + pink |
| `presentasi-11-path-dan-cli.html`                 | Bab 11 · Bagian 2/2 | Pathlib: cek/buat/telusuri/gabung path; sys.argv; arsitektur File Reader dan Task Manager | merah tua + pink |

Deck berikutnya mulai dari Bab 12 dengan nomor `presentasi-12-...`. Deck dengan durasi non-standar (seperti presentasi 7) tetap satu file; catat penyimpangannya di kolom Cakupan dan blok komentar header.
