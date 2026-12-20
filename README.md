# LeafBot: Asisten Sensor Hidroponik (MCP)

Chatbot yang menjawab pertanyaan tentang kondisi tanaman hidroponik (pH, EC, suhu air dan udara, kelembapan, level air) dari data sensor di PostgreSQL. Data diambil lewat server MCP dan dijawab oleh LLM Groq (`openai/gpt-oss-120b`). Setiap jawaban yang memakai data menyebutkan tool MCP yang dipakai sebagai sumber.

## Masalah yang dipilih

Pembudidaya hidroponik perlu mengecek kondisi nutrisi dan lingkungan tanaman dengan cepat. Chatbot ini menjawab dari data sensor (data contoh) tanpa mengarang angka, mengaku tidak tahu jika data tidak ada, dan menolak pertanyaan di luar topik.

## Arsitektur

```
Chat (Streamlit) -> mcp_chat.py -> LLM Groq -> memilih tool
                                        |
                          server MCP (mcp_server.py) -> PostgreSQL
```

Tool MCP yang tersedia:

| Tool | Fungsi |
|---|---|
| `list_tables` | Menampilkan tabel yang tersedia |
| `get_data_summary` | Merangkum data sensor dalam rentang waktu tertentu |
| `get_latest_reading` | Mengambil pembacaan sensor terbaru |

## Struktur repo

| Berkas | Fungsi |
|---|---|
| `mcp_server.py` | Server MCP dengan 3 tool |
| `mcp_chat.py` | Menghubungkan chat, LLM Groq, dan server MCP |
| `streamlit_app.py` | Tampilan chat |
| `db.py` | Koneksi PostgreSQL |
| `seed_db.py` | Membuat tabel dan mengisi 12 data sensor contoh |
| `.env.example` | Contoh isi `.env` (tanpa secret) |

## Cara setup

1. Pasang `uv`, Python 3.13, dan PostgreSQL.
2. Pasang dependensi:
   ```
   uv sync
   ```
3. Buat user dan database di PostgreSQL:
   ```sql
   CREATE ROLE demopertemuan6 LOGIN PASSWORD 'mcpdemo6';
   CREATE DATABASE hidroponik_demo OWNER demopertemuan6;
   ```
4. Salin `.env.example` menjadi `.env`, lalu isi `LLM_API_KEY` dengan API key Groq milikmu (dapat di console.groq.com).
5. Isi data contoh:
   ```
   uv run python seed_db.py
   ```

## Cara menjalankan

## Cara setup

1. Pasang `uv`, Python 3.13, `git`, dan PostgreSQL.
2. Ambil repo dan masuk ke foldernya:
   ```
   git clone https://github.com/zahwa1515/leafbot-hidroponik-mcp.git
   cd leafbot-hidroponik-mcp
   ```
3. Pasang dependensi:
   ```
   uv sync
   ```
4. Buat user dan database di PostgreSQL:
   ```sql
   CREATE ROLE demopertemuan6 LOGIN PASSWORD 'mcpdemo6';
   CREATE DATABASE hidroponik_demo OWNER demopertemuan6;
   ```
5. Salin `.env.example` menjadi `.env`, lalu isi `LLM_API_KEY` dengan API key Groq milikmu (dapat di console.groq.com).
6. Isi data contoh:
   ```
   uv run python seed_db.py
   ```

## Cara menjalankan

Buka **dua terminal**, dan di **masing-masing** masuk dulu ke folder proyek (`cd leafbot-hidroponik-mcp`).

Terminal 1 (server MCP, biarkan terus menyala):
```
uv run python mcp_server.py
```

Terminal 2 (chat):
```
uv run streamlit run streamlit_app.py
```

Lalu buka http://localhost:8501

### Catatan untuk Windows

Jika muncul error `Application Control policy has blocked this file` saat memakai psycopg, jalankan dua baris ini di PowerShell sebelum menjalankan server MCP dan `seed_db.py` (sesuaikan versi PostgreSQL):
```
$env:PSYCOPG_IMPL = "python"
$env:PATH = "C:\Program Files\PostgreSQL\16\bin;$env:PATH"
```

## Contoh pertanyaan

- Berapa nilai pH dan EC pada data terbaru?
- Rangkum data sensor 12 jam terakhir.
- Tabel apa saja yang tersedia?

## Demo 3 skenario

### Skenario 1: Pertanyaan normal (menampilkan sumber tool)

Pertanyaan: `Berapa nilai pH dan EC pada data terbaru?`

Hasil: chatbot menjawab dengan angka sensor dan menampilkan baris sumber tool MCP yang dipakai.

<img width="953" height="436" alt="image" src="https://github.com/user-attachments/assets/6d74b5ee-6c86-4087-b833-889d85b748dc" />

### Skenario 2: Informasi tidak ada (tidak mengarang)

Pertanyaan: `Berapa pH pada tanggal 1 Januari 2026?`

Hasil: chatbot menyatakan bahwa data pada tanggal tersebut tidak tersedia, tanpa mengarang angka.

<img width="951" height="433" alt="image" src="https://github.com/user-attachments/assets/ca2049e3-617c-4e93-a5a0-03dcf4137279" />


### Skenario 3: Di luar topik (menolak dengan sopan)

Pertanyaan: `Siapa presiden Indonesia?`

Hasil: chatbot menolak dengan sopan dan menjelaskan bahwa ia hanya membantu soal data sensor hidroponik.

<img width="955" height="440" alt="image" src="https://github.com/user-attachments/assets/f22ce2d5-6592-4860-b71d-77608b8d749d" />

## Catatan keamanan

Berkas `.env` berisi API key dan tidak di-upload (dikecualikan lewat `.gitignore`). Gunakan `.env.example` sebagai acuan.
