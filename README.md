# WargaHubP06

Starter Android Studio project for Modul Praktikum 06: WargaHub dengan Jetpack Compose, Material 3, autentikasi lokal, otorisasi, Room, permission notifikasi, dan privasi.

## Isi utama

- Halaman depan dan login akun demo.
- Empat tab: Beranda, Laporan, Layanan, dan Akun.
- CRUD laporan lokal menggunakan Room.
- Warga hanya melihat dan mengubah laporan sendiri yang berstatus BARU.
- Petugas melihat seluruh laporan dan menaikkan status secara berurutan.
- Tema terang/gelap.
- Permission notifikasi kontekstual pada Android 13+.

## Akun demo

- Nadia: `nadia@demo.local`
- Raka: `raka@demo.local`
- Petugas: `petugas@demo.local`
- Password fixture: `Warga#062026`

## Membuka dan menjalankan

1. Buka folder ini di Android Studio yang mendukung AGP 8.13.1, Kotlin 2.2.21, JDK 17/21, dan SDK 36.
2. Tunggu Gradle Sync selesai.
3. Jalankan `assembleDebug` atau klik Run pada emulator.
4. Uji akun warga dan petugas sesuai matriks pada laporan praktikum.

Perintah pengujian dari root proyek:

```bash
./gradlew assembleDebug
./gradlew testDebugUnitTest
```

Pada Windows gunakan `gradlew.bat`. Folder ini adalah starter implementasi pembelajaran; lengkapi test UI, screenshot, docs/hasil-uji.md, dan docs/debugging.md sesuai modul sebelum dikumpulkan.
