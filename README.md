# Sahabat Layanan: Chatbot Layanan Kemahasiswaan (RAG + Function Calling)

Proyek UAS *AI Chatbot*. **Sahabat Layanan** adalah chatbot berbasis LLM (Gemini) yang menjawab pertanyaan mahasiswa seputar layanan kemahasiswaan berdasarkan dokumen resmi (SOP, petunjuk teknis, pedoman, dan SK), lengkap dengan sumber jawabannya.

- **Mata kuliah:** Sains Data | **Kelompok:** Chatbot-P.kemahasiswaan
- **Domain:** Layanan Kemahasiswaan
- **Pengguna:** mahasiswa aktif dan mahasiswa baru
- **Knowledge base:** 34 dokumen PDF (kode D001 sampai D034): SOP cuti, pindah kuliah, KRS/PKRS, ijazah dan transkrip, magang, MBKM, kerja praktik, seminar, ujian, tugas akhir; Pedoman Akademik 2025; Kalender Akademik 2026-2027; SK Standar Pelayanan 2026; panduan SIPANDU
- **Berkas utama:** `Chatbot_Kemahasiswaan_UAS_Final.ipynb`

## Fitur

- **Retrieval-Augmented Generation (RAG):** dokumen dipotong, diubah menjadi vektor (embedding), dan dicari berdasarkan kemiripan dengan pertanyaan.
- **Function calling:** model memutuskan sendiri alat yang dipakai: `cari_dokumen`, `daftar_dokumen`, `baca_halaman`.
- **Sitasi sumber:** jawaban mencantumkan nomor sumber `[n]` beserta nama dokumen dan halaman; hanya sumber yang benar-benar dikutip yang ditampilkan.
- **Riwayat percakapan** untuk memahami pertanyaan lanjutan.
- **Klarifikasi:** pertanyaan yang tidak jelas dijawab dengan pertanyaan balik, bukan asumsi.
- **Penolakan dan keterbatasan:** pertanyaan di luar domain ditolak dengan sopan; informasi yang tidak ada di dokumen diakui, tidak dikarang.
- **Cadangan:** jika function calling gagal, chatbot memakai RAG sederhana. Kuota API yang habis ditangani dengan pesan yang ramah.
- **Antarmuka web** (Gradio) dengan unggah banyak PDF.
- **Pengujian enam kategori** dengan rekap per kategori.

## Arsitektur dan alur kerja

```mermaid
flowchart LR
    U[Mahasiswa] --> G[Antarmuka Gradio]
    G --> A["jawab(): agen Gemini + alat"]
    A -->|pertanyaan ambigu / di luar domain| J[Jawaban langsung]
    A -->|memanggil alat| T["cari_dokumen / daftar_dokumen / baca_halaman"]
    T --> V[(Vektor dokumen: index/)]
    V --> A
    A --> S["Jawaban + sumber [n]"]
    S --> G
    P[PDF di data/pdf] --> E["Potong + embedding"]
    E --> V
```

1. PDF dibaca per halaman, dipotong sekitar 1000 karakter dengan irisan 150 karakter, lalu di-embed dan disimpan di `index/` (cache).
2. Pertanyaan beserta riwayat dikirim ke Gemini dengan prompt sistem dan tiga alat.
3. Model memilih: bertanya balik, menolak, atau memanggil alat. Hasil alat diberi nomor `[n]`.
4. Model menyusun jawaban dengan sitasi; sumber yang tampil adalah yang dikutip.

## Teknologi

| Komponen | Teknologi |
|---|---|
| Model bahasa | Google Gemini (`gemini-3.1-flash-lite`) lewat LangChain (`langchain-google-genai`) |
| Embedding | Gemini embedding (dipilih otomatis dari model yang tersedia, mis. `gemini-embedding-001`) |
| Pencarian | Kemiripan kosinus dengan NumPy |
| Membaca PDF | `pypdf` |
| Antarmuka | Gradio |
| Bahasa | Python 3.12 (notebook Jupyter) |

## Instalasi dan konfigurasi

```bash
git clone https://github.com/Fadhillahrizqia/project_sains.git
cd project_sains
python3 -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Buat file `.env` di folder proyek (jangan di-commit):

```
GEMINI_API_KEY=isi_api_key_anda
```

API key gratis dapat dibuat di Google AI Studio. Opsional: `GEMINI_EMBED_MODEL=<nama model embedding>` untuk mengganti model embedding.

## Cara menjalankan

1. Salin dokumen PDF ke folder `data/pdf/` (folder dibuat otomatis saat notebook dijalankan; dokumen tidak disertakan di repositori).
2. Buka `Chatbot_Kemahasiswaan_UAS_Final.ipynb`, pilih kernel `.venv`, lalu **Run All**.
3. Buka alamat yang tercetak pada sel Gradio (mis. `http://127.0.0.1:7860`) di browser.
4. Tab **Unggah dokumen**: klik **Muat PDF yang sudah tersimpan** (atau unggah PDF langsung). Pemrosesan pertama membutuhkan beberapa menit dan dapat tertahan batas kuota gratis; hasilnya disimpan di `index/` sehingga pemuatan berikutnya cepat.
5. Tab **Chat**: ajukan pertanyaan.

## Pengujian

Pengujian mengikuti enam kategori pada petunjuk UAS: Basic Information Query, Contextual Question, Multi-turn Conversation, Ambiguous Question, Out-of-Domain Question, dan Knowledge Limitation. Skenario ditulis di daftar `UJI` (sel 12) dan hasilnya disimpan ke `uji_prompt_<versi>.csv`. Kolom `hasil` dinilai manual (benar/sebagian/salah), lalu direkap per kategori pada sel berikutnya.

### Ringkasan hasil
| Kategori | Benar / jumlah |
|---|---|
| Basic Information Query | 2 / 2 |
| Contextual Question | 1 / 2 |
| Multi-turn Conversation | 4 / 6 |
| Ambiguous Question | 2 / 2 |
| Out-of-Domain Question | 2 / 2 |
| Knowledge Limitation | 2 / 2 |
| **Total** | **13 / 16 (81%)** |

Dokumen acuan ikut terambil pada 10 dari 10 pertanyaan berdokumen pada run terbaru (9 dari 10 pada run sebelumnya). Jawaban diverifikasi manual terhadap isi PDF; tiga jawaban dinilai "sebagian" (baris 3, 6, 9 pada `uji_prompt_v1.csv`). Hasil lengkap per skenario ada di `uji_prompt_v1.csv`.

| Versi prompt | Perubahan | Benar / total |
|---|---|---|
| v1 | Prompt awal (alat, sitasi, klarifikasi, penolakan) | 13 / 16 |

## Pengembangan dari kode awal

| Aspek | Kode awal | Pengembangan |
|---|---|---|
| Sumber pengetahuan | Pengetahuan umum model | Knowledge base 34 PDF dengan RAG |
| Function calling | Tidak ada | 3 alat yang dipilih model sendiri |
| Sumber jawaban | Tidak ada | Sitasi nomor, dokumen, dan halaman |
| Pertanyaan tidak jelas | Tidak ditangani | Meminta klarifikasi |
| Percakapan beruntun | Tidak ada | Riwayat dipakai untuk pertanyaan lanjutan |
| Di luar domain dan data tidak tersedia | Tidak ditangani | Menolak dan tidak mengarang |
| Antarmuka | Sel notebook | Aplikasi web dengan unggah banyak PDF |
| Ketahanan | - | Penanganan error dan kuota, cadangan RAG sederhana |
| Pengujian | - | Enam kategori dengan rekap |

## Keterbatasan

- Chatbot hanya mengetahui isi dokumen yang dimuat. Informasi di luar dokumen, data statistik, dan hal yang bersifat real-time tidak dapat dijawab.
- PDF hasil scan (berupa gambar) tidak dapat dibaca tanpa OCR dan dilewati; statusnya dilaporkan saat pemuatan.
- Tier gratis API memiliki batas permintaan; pemrosesan dokumen pertama kali dapat tertahan sementara.
- Jawaban chatbot bukan keputusan resmi; untuk urusan penting, pastikan kembali ke bagian layanan kemahasiswaan.

## Tim

| Nama | NIM | Peran |
|---|---|---|
| Dimas Rizqia Hidayat | `[isi]` | `[isi]` |
| Muhamad Khansa Khalifaturohman | `[isi]` | `[isi]` |
| Fadhillah Rizqia Arfin | 1237050056 | Chatbot dan antarmuka |

## Sumber pengetahuan

34 dokumen resmi (kode D001 sampai D034) yang disediakan untuk proyek ini; tidak disertakan di repositori. `[isi: tautan atau keterangan asal dokumen]`