# Pola pengelolaan referensi Biz-A

Mulai dari [indeks referensi](INDEX.md) untuk mencari panduan berdasarkan
topik, gejala, atau pesan error. Gunakan [indeks pola](pattern-index.md) untuk
menemukan pola implementasi umum. Perilaku dan API platform mengikuti
[panduan platform](../../AGENTS.md).

## Tempat menyimpan pengetahuan

Gunakan `<topik>/<tipe>.md` untuk topik yang dikonsolidasikan. Pilih topik
berdasarkan bagian sistem tempat pembaca akan melakukan perbaikan. Untuk
kasus lintas topik, tautkan ke bagian yang memiliki solusi. Referensi umum
yang dipakai lintas topik dapat tetap berada di tingkat atas.

| Tipe | Isi |
|---|---|
| `rules.md` | Ketentuan wajib, cakupan, pengecualian, dan sumber aturan |
| `patterns.md` | Kapan pola digunakan, langkah penerapan, dan contoh minimum |
| `troubleshooting.md` | Gejala, penyebab terverifikasi, solusi, dan pemeriksaan |
| `checklist.md` | Langkah pemeriksaan berulang dan hasil yang diharapkan |

## Format satu kasus

Gunakan judul yang mencerminkan gejala. Jelaskan apa yang dicari, kapan
solusi berlaku, tindakan yang diambil, dan cara membuktikan hasilnya.
Sertakan contoh atau tautan implementasi jika membantu membedakan kasus.
Hubungkan kesimpulan dari satu aplikasi dengan konteks modul dan runtime yang
diuji. [Contoh pemadatan Detail Grid](detail-grid/troubleshooting.md)

## Menambah atau memindahkan referensi

1. Cari kasus yang sama di indeks dan baca bagian yang memilikinya.
2. Tambahkan kondisi, solusi, atau pemeriksaan yang baru ke bagian tersebut.
   Buat bagian atau dokumen baru saat topik dan tipenya memang berbeda.
3. Gunakan satu sumber aktif untuk setiap solusi. Tambahkan kata kunci yang
   membedakan kasus ke indeks dan tautkan langsung ke judul bagiannya.
4. Saat menggabungkan dokumen, simpan sumber sebagai arsip, arahkan rujukan
   aktif ke tujuan baru, dan pertahankan path serta fragmen yang sudah dipakai
   tautan historis. Periksa tujuan tautan dan catat perubahan di `codex/`.
