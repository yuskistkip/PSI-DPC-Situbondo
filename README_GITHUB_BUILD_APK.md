# PSI DPC Situbondo - Build APK Online via GitHub

Project ini sudah siap di-upload ke GitHub agar APK dibuat otomatis lewat GitHub Actions.

## Cara Upload ke GitHub

1. Buka https://github.com
2. Login atau buat akun GitHub.
3. Klik tombol **New repository**.
4. Isi nama repository, contoh:
   `PSI-DPC-Situbondo`
5. Pilih **Public** atau **Private**.
6. Klik **Create repository**.
7. Upload semua isi folder project ini ke repository.
   Yang harus terlihat di halaman utama repository:
   - `.github`
   - `app`
   - `build.gradle`
   - `gradle.properties`
   - `settings.gradle`
   - `.gitignore`
   - `README.md`

## Cara Build APK Online

1. Masuk ke repository GitHub.
2. Klik tab **Actions**.
3. Pilih workflow **Build APK PSI DPC Situbondo**.
4. Klik **Run workflow**.
5. Klik tombol hijau **Run workflow**.
6. Tunggu proses selesai sampai tanda centang hijau.
7. Klik hasil run yang paling baru.
8. Scroll ke bawah bagian **Artifacts**.
9. Download file:
   `PSI-DPC-Situbondo-APK`
10. Ekstrak file ZIP artifact tersebut.
11. Di dalamnya ada APK:
    `PSI_DPC_Situbondo.apk`

## Cara Install ke HP

1. Kirim file `PSI_DPC_Situbondo.apk` ke HP.
2. Buka file APK.
3. Jika diminta izin, aktifkan **Izinkan dari sumber ini**.
4. Klik **Install**.
5. Buka aplikasi.

## Catatan

- Build APK online ini tidak perlu setting Java/JDK di laptop.
- Jika GitHub meminta izin mengaktifkan Actions, klik **I understand my workflows, go ahead and enable them**.
- APK yang dibuat adalah versi debug untuk penggunaan internal.
