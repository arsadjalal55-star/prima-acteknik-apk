PRIMA ACTEKNIK - ANDROID WEBVIEW PROJECT
=========================================

Nama aplikasi : Prima Acteknik
Paket         : com.primaacteknik.app
Website       : https://primaacteknik.ai.studio/

FITUR YANG DISIAPKAN
- WebView membuka website asli.
- Upload file melalui pemilih file Android.
- Download melalui DownloadManager ke folder Downloads.
- Mode fullscreen/immersive.
- Tombol Back Android: menutup fullscreen terlebih dahulu, lalu kembali ke halaman sebelumnya.
- Menyimpan state halaman saat rotasi/perubahan konfigurasi.

MEMBUAT APK
1. Gunakan komputer dengan Android Studio terpasang.
2. Ekstrak ZIP ini.
3. Android Studio > Open > pilih folder PrimaActeknikAndroid.
4. Tunggu Gradle Sync selesai dan pastikan Android SDK 35 terpasang.
5. Pilih Build > Build Bundle(s) / APK(s) > Build APK(s).
6. APK debug berada di app/build/outputs/apk/debug/app-debug.apk.

UNTUK APK DISTRIBUSI
Pilih Build > Generate Signed Bundle / APK > APK, lalu buat atau pilih signing key.
Jangan membagikan file keystore atau password signing.

CATATAN PENTING
- Ini adalah pembungkus WebView; isi, login, dan fungsi utama tetap berasal dari website.
- Fitur upload/download bergantung juga pada dukungan website dan server.
- Kamera, mikrofon, lokasi, notifikasi, dan izin perangkat belum diaktifkan otomatis.
  Jika website memerlukan fitur tersebut, perlu penyesuaian izin Android secara khusus.
- Project ZIP ini belum merupakan APK yang sudah dikompilasi atau diuji pada perangkat.
