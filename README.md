# TaskFlow — Full-Stack Todo List (RESTful JSON API & Fetch API)

Aplikasi pengelola tugas kuliah berbasis web (**TaskFlow**) yang dibangun untuk memenuhi **Modul Praktikum Pertemuan 14 — Pemrograman Web**. Frontend dan backend terintegrasi menggunakan **Fetch API (`async/await`)** tanpa muat ulang halaman penuh (*zero full-page reload*).

## Identitas Mahasiswa

* **Nama:** \[Gede Bagus Indra Tanaya\]
* **NIM:** \[42530034\]
* **Mata Kuliah:** Pemrograman Web

## Teknologi Inti

* **Backend:** Node.js, Express.js
* **Database:** MySQL (`mysql2` Connection Pool & Prepared Statements)
* **Frontend:** HTML5, CSS3, Vanilla JavaScript (ES6+), Fetch API
* **Konfigurasi:** `dotenv`, `nodemon` (development)

## Fitur Utama

* Menampilkan daftar tugas beserta 4 kartu ringkasan statistik (*Total, Aktif, Selesai, Progres*).
* **CRUD Lengkap** (`GET`, `GET/:id`, `POST`, `PUT`, `DELETE`) dengan validasi server & klien.
* Pencarian *real-time* menggunakan **debounce (300ms)** dan filter status (*Semua / Aktif / Selesai*).
* Penanganan **5 UI State Asinkronus** (*Idle, Loading Skeleton, Success, Empty State, Error + Retry*).
* Keamanan dasar: *Prepared Statements* (`?`), rendering DOM aman dengan `textContent` & `DocumentFragment` (anti-XSS), serta pencegahan *double-submit*.
* **Custom Modal** konfirmasi hapus dan notifikasi **Toast** non-blocking (tanpa `alert()` / `confirm()`).
* **Lab Challenge:** \[Tulis fitur yang kamu pilih, misalnya: Overdue Highlight / Bulk Clear / Sorting Dinamis\].

## Struktur Direktori

```text
pemweb-lab14-todo-42530034/
├── config/
│   └── database.js        # Koneksi MySQL Pool berbasis Promise
├── public/
│   ├── index.html         # Antarmuka semantik TaskFlow
│   ├── css/
│   │   └── style.css      # Gaya responsif, skeleton loader & modal
│   └── js/
│       └── app.js         # Fetch API CRUD, 5 UI states & event delegation
├── .env.example           # Contoh konfigurasi environment
├── .gitignore             # Mengabaikan node_modules/ dan .env
├── database.sql           # Skema tabel tasks & data contoh
├── app.js                 # Server Express & RESTful JSON API
├── package.json
└── README.md
```

## Cara Instalasi & Menjalankan Proyek

1. **Clone repositori**

   ```bash
   git clone https://github.com/gusinpng/pemweb-lab14-todo-42530034 
   cd pemweb-lab14-todo-42530034
   ```

2. **Instal dependensi**

   ```bash
   npm install
   ```

3. **Siapkan database MySQL**

   * Jalankan MySQL (XAMPP / Laragon / MySQL Service).
   * Impor atau jalankan file `database.sql` melalui phpMyAdmin, MySQL Workbench, atau DBeaver.

4. **Konfigurasi file `.env`**

   * Salin `.env.example` menjadi `.env`, lalu sesuaikan kredensial MySQL lokalmu:

   ```env
   PORT=3000
   DB_HOST=localhost
   DB_USER=root
   DB_PASSWORD=
   DB_NAME=db_todo_lab14
   ```

5. **Jalankan server**

   ```bash
   npm run dev
   ```

   Akses aplikasi di browser melalui `http://localhost:3000`.

## Kontrak Endpoint RESTful JSON API

| Method | Endpoint | Status Code | Deskripsi |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/tasks?q=&status=` | `200` / `500` | Mengambil daftar tugas (filter `q` & `status`: `all` \| `active` \| `done`) beserta objek `summary`. |
| `GET` | `/api/tasks/:id` | `200` / `400` / `404` | Mengambil detail satu tugas berdasarkan ID numerik valid. |
| `POST` | `/api/tasks` | `201` / `400` / `500` | Memvalidasi payload JSON, menyimpan tugas baru ke MySQL, dan mengembalikan data baru. |
| `PUT` | `/api/tasks/:id` | `200` / `400` / `404` | Memperbarui isi tugas atau mengubah status selesai (`is_done`). |
| `DELETE` | `/api/tasks/:id` | `200` / `400` / `404` | Menghapus tugas berdasarkan ID (`404` jika `affectedRows === 0`). |

> **Catatan Keamanan:** Berkas `.env` dan folder `node_modules/` tidak disertakan di repositori ini. Gunakan `.env.example` sebagai acuan konfigurasi lokal.