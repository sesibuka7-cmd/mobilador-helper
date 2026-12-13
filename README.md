# MOBILADOR HELPER v2.1.4

Paket ini berisi source Flutter dan kode Android native untuk helper/planner.

## Membuat project Android yang dapat di-build
Karena file Gradle wrapper dan konfigurasi SDK berbeda menurut versi Flutter yang terpasang, buat scaffold standar terlebih dahulu:

```bash
flutter create --platforms=android mobilador_helper
```

Lalu salin/replace:
- `lib/main.dart` dari paket ini ke `mobilador_helper/lib/main.dart`
- `pubspec.yaml` dari paket ini ke `mobilador_helper/pubspec.yaml`
- `android/app/src/main/AndroidManifest.xml`
- `android/app/src/main/kotlin/com/example/mobilador_helper/MainActivity.kt`
- folder `android/app/src/main/res/values/` dan `values-night/` bila diperlukan.

Pastikan package/application ID Android scaffold adalah `com.example.mobilador_helper` (sesuaikan deklarasi package Kotlin dan lokasi folder jika diubah).

Kemudian:
```bash
cd mobilador_helper
flutter pub get
flutter run
# atau:
flutter build apk --release
```

## Fitur
- Dashboard dark gaming ungu neon.
- Sensitivitas 0-100, default 65.
- DPI 400-3200 dengan preset Santai 800, Esports 1200, Pro 1600.
- Editor preview drag & drop untuk WASD, TEMBAK, LOMPAT, JONGKOK.
- Simpan layout dan pengaturan menggunakan SharedPreferences.
- Reset default.
- Meluncurkan Free Fire/Free Fire MAX menggunakan Android launch intent.

## Batasan keamanan
Aplikasi ini hanya helper/planner. Editor layout adalah preview visual dan tidak mengubah kontrol game. Tidak memakai Accessibility Service, overlay di atas game, auto-click, input injection, atau modifikasi Free Fire.
Teks pengingat akses Overlay/Aksesibilitas di dashboard hanya informasi; aplikasi tidak meminta atau mengaktifkan izin tersebut.

Paket Free Fire yang dicoba:
- `com.dts.freefireth`
- `com.dts.freefiremax`
