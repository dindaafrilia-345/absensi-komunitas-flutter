# 📱 Aplikasi Absensi Komunitas / UKM

Aplikasi Absensi Komunitas adalah aplikasi mobile berbasis **Flutter** yang digunakan untuk membantu pengurus atau sekretaris organisasi dalam mengelola data anggota dan mencatat absensi kehadiran secara digital.

Aplikasi ini dibuat sebagai tugas mata kuliah **Pemrograman Mobile**.

---

## 🎯 Tujuan Aplikasi
- Mengelola data anggota komunitas/UKM
- Mencatat kehadiran anggota per tanggal
- Menyediakan laporan absensi yang dapat dilihat kembali
- Mengurangi kesalahan pencatatan manual

---

## 👤 Pengguna Aplikasi
**Pengurus / Sekretaris Organisasi**

---

## ✨ Fitur Utama
✅ Autentikasi pengguna (Login & Register)  
✅ CRUD Data Anggota  
✅ Pencatatan Absensi per Tanggal  
✅ Laporan Absensi (Read-only)  
✅ State Management menggunakan Provider  
✅ Database menggunakan Firebase Firestore  

---

## 🧩 Teknologi yang Digunakan
- Flutter
- Firebase Authentication
- Firebase Firestore
- Provider (State Management)

---

## 🗂️ Struktur Folder
lib/
├── models/

│ ├── member.dart

│ └── attendance.dart

├── providers/

│ ├── auth_provider.dart

│ ├── member_provider.dart

│ └── attendance_provider.dart

├── screens/

│ ├── auth/

│ ├── members/

│ ├── attendance/

│ └── home_screen.dart

└── main.dart



---

## 🚀 Cara Menjalankan Aplikasi
1. Pastikan Flutter sudah terinstall
2. Clone repository ini
3. Jalankan perintah berikut di terminal:

flutter pub get
flutter run -d chrome

4. Login atau Register untuk mulai menggunakan aplikasi

---

## 📌 Catatan
Aplikasi ini menggunakan **Firestore Test Rules** untuk kebutuhan pengembangan dan demonstrasi.

---

## 👩‍🎓 Identitas
- Nama: **Dinda Afrilia**
- NIM: **2317020127**
- Prodi: Sistem Informasi  
- Fakultas: Sains dan Teknologi  
- Universitas: UIN Imam Bonjol Padang

