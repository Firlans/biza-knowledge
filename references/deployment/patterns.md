# Pola Rilis dan Rollback

Untuk unggah dan publish Biz-A, ikuti [panduan deploy](../../../_agent-guide/08-deploy-with-biza.md).
Bagian di bawah membahas perubahan source di SVN.

## Merge dan rollback fitur tertentu di SVN Trunk

Gunakan referensi ini ketika task meminta merge atau rollback sebagian fitur
dan riwayat SVN menunjukkan bahwa revisi atau file bersama memuat beberapa task.

### Menentukan cakupan

1. Periksa status working copy tujuan. Gunakan `svn log -v` dan `svn diff`
   pada file sumber untuk menemukan implementasi awal, perbaikan setelahnya,
   dan revisi yang memasukkan perubahan lain ke file yang sama. Pilih revisi
   sumber berdasarkan versi fitur yang telah diterima dan isi diff.
2. Lacak entri menu ke form atau list serta library yang dipanggil melalui
   `useLibrary`. Cek helper yang sudah tersedia di Trunk, skrip skema baru,
   skrip upgrade untuk database yang sudah memakai skema lama, dan tes fitur.
3. Untuk file baru yang seluruh isinya diperlukan, `svn copy` dari URL SVN
   dengan revisi eksplisit mempertahankan riwayat asal. Periksa `Copied From Rev`
   dengan `svn info`. Untuk file bersama seperti `main.js`, `menu.json`, atau
   `lib_utility.js`, terapkan perubahan yang dibutuhkan fitur. Pertahankan hook,
   rute, dan konfigurasi tujuan yang masih dipakai.
4. Bandingkan file yang disalin dengan `svn cat` dari revisi sumber. Untuk
   `menu.json`, bandingkan objek setiap entri baru dengan sumber. Gunakan
   salinan konfigurasi hasil merge tanpa entri fitur baru untuk memeriksa
   kesamaan dengan konfigurasi dasar Trunk. Jalankan Jest dari Trunk agar
   dependensi dan regresi yang diuji berasal dari tujuan merge.

### Bukti dari Spiritia #7050

Revisi r11190 dan r11209 memuat Profil Karyawan (#6811), Maintenance
Notification (#6919), serta file dari task lain. Pada r11299, pengingat Uang
Muka mengubah `main.js` dan `lib_maintenanceNotice.js` yang juga dipakai oleh
maintenance. r11298 memuat revisi jadwal lintas hari dan lifecycle Home khusus
maintenance. Pemeriksaan SVN mengonfirmasi bahwa 14 file baru sama dengan
sumber r11298 dan perbandingan objek menu menemukan tepat empat entri baru.

Jest Trunk meluluskan 51 suite dan 1.228 tes, termasuk penghentian refresh
ketika Home ditutup. Firebird 2.5 lokal meluluskan instalasi skema baru dan
upgrade dari skema maintenance r11190 dengan data lama. Pengujian tenant
masih diperlukan untuk memverifikasi izin dan perilaku antarmuka.

- [Lifecycle Report dan Home](../reports/troubleshooting.md#penomoran-submenu-laporan-hilang-setelah-navigasi)
- [Serialisasi fungsi Biz-A](../cli/troubleshooting.md#handler-gagal-setelah-serialisasi-fungsi)
- [Standar skema dan migrasi](../database/rules.md#standar-skema-biz-a)
- [Catatan Spiritia #7050](../../../Spiritia/codex/changes-92.md)

### Migrasi gabungan saat sebagian skema sudah ada di Trunk

Bandingkan perubahan tabel, kolom, view, dan trigger dalam skrip sumber dengan
riwayat migrasi Trunk. Jika satu skrip memuat beberapa fitur dan sebagian
perubahan sudah masuk Trunk, buat skrip tujuan berisi DDL yang masih dibutuhkan.
Pertahankan urutan dependensi. Uji instalasi baru dan upgrade dari skema lama
dengan data fixture yang sudah ada. Bedakan skema yang tercatat di SVN dari
skema yang sudah diterapkan pada database tenant.

Pada Spiritia #7272, skrip v2 r11387 menambah `JV.CASH_ADVANCE_EVENT_DATE`
serta `OWNER_USER_ID` dan `JOB_TITLE` pada `REPORT_SIGNATURE_OPTION`.
Kedua kolom tanda tangan sudah memiliki migrasi di Trunk. Skrip Trunk untuk
Tanggal Kegiatan berisi DDL kolom JV dan dijalankan setelah skema dasar UM
serta sebelum migrasi PIC. Fixture Firebird 2.5 meluluskan instalasi baru
dan upgrade dari skema UM awal dengan jurnal lama.
[Migrasi Tanggal Kegiatan](<../../../Spiritia/Trunk/sql/02-171226- cash-advance-event-date.sql>) ·
[Catatan Spiritia #7272](../../../Spiritia/codex/changes-96.md)

### Uji merge saat manifest paket berkonflik

Jika `package.json` atau lockfile memiliki konflik SVN dari pekerjaan lain,
buat checkout terpisah dari URL Trunk pada revisi dasar file yang diuji.
Gunakan manifest dan lockfile dari revisi tersebut untuk memasang dependensi.
Jalankan tes regresi baru terlebih dahulu pada kode dasar, lalu salin file
hasil merge yang terkait. Cocokkan hash file pada kedua checkout sebelum
menjalankan seluruh suite dari checkout terpisah.

Pada merge ulang vendor PO Spiritia #7050, checkout bersih Trunk r11377
mereproduksi lima kegagalan dengan tes dari v2 r11367. Setelah form dan tes
hasil merge disamakan dengan working copy, semua 1.418 tes dalam 70 suite
lulus. Pengujian ini memverifikasi perubahan Procurement pada dependensi
Trunk r11377. Konflik paket dan pengujian antarmuka tenant tetap perlu
ditangani sesuai pekerjaan masing-masing.
[Catatan merge ulang](../../../Spiritia/codex/changes-92.md#merge-ulang-pilihan-vendor-po-pada-10-desember-2026)

### Reverse merge paket fitur yang sudah di-commit

1. Periksa status working copy dan riwayat path Trunk. Identifikasi revisi
   awal, koreksi lanjutan yang masih satu paket, serta commit berikutnya yang
   perlu dipertahankan. Gunakan rentang reverse merge dari akhir paket ke
   revisi tepat sebelum awal paket jika semua perubahan pada path Trunk dalam
   rentang itu termasuk paket yang sama.
2. Jalankan `svn merge --dry-run` dan cocokkan file yang berubah atau terhapus
   dengan ruang lingkup paket sebelum menjalankan reverse merge.
3. Setelah merge, periksa `svn status` dan `svn diff --summarize`. Bandingkan
   langsung file lokal yang berubah dengan `svn cat` dari revisi sebelum paket.
   Bandingkan juga file dari fitur berikutnya dengan revisi yang memuat commit
   fitur tersebut. Jalankan tes di Trunk hasil rollback.

Pada Endo Medika #7032, rentang `11271:11269` membalik commit Stock Opname
dan konsolidasi migrasinya. Empat library dan menu cocok dengan `r11269`,
sementara Form SI dan tiga file tesnya cocok dengan commit `r11333`.
Seluruh 617 tes Trunk lulus. [Catatan rollback](<../../../Endo Medika/codex/changes-53.md>)
