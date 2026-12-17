# Troubleshooting Detail Grid

Periksa runtime layar sebelum menerapkan contoh lokal. Panduan platform
menjelaskan opsi grid, navigasi keyboard bawaan, dan penyimpanan master-detail
v2 melalui relasi `one-to-many`. [Panduan efek dan tipe field](../../../_agent-guide/02-client-libs-and-effects.md)

## Tata letak dan cetak

### Header bertumpuk atau terpotong

Kolom flex tanpa basis yang jelas berbagi ruang tersisa. Untuk grid padat yang
harus muat dalam bingkai, beri basis flex eksplisit pada setiap kolom terlihat,
utamakan lebar lookup/deskripsi, dan jaga total lebar mendekati 100 persen.
Untuk tabel HTML cetak, gunakan `table-layout: fixed` saat alignment perlu
stabil. Izinkan header membungkus dengan `white-space: normal`,
`overflow-wrap: anywhere`, dan `line-height` ringkas. Batasi CSS ke tabel
sasaran. Periksa header dan isi tetap sejajar pada layar atau hasil cetak.
[Workshop Sales](../../../BERCA/workshopSalesForm.js)

### Scroll horizontal dan angka terpotong

Untuk grid yang lebih lebar dari bingkai, beri class khusus pada grid, pasang
`overflow-x: auto` pada bingkainya, dan atur lebar minimum baris dengan scoped
selector untuk Angular Material legacy dan MDC. Gunakan `rem` untuk angka dan
`money` yang panjang, lebar lebih besar untuk lookup dan deskripsi, serta
`white-space: nowrap` lokal jika isi harus satu baris. Pusatkan kontrol yang
dirender dengan `display: flex` dan `justifyContent: 'center'`. Gunakan
`textAlign` untuk perataan teks saat renderer mendukungnya.

Untuk dialog lebar, buat tabel dan baris selebar `100%` dan izinkan kolom
deskripsi tumbuh, misalnya `flex: '1 0 24rem'`. Pertahankan basis minimum
kolom agar viewport sempit tetap dapat menggulir. Jika modul menyisipkan
CSS di `beforeLoadData`, bersihkan di `onDestroy`. Uji bahwa scroll terbatas
ke grid pada layar sempit, sel terakhir mencapai tepi pada layar lebar,
dan CSS tidak tertinggal setelah form ditutup. [Helper BERCA](../../../BERCA/lib_utils.js)

### Warna dan garis pembatas kolom

Gunakan `props.columns[].style` untuk `backgroundColor`, `color`, dan
`borderInlineEnd` statis. Gabungkan style dengan pengaturan kolom yang
ada. Jika grid sudah punya border luar, beri pembatas berwarna outline tema
pada setiap kolom terlihat yang masih mempunyai kolom setelahnya. Gunakan
`rowStyleFn` untuk kondisi yang bergantung pada baris. Jika diminta warna
solid, pasangan `#f8d7da` dan `#842029` adalah contoh latar merah lembut dan
teks merah gelap. Periksa header, badan, dan tepi kolom terakhir.
[Contract form](../../../BERCA/contractForm.js) · [Shipment form](<../../../Endo Medika/itemTransferShipmentForm.js>)

## Interaksi dan keyboard

### Ekspresi rusak setelah urutan kolom berubah

Referensi seperti `props.columns[9].label` bergeser saat kolom dipindah atau
disisipkan. Pertahankan deklarasi `props.columns`, lalu gunakan fungsi
`expressions['props.columns']` untuk menemukan kolom lewat `key` atau
penanda `className` seperti `hide-consumable`. Letakkan pencarian dalam scope
fungsi tersebut dan kembalikan array kolom setelah memperbarui label,
required, atau visibility. Pertahankan callback saat menyalin konfigurasi
yang memuat fungsi. Uji dengan menukar urutan kolom dan mengganti kategori.

### Stored status disappears in an editable select column

Opsi `select` yang hanya memuat aksi draft tidak punya label untuk status
tersimpan seperti `Send`. Sertakan label status yang ada pada baris yang
dimuat. Gunakan status tersimpan sebagai guard. `beforeEdit` memberi
`{ row, col }`, sedangkan `afterEdit` memberi editor, sehingga posisi dibaca
melalui `grid.currentRow()` dan `grid.currentCol()`. Tutup editor baris
terkunci dengan `grid.isEditing.set(false)`. Jika opsi khusus tampilan
terpilih, pulihkan nilai tersimpan dengan `emitEvent: false` pada key yang
dipantau, lalu tutup editor. Periksa guard juga pada save. Uji baris `Send`
di atas baris `Fax` yang bisa diedit dan reload hasil simpan xStock.
[Regresi BERCA](../../../BERCA/test/boMaintainForm.test.js)

### Tombol Add atau Delete tetap terlihat

`props.addBtn` dan `props.deleteBtn` mengontrol tombol internal grid.
Untuk aksi kustom dalam kolom `Action`, atur `columns[].buttons` sesuai
mode, dengan `[]` pada mode yang melarang aksi. Pada form classic dengan
visibilitas tombol internal yang tidak mengikuti mode, kendalikan Add
melalui tombol form biasa yang memanggil handler bernama dan
`grid.newRow({})`. Lepas kontrol internal yang sudah digantikan. Bila
`beforeLoadData` berjalan sebelum `onInit`, baca mode `from_bankbook` dari
route. Uji Add dan Delete pada mode edit, view, approve, dan from-bankbook.

### Custom row button opens no dialog

Periksa `key` kolom dan argumen `onClick`. Pada tombol Potongan Pelunasan,
set `key` ke `arinvoiceid` dan teruskan nilai sel ke handler bernama untuk
menemukan invoice yang dipilih. Uji callback dengan nilai sel dan indeks,
lalu pastikan hasil dialog kembali ke invoice tersebut.
[Regresi Proton](../../../Proton/tests/pelunasanMulti.test.js)

#### Row position can differ from the loaded array

Indeks grid adalah posisi yang dirender. Cari baris berdasarkan ID sel dan
hitung indeks array saat diperlukan, misalnya untuk pemulihan scroll.
Berikan umpan balik jika ID tidak ada pada halaman yang dimuat. Periksa
hak akses dan status saat aksi dijalankan. Uji indeks yang berbeda, indeks
yang kosong, dan ID asing yang harus berhenti sebelum akses data.
[Regresi Spiritia](../../../Spiritia/v2/tests/cashAdvance.test.js)

### Enter tidak pindah ke baris berikutnya

Periksa navigasi bawaan dahulu. Kontrak platform menetapkan Enter untuk
membuka atau menyimpan sel dan Tab pada sel terakhir untuk menambah baris.
Untuk form yang memang memiliki alur Enter kustom, gunakan
`keyboardNav: false` sesuai kontrak platform dan cek tiga transisi
berurutan, yaitu kolom editable berikutnya, kolom editable pertama pada
baris berikutnya, lalu baris baru saat benar-benar di baris terakhir.
`editOnEnter` sendiri hanya mengatur masuk ke mode edit. Pada handler
classic yang sudah ada, cocokkan posisi sel dengan key kolom editable yang
stabil dan ganti listener lama saat inisialisasi ulang. Uji juga perpindahan
baris tengah dan form yang dibuka ulang.
[Kontrak navigasi](../../../_agent-guide/reference/LAYER2-FORM-RUNTIME.md)

## Sinkronisasi dan kalkulasi

### Baris lama masih terlihat setelah dihapus

Pada form classic yang mengelola baris sendiri, model dan datasource yang
dirender bisa berbeda. Normalisasi data input menjadi array, perbarui array
model sambil mempertahankan metadata yang dibutuhkan save seperti
`{ delete: 1 }`, lalu refresh lewat `assignData({ data: nextRows })` pada
grid yang bersangkutan. Jika beberapa grid kondisional memakai satu
`detailKey`, verifikasi instance yang aktif dan sinkronkan setiap instance
yang relevan sekali. Hindari menulis langsung ke `datasource.controls`,
`dataSubject`, atau memanggil `setValue` pada kontrol repeat/detail. Uji
model, baris yang terlihat, dan payload saat berpindah mode.
[Contoh Contract](../../../BERCA/contractForm.js)

### Conditional Grid Visibility

Periksa computed display bila grid tersembunyi tetapi tabel kosong tetap
muncul. Class seperti `d-block` dapat menimpa visibility Formly melalui
`!important`. Pertahankan `expressions.hide` dan batasi styling pada border,
warna, dan overflow. Bila grid terlihat memerlukan `display: block`, gunakan
rule biasa yang dibatasi ke host terlihat, misalnya
`.endo-it-grid:not([hidden]) { display: block; }`. Uji kedua mode dengan
stylesheet utilitas terpasang. [Regresi Item Transfer](<../../../Endo Medika/test/itemTransferRequestForm.test.js>)

### onCalc berulang atau total tertinggal

Jika handler untuk `watchKey` menulis kembali ke kontrol yang sama,
`setValue` dapat memicu handler lagi dan berakhir pada
`Maximum call stack size exceeded`. Tulis hanya ke kontrol turunan di luar
`watchKey`. Jika array form masih menyimpan nilai sebelum edit, hitung total
dengan mengurangi nilai lama baris dan menambahkan argumen `value` dari
`onCalc(rowCtls, value, key)`. Penulisan ke key yang sama memerlukan
penekanan emisi yang sesuai perilaku yang diminta. Uji satu edit, total
yang dihasilkan, dan jumlah pemanggilan handler.

## Pemuatan data FINA

### Extended field kosong atau salah skala

Telusuri sumber FINA yang sebenarnya. Tambahkan kolom query ke setiap jalur
pemuatan yang relevan, petakan ke key grid, dan gunakan field
`extended.customfieldN` yang sesuai saat data memang disimpan kembali.
Jika nilai tersimpan memakai skala berbeda, konversikan berdasarkan nilai
bisnis yang telah diverifikasi. Untuk field tampilan, cek bahwa field
terpisah dari `watchKey`, formula total, dan template cetak sesuai
kebutuhan. Uji dokumen baru, reload dokumen tersimpan, dan total dokumen.
[Panduan FINA Cloud](../../../_agent-guide/07-fina-cloud.md)

### Batch expiry on reopened sales invoices

Jika Expired Date muncul saat memilih DO tetapi kosong saat membuka ulang
SI dengan Batch No, bandingkan field di kedua query. Kasus Endo Medika
memerlukan `ARINV.ARINVOICEID.USEDINSIID.ARINVDET.ITEMRESERVED5` sebagai
`itemreserved5` dari baris DO yang sama dengan `ITEMRESERVED4`. Kedua
mapper sudah membaca `itemreserved5`. Periksa kolom query, mapper grid,
dan tanggal pada SI yang dibuka ulang dengan DO yang punya expiry.
[Regresi query](<../../../Endo Medika/Trunk/test/lib_qry.test.js>) · [Regresi form](<../../../Endo Medika/Trunk/test/SIForm.test.js>)
