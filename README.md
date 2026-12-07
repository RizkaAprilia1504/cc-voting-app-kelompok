# Aplikasi Voting di Container

Project Tugas Besar Cloud Computing

Ilmu Komputer / Sistem Informasi  
FMIPA Universitas Lampung

## Deskripsi

Project ini menggunakan aplikasi contoh resmi Docker, yaitu `example-voting-app`, sebuah aplikasi voting sederhana untuk memilih kucing atau anjing.

Project ini bertujuan mempelajari arsitektur container, simulasi gangguan, monitoring, backup database, serta pembuatan container tambahan.

## Komponen Aplikasi

1. Vote
2. Redis
3. Worker
4. Database PostgreSQL
5. Result
6. Web Kelompok

## Teknologi

- Docker
- Docker Compose
- PostgreSQL
- Redis
- Nginx
- HTML

## Anggota Kelompok

1. Annisa Syifa Hakim - 2417051019
2. Sakinah - 2417051022
3. Khaila Noverisya Nurdi - 2417051024
4. Kirana Aditya Moza - 2417051057
5. Rizka Aprilia - 2417051066

## Menjalankan Aplikasi

Pastikan Docker Desktop sudah berjalan.

Jalankan perintah berikut di folder project:

```bash
docker compose up -d --build
```

Periksa container:

```bash
docker compose ps
```

Aplikasi dapat diakses melalui:

- Voting: http://localhost:8080
- Hasil Voting: http://localhost:8081
- Web Kelompok: http://localhost:8090

## Arsitektur

Aplikasi terdiri dari lima komponen utama dari repository Docker dan satu web tambahan milik kelompok.

Alur utama:
User → Vote → Redis → Worker → PostgreSQL → Result → User

## Sumber

Repository aplikasi asli:
https://github.com/dockersamples/example-voting-app
