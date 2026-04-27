# Seminar Registration App - UTS Pemrograman Mobile 1

Aplikasi Pendaftaran Seminar Mahasiswa berbasis Android yang dibangun menggunakan **Jetpack Compose** dan **Material Design 3**. Aplikasi ini dirancang dengan antarmuka modern menggunakan tema *Glassmorphism* dan gradasi warna biru yang konsisten.

## 🚀 Fitur Utama
- **Autentikasi**: Fitur Login dan Register untuk keamanan akses.
- **Dashboard Utama**: Menampilkan profil singkat pengguna dan kartu informasi event.
- **Form Pendaftaran Seminar**:
  - Input: Nama, Email, No. WhatsApp, Jenis Kelamin (Button-style), dan Topik Seminar (Dropdown).
  - **Validasi Real-time**: Error muncul saat mengetik jika data tidak valid (Email, Phone, Required Fields).
  - **Responsif**: Layout menyesuaikan ukuran layar (HP & Tablet).
- **Dialog Konfirmasi**: Memastikan data sudah benar sebelum dikirim.
- **Halaman Hasil**: Ringkasan data pendaftaran setelah berhasil submit.
- **Profil & Pengaturan**: Dilengkapi dengan menu pengaturan profil dan fitur **Logout**.
- **Bottom Navigation**: Navigasi cepat antara Home, Form Daftar, dan Profil.

## 🛠️ Tech Stack
- **Language**: Kotlin
- **UI Framework**: Jetpack Compose (Material 3)
- **Navigation**: Jetpack Navigation Compose
- **Design Pattern**: Single Activity Architecture

## 🔑 Akun Demo (Hardcoded)
- **Username**: `fathur11`
- **Password**: `naonweh123`

## 🎥 Video Penjelasan (Link)
[Klik di sini untuk menonton video penjelasan kode dan UI](https://youtu.be/tjHviESBQIs)

---

## 📸 Tampilan Aplikasi
Fitur Login
<img width="334" height="743" alt="Screenshot 2026-04-27 190750" src="https://github.com/user-attachments/assets/b34ef4d8-230c-4df5-ba90-f4a3854b9004" />

Fitur Menu/Home
<img width="337" height="748" alt="Screenshot 2026-04-27 191138" src="https://github.com/user-attachments/assets/908231a6-6e29-4f31-8953-7493ae44f882" />

Fitur Register Seminar
<img width="330" height="746" alt="Screenshot 2026-04-27 191214" src="https://github.com/user-attachments/assets/57acc124-9b20-4159-98b2-d00e8ac9d5c8" />

---

## 📂 Struktur Proyek
- `MainActivity.kt`: Pusat kontrol navigasi aplikasi.
- `model/`: Data class untuk menampung informasi pendaftaran.
- `screens/`: Folder berisi semua halaman UI (Login, Register, Home, Form, Result, Profile).
- `ui/theme/`: Konfigurasi tema, warna, tipografi, dan background gradasi.

## ⚙️ Cara Menjalankan
1. Clone repository ini.
2. Buka di **Android Studio Ladybug** atau versi terbaru.
3. Lakukan **Gradle Sync**.
4. Run pada Emulator atau Perangkat Fisik (Android API 24+).

---
**Create by:** [MuhammadFathurrohman]

