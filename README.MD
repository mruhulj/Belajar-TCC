# Cloud Computing Exercises — Node.js & Sequelize

Kumpulan latihan Node.js untuk memahami konsep database dan ORM menggunakan Sequelize, dikerjakan untuk Praktikum Teknologi Cloud Computing.

**Mahasiswa:** Muhammad Ruhul Jadid — 123230046

## Prerequisite

1. Node.js
2. MySQL (via XAMPP)

## Instalasi

```bash
npm init -y
npm install express mysql2 dotenv sequelize
npm i --save-dev nodemon
```

## Struktur Project

```
config/        # Konfigurasi koneksi database (Sequelize)
controllers/   # Logika API
models/        # Query database (Sequelize models)
routes/        # Endpoint API
schema/        # Definisi tabel database
index.js       # Entry point server
```

## Langkah Setup

1. Ubah `.env.example` menjadi `.env`, sesuaikan dengan kredensial database kamu
2. Buat `config/database.js` untuk koneksi Sequelize
3. Buat `schema/User.js` untuk mendefinisikan tabel
4. Buat `models/userModels.js` untuk query
5. Buat `controllers/userController.js` untuk logika API
6. Buat `routes/userRoutes.js` untuk endpoint API
7. Buat `index.js` untuk menjalankan server
8. Buat database terlebih dahulu sebelum menjalankan server
9. Test API menggunakan `api.rest` (extension REST Client)

### Catatan

Bisa juga tanpa nodemon, pakai `node --watch . index.js` — server otomatis restart saat ada perubahan file.

## Tech Stack

Node.js · Express · Sequelize · MySQL
