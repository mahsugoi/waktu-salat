# Waktu Salat — rilis aplikasi

Repo ini adalah tempat rilis aplikasi Android **Waktu Salat**
(pengingat salat lima waktu berbahasa Indonesia, dengan notifikasi
hitung mundur, mode panggilan kalau belum salat, kutipan
Al-Qur'an/hadis, dan daftar cek salat). Repo ini hanya berisi berkas
update; kode sumbernya tidak dipublikasikan di sini.

## Versi sekarang: 1.8 (versionCode 9)

Desain baru Zamrud Malam + Langit Hidup: scene vektor digambar kode yang berubah per waktu salat (tanpa gambar AI, tanpa maskot), navigasi bawah, animasi klik & confetti, semua fitur tetap utuh.

- Ukuran APK: 120213 byte
- SHA-256 APK: `75cbd2df01cbc8f9736a4c474ffb2c1040e390ad284940cf828c22815c74286a`

## Cara update dari dalam aplikasi

1. Buka aplikasi **Waktu Salat**, gulir ke bagian **Update aplikasi**.
   Link update-nya sudah terisi bawaan ke repo ini
   (`version.json`), jadi tidak perlu tempel link manual.
2. Ketuk **🔄 Cek update**. Kalau ada versi baru, ketuk
   **Unduh & pasang**, lalu konfirmasi sekali dari Android
   (konfirmasi itu wajib untuk aplikasi di luar Play Store).
3. Kalau sudah versi terbaru, aplikasi bilang
   "Udah versi terbaru kocak 👍".

Aplikasi juga mengecek update sendiri maksimal sekali sehari saat
dibuka. Internet hanya dipakai untuk cek/unduh update; perhitungan
waktu salat tetap sepenuhnya offline di HP.

## Kenapa APK-nya berupa teks base64?

Berkas `PrayerTimes.apk.b64` adalah APK yang di-encode base64.
Alat unggah yang dipakai untuk menerbitkan rilis ke repo ini hanya
menerima berkas teks, jadi APK biner tidak bisa diunggah langsung.
Aplikasi mengunduh teksnya, men-decode jadi APK, lalu memeriksa
sidik jari **sha256** dari `version.json` — kalau tidak cocok,
update ditolak demi keamanan. Tanda tangan APK juga tetap diperiksa
Android saat pemasangan (update hanya diterima kalau sertifikatnya
sama dengan aplikasi yang terpasang).

## Berkas di repo ini

- `version.json` — info versi terbaru (versionCode, versionName,
  link APK, encoding, sha256, catatan rilis). Inilah yang dicek
  aplikasi.
- `PrayerTimes.apk.b64` — APK versi terbaru dalam bentuk teks base64.
- `README.md` — berkas ini.
