# Tour-Travel

Website Tour and Travel berbasis web yang dikembangkan menggunakan Laravel sebagai Backend dan Vue.js sebagai Frontend.

## Tech Stack

**Backend**
- PHP
- Laravel 11
- Laravel Sanctum

**Frontend**
- Vue.js 3
- Vue Router
- Axios
- Vite

## Features

- Menampilkan informasi wisata (Tours).
- Menambahkan, mengedit, dan menghapus data wisata.
- Menampilkan data pemesanan (Bookings).
- Menambahkan, mengedit, dan menghapus data pemesanan.
- Upload gambar wisata.

## Project Structure

```text
Tour-Travel/
├── backend_tour/    # Laravel Backend
├── frontend_tour/   # Vue.js Frontend
└── README.md
```

## Installation

### Backend (Laravel)

```bash
cd backend_tour
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate
php artisan storage:link
php artisan serve
```

### Frontend (Vue.js)

```bash
cd frontend_tour
npm install
npm run dev
```

## Repository

GitHub: https://github.com/septindwikurnia/Tour-Travel

---

Developed by **Septin Dwi Kurnia**.
