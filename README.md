# Pendongkrak Nilai — Android

Aplikasi Android offline untuk pencatatan nilai ulangan, analisis ketuntasan berbasis KKM, pencatatan remedial, rekap CSV, cetak/PDF, serta cadangan/pemulihan data lokal.

## Aturan nilai yang diterapkan
- Nilai awal disimpan sebagai nilai asli ulangan dan tidak diubah otomatis.
- Siswa dengan nilai awal di bawah KKM ditandai perlu tindak lanjut/remedial.
- Nilai akhir = nilai yang lebih tinggi antara nilai awal dan nilai remedial yang dicatat, dibatasi 100.
- Tidak ada tambahan nilai otomatis tanpa bukti perbaikan.

## Build APK
Buka folder ini di Android Studio (JDK 17, Android SDK 35), lalu jalankan tugas `:app:assembleDebug`. APK akan muncul di `app/build/outputs/apk/debug/app-debug.apk`.

Alternatif: unggah folder proyek ke repositori GitHub, lalu jalankan workflow **Build APK Android** pada tab Actions. File APK tersedia sebagai artifact `PendongkrakNilai-APK`.
