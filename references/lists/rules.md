# Aturan List Classic

## Struktur, filter, aksi, dan paginasi

Ikuti **Section 4 (List Structure Pattern)** dan **Section 8 (Authorization & Privilege Pattern)** di `patterns.md`.

### Struktur

- `buttons`, `columns`, `filter`, dan `order` dekat dengan module root.
- `beforeLoadData` untuk db index, flags, dan one-time setup (`this.dbIndex = this.config.api.finaDbIndex` atau `this.config.api.dbIndex`).
- `onPipe` untuk authorization (`setAction`/`setActionUsingKey`), data scoping (`setControlDataList`), button setup, dan first-load orchestration.
- Button handlers pendek dan fokus pada navigasi atau satu action yang jelas.
- Navigasi: `this.router.navigate(['../../form', 'FormName', id])` dengan optional `queryParams: { mode: 'view' | 'approve' | ... }`.
- Untuk pesan error/sukses di list, gunakan `alert()`; list runtime tidak selalu menyediakan `this.notificationService`.

### Aturan Filter dan Alur

- Pindahkan repeated filter objects ke small builder helpers (`build...Filter`).
- Simpan authorization dan privilege shaping di `onPipe` atau shared libraries.
- Jika privilege menentukan kolom data yang perlu dipilih dan ditampilkan, siapkan
  tombol, filter, `columns`, dan `displayedColumns` pada Observable `beforeLoadData`
  di list yang menunggu hook tersebut. Bentuk key `displayedColumns` dari
  `column.data + column.title` sesuai konfigurasi akhir. Uji dengan daftar key
  awal yang belum memuat kolom berizin, lalu periksa hasilnya sebelum query pertama.
  [Contoh Stock Opname](<../../../Endo Medika/stockOpnameList.js>)
- Jaga top-level action buttons tetap deklaratif kecuali project menggunakan pattern lokal lain.
- Delete flow ikuti Section 17 `patterns.md` (detail dulu, baru master untuk Biz-A; atau `delete: 1` untuk FINA).

### Filter header untuk kolom terhitung

Jika membuka filter header pada list classic FINA memicu `Token unknown` pada
`CASE`, periksa permintaan `list` dengan `distinct: true`. Pada SO Approve,
permintaan pilihan filter mengambil satu `columns[].data` dari kolom Status.
Nilainya membawa ekspresi `CASE` ke FINA meski `filter` masih kosong.

Gunakan kolom sumber yang bisa difilter, seperti `SO.STATUS`, pada
`columns[].data`. Untuk menampilkan nama status dari kode tersimpan, pakai
`onPipe` untuk memetakan nilai pada salinan baris dengan opsi status yang sudah
dipakai panel. Uji konfigurasi kolom serta pemetaan angka, teks angka, dan nilai
yang tidak dikenal. Di Biz-A target, periksa payload saat membuka filter header
dan hasil list setelah satu nilai dipilih.
[SO Approve](<../../../Endo Medika/SOListApproved.js>) ·
[Regresi](<../../../Endo Medika/test/SOListApproved.test.js>)

### Paginasi kembali ke halaman pertama

Jika tombol Next aktif tetapi range tetap pada halaman pertama, periksa nilai
`paginator.pageIndex` dan filter sebelum dan sesudah `beforeLoadData`. Runtime
Page List Pelunasan memanggil hook itu sebelum `loadData` pada setiap event
paginasi. Reset indeks atau filter di dalam hook membuat query kehilangan
halaman atau filter yang baru dipilih.

Jalankan inisialisasi dan pemasangan listener sekali per kunjungan list. Bersihkan
state kunjungan dan subscription ketika keluar. Lakukan reset indeks saat
pengguna menjalankan Search atau Reset. Untuk regresi, jalankan urutan
`beforeLoadData` lalu `loadData` dengan filter aktif, pindah maju dan mundur,
dan periksa indeks serta filter yang dipakai query. Uji juga saat list dibuka
kembali. [List Pelunasan](../../../Proton/pelunasanList.js) · [Tes](../../../Proton/tests/pelunasanMulti.test.js)

### Callback list berjalan setelah form tujuan terbuka

Jika form tujuan menampilkan `this.f(...).<helper> is not a function` dan
helper berasal dari template list, telusuri callback subscription yang dimulai
sebelum navigasi. Respons yang terlambat dapat mencari helper melalui registry
`this.f()` yang sudah menunjuk ke template form.

Simpan subscription pemuatan awal, termasuk query privilege, dan listener list
di instance komponen. Lepaskan keduanya sebelum navigasi dari handler list dan
saat `onDestroy`. Bila list dan form memakai ulang instance yang sama, form
tujuan dapat melepaskan subscription list yang tertinggal pada `beforeLoadData`.
Panggil `unsubscribe` pada referensi subscription yang tersimpan saat itu.

Uji dengan respons yang sengaja ditunda. Ganti registry ke form tujuan saat
respons masih tertunda, termasuk skenario `onDestroy` belum berjalan. Pastikan
callback lama tidak berjalan dan loading pemuatan list ditutup. Kasus ini
direproduksi secara lokal pada List Quotation.
[List](<../../../Missi Idea/quotationListForm.js>) ·
[Form](<../../../Missi Idea/quotationForm.js>) ·
[Regresi](<../../../Missi Idea/tests/quotationListForm.test.js>)

### Mapping Warehouse pada transaksi antargudang

Jika user gudang pemberi memiliki privilege `confirm` tetapi request masuk
hilang dari list, periksa apakah filter cabang dan validasi detail sama-sama
mencakup ID gudang pemberi. Pada Item Transfer Request, mapping admin atau
member berlaku jika `REQUEST_WAREHOUSE_ID` atau `GIVING_WAREHOUSE_ID` cocok.
Bentuk grup filter `OR` untuk kedua kolom dan gabungkan grup itu dengan `AND`
ke filter status dan privilege. Gunakan cakupan yang sama saat membuka detail
melalui list atau URL langsung. [List](<../../../Endo Medika/itemTransferRequestList.js>) · [Pemeriksaan detail](<../../../Endo Medika/lib_itemTransfer.js>)

Normalisasi ID FINA sebelum mencocokkan dan pertahankan `NULL` pada gudang
pemberi yang belum ditentukan. ID `0` adalah ID gudang yang valid. Untuk Item
Transfer Request, mapping kosong menghasilkan list kosong dan `read all branch`
melewati filter gudang. Konfirmasi pengiriman tetap memerlukan privilege
`confirm`, status yang memenuhi syarat, dan referensi FINA yang sudah Posted.
Uji request keluar, request masuk, request yang melibatkan dua gudang lain,
mapping kosong, dan akses lintas cabang. Periksa hasil query list serta akses
detail request masuk. [Regresi list dan detail](<../../../Endo Medika/test/itemTransferRequestList.test.js>)

### Filter divisi transaksi sebelum paginasi

Jika dokumen menyimpan divisi saat Submit, pakai divisi tersimpan untuk
scope list. Untuk draft dan dokumen historis dengan divisi `NULL`, pakai
mapping pembuat jika hasilnya tepat satu divisi. Gabungkan kedua cabang
dengan grup filter `OR` di dalam filter `AND` yang sudah memuat status
dan pencarian. Terapkan di query sebelum batas jumlah baris agar data
divisi lain tidak menghabiskan jatah hasil. Kasus tanpa mapping atau
mapping pembuat yang ambigu menghasilkan data kosong untuk cabang
fallback.

Uji divisi tersimpan yang berbeda dari mapping pembuat saat ini, draft
dengan satu divisi, pembuat dengan dua divisi, viewer dengan dua divisi,
dan ID sesi `0`. Gunakan fixture Firebird untuk menguji subquery dan
fixture list untuk memastikan filter dikirim ulang saat data dimuat.
[Filter Quotation](<../../../Missi Idea/biz-a-domain/libraries/lib_qry.js>) ·
[Uji list](<../../../Missi Idea/tests/quotationListForm.test.js>)

### Validasi Sebelum Membuka Form

Jika form transaksi memerlukan status tertentu atau referensi FINA, gunakan
pemeriksaan yang sama dari handler aksi list. Periksa privilege, baca status
tersimpan dan referensi melalui helper query yang juga dipakai form, lalu
navigasikan setelah validasi sukses. Tampilkan kegagalan melalui `alert()` pada
list. Validasi di form tetap diperlukan untuk URL langsung dan perubahan data
antara klik dan pemuatan form.

Pada Item Transfer, handler `confirmClicked` memakai
`getItemTransferShippingRequest`. Status pada tampilan list bisa tertinggal dari
data tersimpan atau belum mencerminkan referensi native yang hilang. Uji request
yang belum siap dan referensi yang hilang dengan memastikan pesan muncul sebelum
navigasi. Uji juga request Posted yang memenuhi syarat sampai form terbuka.
[Handler list](<../../../Endo Medika/itemTransferRequestList.js>) · [Helper query](<../../../Endo Medika/lib_qry.js>) · [Tes](<../../../Endo Medika/test/itemTransferRequestList.test.js>)
