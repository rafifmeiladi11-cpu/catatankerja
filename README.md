# Catatan Kerja — Android

Project Android sederhana yang membungkus aplikasi HTML Catatan Kerja menggunakan WebView.

## Cara membuat APK
1. Instal Android Studio di komputer/laptop.
2. Ekstrak ZIP ini.
3. Android Studio → Open → pilih folder `CatatanKerjaAndroid`.
4. Tunggu Gradle Sync selesai. Jika diminta, instal Android SDK 35 dan gunakan JDK 17.
5. Pilih Build → Build Bundle(s) / APK(s) → Build APK(s).
6. Klik `locate` pada notifikasi hasil build. APK biasanya ada di `app/build/outputs/apk/debug/app-debug.apk`.
7. Kirim APK ke HP Android, buka file, lalu izinkan instalasi dari sumber tersebut jika diminta.

## Catatan data
- Catatan tersimpan lokal di penyimpanan WebView pada HP tersebut.
- Aplikasi tidak membutuhkan internet atau akun.
- Jangan hapus data aplikasi sebelum ekspor CSV sebagai cadangan.
- Versi ini menyimpan data di perangkat, bukan sinkronisasi cloud.

## Paket aplikasi
`com.catatankerja.app`
