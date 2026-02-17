# RoomBooking Project

## Deskripsi
RoomBooking adalah aplikasi untuk melakukan pemesanan ruangan. Project ini terdiri dari backend (ASP.NET Core), frontend (React + TypeScript), dan dokumentasi (Docs).

## Arsitektur
Frontend (React) → Backend (ASP.NET Core) → Database (SQL Server/SQLite)

## Teknologi
- Backend: ASP.NET Core, Entity Framework, AutoMapper, DTO
- Frontend: React + TypeScript
- Database: SQL Server / SQLite
- Infra: Docker, GitHub Actions

## Alur Kerja
1. User login
2. User memilih ruangan
3. User melakukan booking
4. Data tersimpan di database

## API Spec
- `GET /api/rooms` → ambil daftar ruangan
- `POST /api/rooms` → tambah ruangan
- `PUT /api/rooms/{id}` → update ruangan
- `DELETE /api/rooms/{id}` → hapus ruangan
- `POST /api/auth/login` → login user

## Cara Menjalankan
- Backend: `dotnet run`
- Frontend: `npm start`

## Refleksi
Project ini mengajarkan integrasi backend dan frontend, penggunaan DTO, AutoMapper, serta dokumentasi workflow dengan Project Board.
