# 🎟️ Bioskop API (Tubes PBO)

REST API untuk sistem pemesanan tiket bioskop, dibuat dengan **Spring Boot** sebagai Tugas Besar mata kuliah **Pemrograman Berorientasi Objek (PBO)**.

API ini dipakai oleh frontend [movtix-cinema-booking-web](https://github.com/JeffryVisnu/movtix-cinema-booking-web) (React).

## ✨ Fitur

- Manajemen bioskop dan film (termasuk unggah poster)
- Jadwal tayang per film dan bioskop
- Cek ketersediaan kursi per jadwal
- Transaksi pembelian tiket
- Pembuatan QR code untuk tiket

## 🛠️ Teknologi

- Java 21
- Spring Boot 3.4 (Web, Data JPA)
- MySQL
- Maven

## 🚀 Menjalankan Secara Lokal

1. Buat database MySQL, lalu buat file `src/main/resources/application.properties`:

   ```properties
   spring.datasource.url=jdbc:mysql://localhost:3306/bioskop
   spring.datasource.username=root
   spring.datasource.password=
   spring.jpa.hibernate.ddl-auto=update
   ```

2. Jalankan aplikasi:

   ```bash
   ./mvnw spring-boot:run
   ```

API berjalan di `http://localhost:8080` dan menerima request dari `http://localhost:3000` (frontend MovTix).

## 📡 Endpoint Utama

| Method | Endpoint | Keterangan |
|---|---|---|
| GET | `/film` | Daftar film |
| GET | `/film/{id}` | Detail film |
| GET | `/film/{idFilm}/poster` | Poster film |
| POST | `/film/upload` | Tambah film + poster |
| DELETE | `/film/{idFilm}` | Hapus film |
| GET / POST | `/bioskop` | Daftar / tambah bioskop |
| GET | `/bioskop/{idBioskop}` | Detail bioskop |
| POST | `/bioskop/{bioskopId}/film/{filmId}/jadwal` | Tambah jadwal tayang |
| GET | `/jadwal/film/{idFilm}/bioskop/{idBioskop}` | Jadwal film di bioskop |
| GET | `/jadwal/{id}/kursi-tersedia` | Kursi yang masih tersedia |
| GET | `/kursi/jadwal/{idJadwal}` | Kursi per jadwal |
| POST | `/transaksi/buat` | Buat transaksi tiket |
| GET | `/transaksi`, `/transaksi/{id}` | Daftar / detail transaksi |

## 📁 Struktur

```
src/main/java/com/bioskop/bioskop
├── controller   REST controller
├── model        Film, Bioskop, Jadwal, Kursi, Tiket, Transaksi, QRGenerator
├── repository   Spring Data JPA repository
├── dto          Data transfer object
└── exception    Global exception handler
```
