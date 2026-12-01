# Rumah Sakit Yogyakarta

Aplikasi Android direktori rumah sakit di Daerah Istimewa Yogyakarta. Data rumah sakit disimpan lokal dengan Room dan bisa dicari, dilihat detailnya, ditandai sebagai favorit, serta ditampilkan di peta.

## Fitur
- **Daftar rumah sakit** dengan pencarian.
- **Detail rumah sakit**: alamat, kecamatan, layanan, jam buka, dan telepon.
- **Favorit**: tandai rumah sakit dan lihat daftarnya di tab terpisah.
- **Cari di peta**: marker lokasi rumah sakit di Google Maps beserta lokasi pengguna.
- **Tentang**: halaman informasi aplikasi.
- Data awal (seed) 9 rumah sakit dimasukkan otomatis saat database masih kosong.

## Teknologi
Kotlin, Fragment, ViewModel, Room, RecyclerView, Google Maps SDK, Play Services Location.

## Cara menjalankan
1. Clone repo ini, lalu buka foldernya di Android Studio.
2. Tunggu Gradle sync selesai.
3. Jalankan di emulator atau perangkat Android (minimal Android 7.0, API 24).

Fitur peta membutuhkan Google Maps API key yang valid di `AndroidManifest.xml`.

## Author
Muhammad Naufal Afriza, Informatika, Universitas Ahmad Dahlan
