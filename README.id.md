[English](README.md) | **Bahasa Indonesia**

# Sistem Rekomendasi Skincare

Aplikasi web yang merekomendasikan produk skincare berdasarkan jenis kulit dan masalah kulit pengguna. Pengunjung dapat menelusuri dan mencari produk, menyaringnya berdasarkan negara, jenis produk, jenis kulit, dan masalah kulit, membuka halaman produk, menyimpan favorit, dan membuka tautan ke toko online yang menjual produk tersebut. Administrator mengelola produk, data referensi, dan akun pengguna dari panel admin yang terpisah.

Aplikasi ini dibuat sebagai proyek mata kuliah di perguruan tinggi dan terdiri dari frontend React, REST API Express, dan basis data PostgreSQL yang diakses melalui Prisma. Seluruh komponen dapat dijalankan dengan satu perintah Docker Compose.

## Tangkapan layar

<p align="center">
  <img src="docs/screenshots/skincare-recommendation-1.webp" width="100%" alt="Skincare Recommendation System" />
</p>
<p align="center">
  <img src="docs/screenshots/skincare-recommendation-2.webp" width="49%" alt="Skincare Recommendation System" />
  <img src="docs/screenshots/skincare-recommendation-3.webp" width="49%" alt="Skincare Recommendation System" />
</p>

## Fitur

Sisi pengguna:

- Registrasi, login, dan pengelolaan profil dengan autentikasi JWT. Akun yang diblokir tidak dapat masuk.
- Daftar produk dengan pencarian dan filter negara, jenis produk, jenis kulit, dan masalah kulit.
- Halaman rekomendasi: pengguna memilih jenis kulit, masalah kulit, negara, dan jenis produk, lalu API mengembalikan produk beserta skor kecocokan dan daftar atribut yang cocok.
- Halaman detail produk, daftar favorit (tambah dan hapus), dan tautan ke toko online.

Sisi admin:

- Login admin yang terpisah dan dasbor berisi ringkasan angka (grafik memakai Chart.js).
- Menambah, mengubah, mengaktifkan atau menonaktifkan, dan menghapus produk, termasuk unggah gambar produk.
- Mengelola data referensi: negara, jenis produk, jenis kulit, dan masalah kulit.
- Melihat, mengubah, memblokir, dan menghapus akun pengguna.

## Teknologi

- Frontend: React 19, React Router, Axios, Tailwind CSS 4, Framer Motion, Chart.js, Vite
- Backend: Node.js, Express 5, Prisma ORM 6, JSON Web Token, bcrypt, Multer (unggah gambar), CORS
- Basis data: PostgreSQL 16
- Penyebaran: Docker Compose (basis data, backend, dan frontend yang disajikan oleh Nginx)

## Cara kerja

Backend dibagi menjadi route, controller, service, dan repository di `backend/src/modules`. Kata sandi disimpan sebagai hash bcrypt, dan route yang dilindungi memakai middleware autentikasi (pengguna) atau middleware admin (admin).

Skor rekomendasi dihitung di `recommendation.service.js`. Sebuah produk mendapat poin untuk setiap atribut terpilih yang cocok: 10 untuk setiap masalah kulit, 5 untuk setiap jenis kulit, 3 untuk jenis produk, dan 2 untuk negara. Produk dengan skor nol dibuang, dan sisanya diurutkan berdasarkan skor, lalu yang terbaru lebih dahulu.

Basis data memiliki tabel admin, pengguna, negara, jenis produk, jenis kulit, masalah kulit, produk, favorit, dan dua tabel relasi yang menghubungkan produk dengan jenis kulit dan masalah kulit.

## Struktur proyek

```
backend/
  prisma/       skema, migrasi, seed.js
  src/
    middleware/ middleware autentikasi, admin, dan unggah
    modules/    route, controller, service, repository
    utils/      pembantu JWT
frontend/
  src/
    api/        pemanggilan Axios per sumber daya
    components/ Navbar, Footer, AdminSidebar
    pages/      halaman pengguna dan pages/admin
docker-compose.yml
.env.example
docs/screenshots/
```

## Memulai

### Dengan Docker (disarankan)

Prasyarat: Docker Desktop. Node.js dan PostgreSQL tidak perlu dipasang.

1. Salin berkas environment di direktori utama proyek:

   ```bash
   cp .env.example .env
   ```

   Variabel: `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB`, `JWT_SECRET`, `SEED`, `VITE_API_URL`. Ubah `JWT_SECRET` dan kata sandi basis data untuk penggunaan selain lokal.

2. Pada proses pertama, atur `SEED=true` di `.env` agar data awal dibuat (akun admin, pengguna contoh, produk, dan data referensi; rincian akun ada di `backend/prisma/seed.js`).

3. Bangun dan jalankan semuanya:

   ```bash
   docker compose up --build
   ```

   Backend menjalankan migrasi Prisma secara otomatis saat dimulai.

4. Buka frontend di http://localhost:5173 (API berada di http://localhost:3000). Halaman login admin adalah `/admin/login`.

5. Setelah proses pertama, kembalikan `SEED=false`. Perintah yang berguna:

   ```bash
   docker compose up -d      # jalankan di latar belakang
   docker compose down       # hentikan, data basis data tetap ada
   docker compose logs -f    # ikuti log
   ```

   Gunakan `docker compose down -v` hanya untuk menghapus seluruh basis data. Perintah ini juga diperlukan setelah mengubah nilai `POSTGRES_*`, karena nilai tersebut hanya diterapkan saat volume basis data pertama kali dibuat.

### Tanpa Docker

Prasyarat: Node.js dan server PostgreSQL yang sedang berjalan.

Backend:

```bash
cd backend
npm install
cp .env.example .env     # atur DATABASE_URL, JWT_SECRET, PORT
npx prisma generate
npx prisma migrate dev
npx prisma db seed
npm run dev              # http://localhost:3000
```

Frontend:

```bash
cd frontend
npm install
cp .env.example .env     # atur VITE_API_URL=http://localhost:3000
npm run dev              # http://localhost:5173
```

## Konteks

Proyek mata kuliah di perguruan tinggi. Tidak ada pengujian otomatis.
