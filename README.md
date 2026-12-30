# Waktu Salat — rilis aplikasi

Repo ini adalah tempat rilis aplikasi Android **Waktu Salat**
(pengingat salat lima waktu berbahasa Indonesia, dengan notifikasi
hitung mundur, mode panggilan kalau belum salat, kutipan
Al-Qur'an/hadis, dan daftar cek salat). Repo ini hanya berisi berkas
update; kode sumbernya tidak dipublikasikan di sini.

## Versi sekarang: 1.10 (versionCode 11)

Logo baru N1 Ottoman (masjid di belakang lingkaran jam). Home lebih lega: paragraf lokasi dihapus, tanggal pill highlight English. Hero jadi jam progres: cincin dari jam mulai ke jam akhir, Left di tengah. Hari Mon-Sun, Stats 80% tidak nabrak, Settings ikon beda tiap fungsi, Sahur Alarm satu baris.

- Ukuran APK: 839343 byte
- SHA-256 APK: `16c6474fb95857f85d97facae0e205aa7d1a8d369ff62bd5a0c01500feb28203`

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
