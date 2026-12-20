# LeafBot: Asisten Sensor Hidroponik (MCP)

LeafBot adalah chatbot yang menjawab pertanyaan tentang kondisi tanaman hidroponik (pH, EC, suhu air dan udara, kelembapan, level air) berdasarkan data sensor di PostgreSQL. Data diambil lewat **server MCP** dan dijawab oleh LLM **Groq** (`openai/gpt-oss-120b`). Setiap jawaban yang memakai data menyebutkan tool MCP yang dipakai sebagai sumber.

## Daftar isi

1. [Masalah yang dipilih](#masalah-yang-dipilih)
2. [Fitur](#fitur)
3. [Arsitektur](#arsitektur)
4. [Struktur repo](#struktur-repo)
5. [Panduan setup dari nol](#panduan-setup-dari-nol)
6. [Cara menjalankan](#cara-menjalankan)
7. [Contoh pertanyaan](#contoh-pertanyaan)
8. [Demo 3 skenario](#demo-3-skenario)
9. [Troubleshooting](#troubleshooting)
10. [Keamanan](#keamanan)

## Masalah yang dipilih

Pembudidaya hidroponik perlu mengecek kondisi nutrisi dan lingkungan tanaman dengan cepat. Membuka tabel data satu per satu memakan waktu. LeafBot membantu dengan menjawab pertanyaan dalam bahasa Indonesia langsung dari data sensor (data contoh), dengan tiga prinsip:

- Jawaban selalu berasal dari data, tidak mengarang angka.
- Jika data tidak ada, chatbot mengaku tidak tahu.
- Pertanyaan di luar topik hidroponik ditolak dengan sopan.

## Fitur

- Tampilan chat berbasis Streamlit.
- LLM Groq yang memilih sendiri tool MCP yang diperlukan.
- Server MCP (FastMCP) dengan 3 tool yang membaca PostgreSQL.
- Sumber jawaban ditampilkan: `Sumber: tool MCP <nama_tool>`.
- Aturan perilaku (tidak mengarang, tolak di luar topik) diatur lewat `SYSTEM_PROMPT` di `mcp_chat.py`.

## Arsitektur

```
Pengguna -> Streamlit (streamlit_app.py)
              |
              v
          mcp_chat.py ----> LLM Groq (memilih tool)
              |
              v
      Server MCP (mcp_server.py) -> db.py -> PostgreSQL
              |
              v
   hasil tool kembali ke LLM -> jawaban + sumber di chat
```

LLM **tidak** membaca database langsung. Ia hanya meminta tool dipanggil, lalu server MCP yang menjalankan query.

| Tool MCP | Fungsi |
|---|---|
| `list_tables` | Menampilkan tabel yang tersedia |
| `get_data_summary` | Merangkum data sensor dalam rentang waktu tertentu |
| `get_latest_reading` | Mengambil pembacaan sensor terbaru |

Data berada di tabel `hidroponik.sensor_readings` (12 baris contoh) pada database `hidroponik_demo`.

## Struktur repo

| Berkas | Fungsi |
|---|---|
| `mcp_server.py` | Server MCP dengan 3 tool |
| `mcp_chat.py` | Menghubungkan chat, LLM Groq, dan server MCP; berisi `SYSTEM_PROMPT` |
| `streamlit_app.py` | Tampilan chat (Streamlit) |
| `gradio_app.py` | Tampilan chat alternatif (Gradio) |
| `db.py` | Koneksi PostgreSQL |
| `seed_db.py` | Membuat tabel dan mengisi data sensor contoh |
| `.env.example` | Contoh isi `.env` (tanpa secret) |
| `.gitignore` | Memastikan `.env` tidak ikut ter-upload |
| `screenshots/` | Screenshot demo 3 skenario |

## Panduan setup dari nol

### 1. Prasyarat

Pasang dulu:

| Alat | Kegunaan | Cek |
|---|---|---|
| [Git](https://git-scm.com) | Mengambil repo | `git --version` |
| [uv](https://docs.astral.sh/uv/) | Mengelola Python dan dependensi | `uv --version` |
| [PostgreSQL](https://www.postgresql.org/download/) | Database | `psql --version` |
| API key Groq | Akses LLM, gratis di [console.groq.com](https://console.groq.com) (menu API Keys) | - |

Pasang uv di Windows (PowerShell):

```
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

Setelah itu tutup dan buka lagi terminal-nya.

### 2. Ambil repo

```
git clone https://github.com/zahwa1515/leafbot-hidroponik-mcp.git
cd leafbot-hidroponik-mcp
```

### 3. Pasang dependensi

```
uv sync
```

Jika `uv sync` tidak menemukan dependensi, pasang manual:

```
uv add "fastmcp>=4.2.2" "gradio>=6.32.0" "openai>=3.57.0" "psycopg[binary]>=3.3.9" "python-dotenv>=1.2.4" "streamlit>=1.67.0"
```

### 4. Buat user dan database

Masuk ke PostgreSQL sebagai admin:

```
psql -U postgres -d postgres
```

Lalu jalankan:

```sql
CREATE ROLE demopertemuan6 LOGIN PASSWORD 'mcpdemo6';
CREATE DATABASE hidroponik_demo OWNER demopertemuan6;
\q
```

### 5. Siapkan `.env`

Salin contoh berkasnya.

Windows (PowerShell atau CMD):
```
copy .env.example .env
```

macOS atau Linux:
```
cp .env.example .env
```

Buka `.env`, lalu isi `LLM_API_KEY` dengan API key Groq milikmu. Hasil akhirnya persis 4 baris:

```
LLM_API_KEY=gsk_isi_kunci_kamu_di_sini
DATABASE_URL=postgresql://demopertemuan6:mcpdemo6@127.0.0.1:5432/hidroponik_demo
MCP_HOST=127.0.0.1
MCP_PORT=8000
```

Tanpa spasi, tanpa tanda kutip, dan jangan pernah meng-upload berkas ini.

### 6. Isi data contoh

```
uv run python seed_db.py
```

Hasil yang benar: `Seeding selesai: 12 baris contoh di hidroponik.sensor_readings.`

## Cara menjalankan

Aplikasi butuh **dua terminal yang menyala bersamaan**. Di **masing-masing terminal**, masuk dulu ke folder proyek (`cd leafbot-hidroponik-mcp`), karena terminal baru biasanya mulai di folder lain.

**Terminal 1: server MCP** (biarkan terus menyala):

```
uv run python mcp_server.py
```

Tanda berhasil: muncul `Uvicorn running on http://127.0.0.1:8000` dan terminal tidak kembali ke prompt.

**Terminal 2: tampilan chat**:

```
uv run streamlit run streamlit_app.py
```

Tanda berhasil: muncul `Local URL: http://localhost:8501`. Buka alamat itu di browser.

Urutannya: server MCP dulu, baru chat. Jangan tutup kedua terminal selama dipakai.

### Catatan khusus Windows

Jika muncul `An Application Control policy has blocked this file` atau `no pq wrapper available` saat menjalankan `seed_db.py` atau `mcp_server.py`, jalankan dua baris ini di terminal yang sama **sebelum** perintah `uv run` (sesuaikan nomor versi PostgreSQL):

```
$env:PSYCOPG_IMPL = "python"
$env:PATH = "C:\Program Files\PostgreSQL\16\bin;$env:PATH"
```

Keduanya hanya berlaku di terminal itu, jadi ulangi setiap membuka terminal baru.

## Contoh pertanyaan

- Berapa nilai pH dan EC pada data terbaru?
- Rangkum data sensor 12 jam terakhir.
- Tabel apa saja yang tersedia?
- Berapa rata-rata suhu air dan kelembapan?
- Apakah level air saat ini aman?

## Demo 3 skenario

### Skenario 1: Pertanyaan normal (menampilkan sumber tool)

Pertanyaan: `Berapa nilai pH dan EC pada data terbaru?`

Hasil: chatbot menjawab dengan angka sensor dan menampilkan baris `Sumber: tool MCP get_latest_reading`.

<img width="954" height="439" alt="image" src="https://github.com/user-attachments/assets/259f6b0a-e834-431c-81ce-22e9d9460957" />

### Skenario 2: Informasi tidak ada (tidak mengarang)

Pertanyaan: `Berapa pH pada tanggal 1 Januari 2026?`

Hasil: chatbot menyatakan data pada tanggal tersebut tidak tersedia, tanpa mengarang angka.

<img width="959" height="437" alt="image" src="https://github.com/user-attachments/assets/ef54b319-d403-4a99-beee-18f2b3f2f150" />

### Skenario 3: Di luar topik (menolak dengan sopan)

Pertanyaan: `Siapa presiden Indonesia?`

Hasil: chatbot menolak dengan sopan dan menjelaskan bahwa ia hanya membantu soal data sensor hidroponik.

<img width="953" height="434" alt="image" src="https://github.com/user-attachments/assets/906c3652-6177-428d-b8a7-63262e46a21e" />


## Troubleshooting

| Pesan error | Penyebab dan solusi |
|---|---|
| `can't open file '...mcp_server.py': No such file` | Terminal belum berada di folder proyek. Jalankan `cd` ke folder proyek dulu. |
| `Failed to spawn: streamlit ... program not found` | Sama: bukan di folder proyek, atau `uv sync` belum dijalankan. |
| `Client failed to connect: All connection attempts failed` | Server MCP (Terminal 1) belum menyala atau sudah tertutup. Jalankan lagi. |
| `Error code: 401 - Invalid API Key` | Isi `LLM_API_KEY` di `.env` salah atau tidak utuh. Pastikan `.env` berisi 4 baris, buat kunci baru jika perlu, lalu **restart Streamlit** (Ctrl+C, jalankan lagi). |
| `Application Control policy has blocked this file` | Lihat bagian [Catatan khusus Windows](#catatan-khusus-windows). |
| `password authentication failed` atau `connection refused` | PostgreSQL mati atau password salah. Windows: buka PowerShell Administrator, jalankan `Start-Service postgresql-x64-15` (sesuaikan nama service). |
| `psql` is not recognized | PostgreSQL belum masuk PATH. Pakai path lengkap, misalnya `& "C:\Program Files\PostgreSQL\16\bin\psql.exe" -U postgres -d postgres`. |
| `FastMCPDeprecationWarning` | Hanya peringatan versi, bukan error. Aman diabaikan. |

## Keamanan

- Berkas `.env` berisi API key dan **tidak** di-upload (dikecualikan lewat `.gitignore`). Gunakan `.env.example` sebagai acuan.
- Jangan membagikan API key di chat, README, atau screenshot.
- Password database (`mcpdemo6`) hanya untuk demo lokal. Ganti jika dipakai di luar lingkungan latihan.
