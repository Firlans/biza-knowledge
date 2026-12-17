---
name: biz-a-compact-references
description: Padatkan referensi aktif Biz-A yang sudah ada berdasarkan topik dan tipe, gabungkan duplikasi, rapikan indeks, dan pertahankan tautan historis. Gunakan saat pengguna meminta pemadatan, penggabungan, atau penataan ulang referensi proyek.
---

# Pemadatan Referensi Biz-A

Baca [pola pengelolaan referensi](../../references/reference-organization-pattern.md)
dan [indeks referensi](../../references/INDEX.md). Terapkan pola pada cakupan
yang diminta. Untuk usulan pola, sajikan peta sumber ke tujuan dan satu contoh.
Untuk permintaan implementasi, jalankan pemadatan sampai rujukannya terverifikasi.

## Alur kerja

1. Inventarisasi referensi aktif dan pemakainya. Cari path lama dan fragmen
   heading di indeks, rules, skill, command, catatan perubahan, dan rencana.
   Gunakan isi checkout saat ini agar edit lokal ikut terbawa.
2. Petakan sumber ke bagian yang paling relevan. Gabungkan substansi yang sama
   sekali di pemilik topik dan tipe menurut pola proyek. Pertahankan gejala,
   pengecualian, cakupan runtime, contoh yang membedakan kasus, dan langkah
   verifikasi. Rujuk [kontrak platform](../../../AGENTS.md) untuk perilaku
   Biz-A. Gunakan [Detail Grid](../../references/detail-grid/troubleshooting.md)
   sebagai contoh jika perlu membedakan kasus yang bertumpang tindih.
3. Sebelum mengganti atau memindahkan naskah, simpan salinan aslinya di
   `.agents/archive/references/`. Gunakan nama arsip yang berbeda jika nama
   yang sama sudah menyimpan versi lain. Arahkan indeks dan rujukan aktif ke
   bagian tujuan. Untuk tautan historis yang masih dipakai, sisakan pengarah
   singkat pada path lama dan pertahankan fragmen yang dirujuk. Keluarkan
   pengarah dari daftar referensi aktif.
4. Periksa tautan lokal dan fragmen yang terdampak, termasuk rujukan balik
   dari catatan historis. Cek beberapa gejala utama melalui indeks dan
   cocokkan isi arsip dengan sumber. Laporkan hasil per topik serta jumlah
   referensi aktif sebelum dan sesudah bila ada pemindahan. Catat perubahan
   sesuai [instruksi proyek](../../instructions/project.md).
