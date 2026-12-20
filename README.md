\# LeafBot: Asisten Sensor Hidroponik (MCP)



Chatbot yang menjawab pertanyaan tentang kondisi tanaman hidroponik (pH, EC, suhu, kelembapan, level air) dari data sensor di PostgreSQL. Data diakses lewat server MCP dan dijawab oleh LLM Groq (`openai/gpt-oss-120b`).



\## Masalah yang dipilih

Pembudidaya hidroponik perlu mengecek kondisi nutrisi dan lingkungan tanaman dengan cepat. Chatbot ini menjawab dari data sensor (data contoh) tanpa mengarang angka, dan menyebutkan tool MCP yang dipakai sebagai sumber.



\## Arsitektur

Chat (Streamlit) -> `mcp\_chat.py` -> LLM Groq -> memilih tool -> server MCP (`mcp\_server.py`) -> PostgreSQL



Tool MCP: `list\_tables`, `get\_data\_summary`, `get\_latest\_reading`.



\## Cara setup

1\. Pasang `uv`, Python 3.13, dan PostgreSQL.

2\. Pasang dependensi: `uv sync`

3\. Buat user `demopertemuan6` (password `mcpdemo6`) dan database `hidroponik\_demo`.

4\. Salin `.env.example` menjadi `.env`, lalu isi `LLM\_API\_KEY` dengan API key Groq milikmu.

5\. Isi data contoh: `uv run python seed\_db.py`



\## Cara menjalankan

Terminal 1 (server MCP): `uv run python mcp\_server.py`



Terminal 2 (chat): `uv run streamlit run streamlit\_app.py`



Buka http://localhost:8501



\## Contoh pertanyaan

\- Berapa nilai pH dan EC pada data terbaru?

\- Rangkum data sensor 12 jam terakhir.

\- Tabel apa saja yang tersedia?



\## Demo 3 skenario



\*\*1. Pertanyaan normal (menampilkan sumber tool)\*\*



!\[skenario 1](screenshots/skenario-1.png)



\*\*2. Informasi tidak ada (tidak mengarang)\*\*



!\[skenario 2](screenshots/skenario-2.png)



\*\*3. Di luar topik (menolak dengan sopan)\*\*



!\[skenario 3](screenshots/skenario-3.png)



\## Catatan keamanan

Berkas `.env` berisi API key dan tidak di-upload (lihat `.gitignore`). Gunakan `.env.example` sebagai acuan.

