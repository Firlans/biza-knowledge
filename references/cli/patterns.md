# Pola Script CLI

## Entry point watcher dan callback

Gunakan factory yang mengembalikan `functions.onInit(scriptData)`. Simpan
pekerjaan, akses `lib`, dan inisialisasi koneksi di dalam `onInit` atau
fungsi yang dipanggil dari sana. Platform menerima bentuk expression
factory dan bentuk classic `get = function (lib) { ... }`. Gunakan komentar
blok untuk script yang diterbitkan sebagai satu baris.
[Kontrak CLI Biz-A](../../../_agent-guide/03-cli-scripts.md)

### Input dan hasil

- Watcher membaca konfigurasi jadwal dari `scriptData.arguments`. Payload
  callback, workflow, dan live trigger umumnya berada di `scriptData.body`.
  Periksa kontrak pemanggil untuk `headers` dan `query`.
- Jadikan pekerjaan idempoten untuk retry. Callback memvalidasi request dan
  mengembalikan respons host yang memanggil. Watcher mengembalikan hasil
  yang bisa diperiksa dan mencatat kegagalan tiap operasi melalui `lib.log`.
- Validasi konfigurasi sebelum membuka koneksi dan tutup resource di
  `finally`. Untuk dependensi lokal seperti `basic-ftp`, ikuti contoh
  yang terverifikasi pada modul dan runtime target.

### FTP Example Notes

Simpan konfigurasi FTP dalam helper seperti `buildFtpConfig` dan baca
argumen atau override dari jalur yang dipakai pemanggil. Batasi output ke
status, direktori dan jumlah file, serta data yang dibutuhkan pemanggil.
Jika server legacy gagal pada EPSV, periksa apakah integrasi lokal memakai
fallback IPv4 pasif melalui `enterPassiveModeIPv4` sebelum `client.access`.
[Troubleshooting watcher FTP](troubleshooting.md#watcher-ftp-menerima-konfigurasi-atau-data-yang-salah)
