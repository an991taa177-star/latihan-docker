# Latihan Docker & Docker Compose

Aplikasi web Flask + PostgreSQL + Mailpit yang dijalankan menggunakan Docker Compose.

## Cara Menjalankan dari Nol (5 Langkah)

1. Masuk ke folder `compose-stack`, lalu salin `.env.example` menjadi `.env` dan sesuaikan password bila perlu:
   `cd ~/latihan-docker/compose-stack && cp .env.example .env`
2. Buat volume bernama `pgdata_latihan` agar data database tetap bertahan:
   `docker volume create pgdata_latihan`
3. Bangun dan jalankan layanan (`db`, `app`, dan `mailpit`):
   `docker compose up -d --build`
4. Periksa status kontainer serta uji endpoint `/health` dan `/`:
   `docker compose ps && curl -i http://127.0.0.1:8000/health && curl -s http://127.0.0.1:8000/ ; echo`
5. Hentikan stack saat selesai tanpa menghapus volume `pgdata_latihan`:
   `docker compose down`
hai docker
