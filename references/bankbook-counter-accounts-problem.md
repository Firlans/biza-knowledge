# Akun lawan di report FINA Bank Book dan Petty Cash

## Gejala dan penyebab

- Setelah akun lawan ditambahkan, baris transaksi Bank Book berulang atau
  nominal debit, kredit, dan saldo berubah.
- Pada JV majemuk, satu `GLHISTID` bisa memuat beberapa pasangan jurnal.
  Join langsung ke `GLHIST` menggandakan baris `BANKBOOK`; mencocokkan
  `GLHISTID` dan tanda nominal saja dapat mengambil akun dari pasangan lain.

## Pola perbaikan

1. Jadikan `BANKBOOK` sumber baris dan nominal untuk report yang mengikuti buku
   bank. Untuk kolom akun lawan, agregasikan nomor dan nama akun ke satu nilai
   per baris sumber. Biarkan kolom itu kosong untuk baris saldo awal.
2. Pada JV majemuk, cari pasangan dengan nominal berlawanan dan keterangan
   jurnal yang cocok setelah normalisasi spasi tepi dan kapitalisasi.
   Bila tidak ada pasangan pasti, helper CAR memakai akun berlawanan sebagai
   fallback hanya ketika ada satu posting untuk akun buku bank pada jurnal itu.
   Jangan memperlakukan fallback tersebut sebagai pencocokan pasti.
3. Jika report memang harus menampilkan rincian pembayaran seperti Petty Cash,
   versi CAR membuka rincian ketika ada satu posting untuk akun kas dan jumlah
   rincian lawan sama dengan nominal posting. Jika tidak, pertahankan baris
   `BANKBOOK` dan isi akun lawan sebagai keterangan.

Pola ini diterapkan pada Firebird FINA CAR melalui
[buildBankBookCounterAccountsSql](../../CAR/lib_query.js) dan
[Petty Cash Daily](../../CAR/pettyCashDailyReportForm.js). Jangan anggap sintaks
query ini portabel ke PostgreSQL.

## Cara memeriksa

- Bandingkan jumlah baris, debit, kredit, dan saldo dengan `BANKBOOK` asli
  untuk akun dan periode yang sama. Uji saldo awal, kas masuk, kas keluar, dan
  JV majemuk. Untuk Petty Cash, uji bahwa pembayaran yang memang butuh rincian
  tetap terurai dan jumlah rinciannya sesuai nominal posting.
- Catatan validasi snapshot Firebird 2.5: [Bank Book](../../CAR/codex/changes-12.md)
  mencocokkan 1.096 baris; [Petty Cash](../../CAR/codex/changes-10.md)
  mencatat kasus JV majemuk dan pembayaran dengan beberapa rincian.
