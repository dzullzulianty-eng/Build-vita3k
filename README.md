# HorrorRS — Android 3D Horror Game

Proyek game horor Android native menggunakan Java dan OpenGL ES 2.0.

## Build APK

Build Debug dijalankan otomatis melalui GitHub Actions pada setiap push ke `main` atau melalui `workflow_dispatch`.

Workflow akan menyiapkan JDK 17, Android SDK 35, dan Gradle 8.9, lalu menjalankan `assembleDebug`. APK tersedia sebagai artifact bernama `HorrorRS-debug-apk`.

## Struktur

- `app/src/main/java/com/horror/hospital/` — kode game.
- `app/src/main/res/drawable/` — ikon aplikasi.
- `app/src/main/AndroidManifest.xml` — konfigurasi Android.
- `app/build.gradle.kts` — konfigurasi modul aplikasi.
