# Indeks Referensi Biz-A

Pilih topik, cari gejala atau kata kunci, lalu buka bagian yang ditautkan.
Jika tidak ada yang cocok, cari contoh lokal sebelum memakai sumber eksternal.
[Indeks pola implementasi](pattern-index.md) · [Pola pengelolaan referensi](reference-organization-pattern.md)

## Form

| Gejala atau kata kunci | Referensi |
|---|---|
| Lifecycle classic, field default, model dan `initModel` | [Aturan form](forms/rules.md#lifecycle-model-dan-tampilan-form) |
| Primary key, PK di `fields` atau `fieldGroup`, `Invalid form control token` | [Primary key form](forms/rules.md#penanganan-primary-key-dan-diagnosis) |
| Tombol Formly Add memunculkan `key is not defined`, `props.onClick` membaca variabel dari `.map()`, callback dibentuk ulang dari source | [Callback tombol yang dibentuk ulang](forms/rules.md#callback-tombol-yang-dibentuk-ulang) |
| `this.filter is not a function`, `afterClosed()`, pembatalan dialog, operator RxJS tidak tersedia pada runtime | [Operator dialog](debug-reference.md#12-thisfilter-is-not-a-function-saat-membuka-dialog) |
| opening record lists, history rows, selectable grids, previously created records from a form | [Dialog daftar riwayat dan pemilihan baris](forms/troubleshooting.md#dialog-daftar-riwayat-dan-pemilihan-baris) |
| loading form tertinggal saat query gagal atau form ditutup, `loadingService.stop`, `finalize`, `unsubscribe` | [Loading Indicator](patterns.md#loading-indicator) |
| changing scalar form field into one-to-many child rows, moving header value into existing detail rows (`QUOTATIONDET`), selectable related records (`spr_number`), Firebird child-row generator failures, reopen approval buttons, custom privileges (`skip approval reopen`, `approve reopen`, `reject reopen`) | [Lookup baris detail dan akses reopen approval](forms/troubleshooting.md#lookup-baris-detail-dan-akses-reopen-approval) |
| recent user input disappears after dialog, step change, lookup selection, repeat update, detail-grid refresh, model replacement, `form.value` newer than `model`, spread order, View/Edit form blank after successful query, initial control defaults overwrite loaded data, async model update leaves loading visible, `checkExpressionOn`, `field.options.detectChanges` | [Nilai terbaru hilang atau model form tidak sinkron](forms/troubleshooting.md#nilai-terbaru-hilang-atau-model-form-tidak-sinkron) |
| lookup kosong saat form dibuka dari list JV, No. Uang Muka, ID dari rute, label `defaultDisplay` | [Prefill a lookup when opening a form from a list](forms/troubleshooting.md#prefill-a-lookup-when-opening-a-form-from-a-list) |
| dependent lookup empty before Collect, BO Number, Doc No, Part Number, replace `lookupOptions` to reload filters | [Reload a dependent lookup](forms/troubleshooting.md#reload-a-dependent-lookup-after-its-filters-change) |
| Collect kosong meskipun query mengembalikan data, IBTR No terhapus, `valueChanges` mengirim ulang ID lookup yang sama | [Repeated lookup values during Collect](forms/troubleshooting.md#repeated-lookup-values-during-collect) |
| dynamically adding/removing fields inside Formly `repeat`, `selection-list` controlled repeat columns, custom-column fields in repeat rows, stale/duplicated repeat fields, listener looping after repeat `fieldGroup` changes | [Perubahan field dinamis pada repeat Formly](forms/troubleshooting.md#perubahan-field-dinamis-pada-repeat-formly) |

## List

| Gejala atau kata kunci | Referensi |
|---|---|
| `this.f(...).<helper> is not a function` setelah navigasi, `applyQuotationPrivileges`, respons privilege terlambat, komponen list dan form memakai instance yang sama, `onDestroy` belum berjalan | [Callback list setelah navigasi](lists/rules.md#callback-list-berjalan-setelah-form-tujuan-terbuka) |
| Filter header Status, kolom terhitung pada list classic FINA, `distinct: true`, `Token unknown` pada `CASE`, `SO.STATUS` | [Filter header untuk kolom terhitung](lists/rules.md#filter-header-untuk-kolom-terhitung) |
| overlapping, clipped, or crowded buttons in Biz-A list `Action` column | [Tombol Action bertumpuk atau terpotong](lists/troubleshooting.md#tombol-action-bertumpuk-atau-terpotong) |
| enabling, disabling, hiding, or changing Biz-A list row action per row, button config properties ignored, `tbody`, `tr:nth-child`, rendered action-cell selectors, semua tombol tampil karena class host tidak ikut berubah, identitas baris grid | [Visibilitas aksi berbeda per baris](lists/troubleshooting.md#visibilitas-aksi-berbeda-per-baris) |
| kolom list tidak muncul walau privilege aktif, sinkronisasi `columns` dan `displayedColumns`, setup tombol dan kolom pada `beforeLoadData`, pagination kembali ke halaman pertama, Next aktif tapi range tetap, filter tanggal hilang saat pindah halaman, validasi aksi list sebelum membuka form, status Approved dan referensi FINA, request masuk hilang, Mapping Warehouse, Gudang Pemohon dan Gudang Pemberi, filter list per divisi sebelum paginasi, divisi tersimpan dan fallback dari mapping pembuat | [Struktur, filter, aksi, dan paginasi](lists/rules.md#struktur-filter-aksi-dan-paginasi) |
| adding a field beside a Biz-A/Formly list table, inline input next to `body > app-root > app-list > div > table`, table wrapper flex, keeping list body siblings in their original position, built-in `fields` component on a list | [Field inline di samping tabel list](lists/troubleshooting.md#field-inline-di-samping-tabel-list) |
| dropdown list tidak tampil, hanya tombol Terapkan Filter terlihat, panel filter seperti SI List, `scheduleCustomForm`, `addCustomForm` | [Dropdown when list fields do not render](lists/troubleshooting.md#dropdown-when-list-fields-do-not-render) |

## Detail Grid

| Gejala atau kata kunci | Referensi |
|---|---|
| Grid kondisional kosong tetap terlihat, `expressions.hide`, Bootstrap `d-block` | [Visibilitas grid kondisional](detail-grid/troubleshooting.md#conditional-grid-visibility) |
| Tombol Potongan tampil tetapi dialog tidak terbuka, `arinvoiceid` dan nilai sel `onClick` | [Aksi tidak membuka dialog](detail-grid/troubleshooting.md#custom-row-button-opens-no-dialog) |
| ID benar tetapi aksi berhenti, indeks grid berbeda dari data yang dimuat | [Identitas baris](detail-grid/troubleshooting.md#row-position-can-differ-from-the-loaded-array) |
| detail-grid header overlap, clipped headers, misaligned headers, generated item print table columns | [Header bertumpuk atau terpotong](detail-grid/troubleshooting.md#header-bertumpuk-atau-terpotong) |
| detail-grid horizontal scroll, table outside frame, nowrap columns, clipped number or money values, column width in rem, centering rendered cells with `justifyContent` instead of `textAlign` | [Scroll horizontal dan angka terpotong](detail-grid/troubleshooting.md#scroll-horizontal-dan-angka-terpotong) |
| detail-grid background color, text color, column-level visual styling, border antarkolom, vertical dividers, `borderInlineEnd`, `backgroundColor`, `rowStyleFn`, style like `contractForm.js` | [Warna dan garis pembatas kolom](detail-grid/troubleshooting.md#warna-dan-garis-pembatas-kolom) |
| detail-grid column expressions, avoiding hardcoded `props.columns[index]`, moving detail-grid columns, dynamic labels/required rules by `key` or `className`, markers such as `hide-consumable` | [Ekspresi rusak setelah urutan kolom berubah](detail-grid/troubleshooting.md#ekspresi-rusak-setelah-urutan-kolom-berubah) |
| stored Send status disappears, mixed draft and final rows in one select column, `beforeEdit`, `afterEdit`, `grid.isEditing.set(false)` | [Stored status in editable select](detail-grid/troubleshooting.md#stored-status-disappears-in-an-editable-select-column) |
| detail-grid rows remain visible after model/form data changed, custom detail delete buttons, stale `gridItems`, `assignData`, `dataSubject`, conditional grids, empty duplicate grid despite `expressions.hide`, `d-block` overriding Formly visibility | [Baris lama masih terlihat setelah dihapus](detail-grid/troubleshooting.md#baris-lama-masih-terlihat-setelah-dihapus) |
| hiding or manually controlling Biz-A form detail-grid Add/Delete button, `props.addBtn`, `props.deleteBtn`, custom `Action` column buttons, mode-specific row action visibility, tombol Potongan tidak membuka dialog, nilai sel dan indeks baris pada `onClick`, aksi tidak jalan saat indeks grid berbeda dari posisi data | [Tombol Add atau Delete tetap terlihat](detail-grid/troubleshooting.md#tombol-add-atau-delete-tetap-terlihat) |
| detail-grid Enter key behavior, keyboard cell navigation, FINA-like data entry, focusing next column/row, adding new detail row only from last row | [Enter tidak pindah ke baris berikutnya](detail-grid/troubleshooting.md#enter-tidak-pindah-ke-baris-berikutnya) |
| `Maximum call stack size exceeded`, repeated `onCalc` firing, auto-calculated detail-grid totals, detail-grid handler writing to a watched control | [onCalc berulang atau total tertinggal](detail-grid/troubleshooting.md#oncalc-berulang-atau-total-tertinggal) |
| adding or debugging FINA-backed `detail-grid` field, `EXTENDED.CUSTOMFIELD*`, `extended.customfield*`, form-only grid columns, fields that must load/save but not affect totals, FINA loaded amount scale mismatches | [Extended field kosong atau salah skala](detail-grid/troubleshooting.md#extended-field-kosong-atau-salah-skala) |
| Expired Date kosong pada SI lama yang memiliki Batch No, query saat pilih DO dan buka SI, `USEDINSIID`, `ITEMRESERVED5` | [Batch expiry on reopened sales invoices](detail-grid/troubleshooting.md#batch-expiry-on-reopened-sales-invoices) |

## Lampiran

| Gejala atau kata kunci | Referensi |
|---|---|
| file attachments, PDF/image BLOB columns, `input-file`, `updateImg`, `btoa`, attachment `queryData` errors, `n.map is not a function`, `Bad control character in string literal` while loading attachment | [BLOB, pemilihan file, dan preview lampiran](attachments/troubleshooting.md#blob-pemilihan-file-dan-preview-lampiran) |
| staged document attachment, `FILE_NAME` null when linking, `Column unknown SP_BANK_DOCUMENT_ID`, attachment retry by primary key, picker `valueChanges` and detail grid, Preview in a new tab | [Penautan lampiran ke dokumen](attachments/troubleshooting.md#linking-an-uploaded-row-to-its-document) |
| `The type "attachments" could not be found`, Formly attachment field registration, browser multi-file picker from a button | [Picker and preview](attachments/troubleshooting.md#picker-and-preview-with-a-separate-attachment-grid) |
| Excel attachment preview, pratinjau banyak sheet, XLS/XLSX, `sheetRows`, range cut off, row and column pagination | [Preview a complete Excel sheet](attachments/troubleshooting.md#preview-a-complete-excel-sheet) |

## Query dan penyimpanan data

| Gejala atau kata kunci | Referensi |
|---|---|
| add/save master record, penambahan data, FINA json2fina vs Biz-A sendModel, EXTENDEDDETID, Column unknown ID saat tambah supir, executeBlock untuk INSERT/UPDATE/DELETE, executeBlock hanya SELECT, raw SQL writes, hasil SELECT kosong, executeBlock success OK tanpa data | [Pemilihan API baca dan tulis](data/rules.md#pemilihan-api-baca-dan-tulis) |
| report FINA POST langsung ke IP, CORS, HTTP 408, executeBlock localhost, parameter URL `ip_address`, subdomain kosong, DB index FINA, audit atau budget Biz-A | [Transport laporan FINA lokal](data/rules.md#local-fina-report-transport) |
| migrasi `http.post` report FINA lokal dari `/block` atau `/list`, `executeBlock` atau `queryData`, `JSON.parse(response.data)`, mempertahankan query dan format respons | [Migrating mixed block and list requests](data/rules.md#migrating-mixed-block-and-list-requests) |
| detail-grid empty date displays `Invalid Date`, Firebird `DATE` save fails with `Database 2 muncul error: conversion error from string "2026-09-23 00:00:00:000"`, normalize header/detail date before `sendModel` | [Konversi tanggal sebelum penyimpanan](data/troubleshooting.md#konversi-tanggal-sebelum-penyimpanan) |
| FINA `Invalid value for field 'INVOICEDATE'`, `CHEQUEDATE`, `EXCHANGEDATE`, Submit Date, normalize Biz-A timestamps before `json2fina` | [FINA rejects INVOICEDATE](data/troubleshooting.md#fina-rejects-invoicedate) |
| `token unknown` atau `Unexpected end of command` pada `queryData`, subquery bertingkat di filter, Pilih SO saat edit DO, long relation paths, collect/search filters across many tables, BO Maintain collect by `doc_no`/customer | [Query relation path atau filter bertingkat gagal](data/troubleshooting.md#query-relation-path-atau-filter-bertingkat-gagal) |
| earliest schedule first, urut paling cepat dimulai, tanggal mulai dan jam mulai, `queryData` ordering shared by Home and list | [Query dengan Sorting & Pagination](patterns.md#query-dengan-sorting--pagination) |

## Skema dan migrasi database

| Gejala atau kata kunci | Referensi |
|---|---|
| converting master lookup table from business-code `ID` to integer `ID` plus `CODE`, separating stored foreign keys from displayed/searchable codes, branch-like lookups where `branch_id` becomes numeric while document numbers still need old code | [Migrasi lookup dari kode ke ID](database/troubleshooting.md#migrasi-lookup-dari-kode-ke-id) |
| incomplete `BRANCH.ID` migration, integer column with empty IDs, missing primary key, `TMP_BRANCH_ID_MAP`, downstream FK preflight | [Partially applied Branch ID migration](database/troubleshooting.md#verify-a-partially-applied-migration-before-adding-new-foreign-keys) |
| renaming database column already used by another table, foreign key, primary key, trigger, queryData path, list action column, save payload, Firebird dependency errors (`Column <field> from table <table> is referenced in <trigger>`), system-table verification queries after rename | [Ganti nama kolom dengan dependensi](database/rules.md#ganti-nama-kolom-dengan-dependensi) |
| creating or changing Biz-A database tables, Firebird DDL, migrations, generators, triggers, primary keys, nullable end date, `CHECK` and `UNKNOWN` | [Standar skema Biz-A](database/rules.md#standar-skema-biz-a) |
| renaming Firebird generators/sequences, standardizing generator names to `<TABLE>_GEN`, `GEN_ID`, `NEXT VALUE FOR`, `RDB$DEPENDENCIES`, `RDB$GENERATORS`, Firebird error `cannot delete GENERATOR ... there are dependencies` | [Ganti nama generator Firebird yang direferensikan](database/troubleshooting.md#ganti-nama-generator-firebird-yang-direferensikan) |

## Control Center

| Gejala atau kata kunci | Referensi |
|---|---|
| Biz-A Control Center, App Config, APPLICATION_CONFIG, DOMAIN_CONFIG, metadata wajib, metadata.version is required, source domain upload, analisis event binding dan handler library, library belum ditambahkan ke Biz-A, biza add library | [Metadata, source domain, dan event binding](control-center/rules.md#metadata-source-domain-dan-event-binding) |
| `relation ... does not exist`, HTTP 500 saat afterLoadData, `quotation_approval_member`, Mapping Approval, entitas external dan schema database target | [Periksa query inisialisasi](control-center/rules.md#query-inisialisasi-gagal-karena-relation-tidak-ditemukan) |
| `ctx.entityId`, ID di URL form, event `afterLoadData` kosong, `recordsTotal`, `data` berisi teks JSON, kolom `TABLE.COLUMN`, kode divisi tidak terbaca | [ID form dan bentuk hasil queryData](control-center/rules.md#id-form-dan-bentuk-hasil-querydata) |
| Publish sukses tetapi menu hanya menampilkan Home, APPLICATION_CONFIG__PUBLISH_STATUS, CommonJS `module.exports = get;`, template `main` belum terhubung | [Pemeriksaan publish menu](control-center/rules.md#publish-sukses-tetapi-menu-hanya-menampilkan-home) |
| Pindah `menu.json` ke App Config, `ENTRY_POINT_UNKNOWN`, `externalUrl` membuka tab baru | [Menu classic di App Config](control-center/rules.md#menu-classic-dipindahkan-ke-app-config) |

## Workflow dan approval

| Gejala atau kata kunci | Referensi |
|---|---|
| PR_BPM.json, BPM approval/approvement workflow, initialStateCode, state/transisi workflow, assignment task, role approver, PURCHASE_REQUEST_ITEM, initiate/availableTransitions/executeTransition | [Deklarasi workflow berdasarkan PR_BPM](workflow/rules.md#deklarasi-workflow-berdasarkan-pr_bpm) |
| User Group lama, Workflow roles are not available on this database, role terbit tidak tampil, pemetaan role workflow | [Workflow roles pada User Group lama](workflow/rules.md#workflow-roles-pada-user-group-lama) |
| Kandidat member Mapping Approval, User Group, `SYS$BPM_ROLE_GROUP`, role Quotation, role dicabut sebelum Simpan | [Kandidat member berdasarkan Workflow roles](workflow/rules.md#kandidat-member-berdasarkan-workflow-roles) |
| Item Transfer approval, batch stock reused across rows, Unit 1 balance, Qty Request 0 on split remainder, `APPROVAL_ITEM_KEY`, rejection reason on remainder, approval buttons stay busy after validation error | [Saldo batch, sisa permintaan, dan retry Item Transfer](workflow/troubleshooting.md#saldo-batch-sisa-permintaan-dan-retry-item-transfer) |
| Gudang Pemberi, Barang Tersedia, saldo positif di bawah Qty Request, dialog gudang menampilkan dash walau batch tersedia | [Warehouse availability](workflow/troubleshooting.md#warehouse-availability-and-approval-quantity) |

## FINA

| Gejala atau kata kunci | Referensi |
|---|---|
| FINA document detail rows duplicated/eliminated because of item group metadata (`groupno`, `group_quantity`, `detail_extended_guid`) | [Baris detail dari grup FINA berlebih atau hilang](fina/troubleshooting.md#baris-detail-dari-grup-fina-berlebih-atau-hilang) |
| FINA `Child item of grouping can not be edited.`, save Sales Invoice with a group child, `ITEMOVDESC` prefix, preserve `SEQ` | [Sales Invoice edit with group children](fina/troubleshooting.md#sales-invoice-edit-with-group-children) |
| Workshop Sales after Confirm to PSO, `supply_qty`, `bo_qty`, `do_qty`, allocation `done`/`onprogress` rows, saved BO values changing when edit/load displays confirmed record | [BO Workshop Sales berubah setelah Confirm](fina/troubleshooting.md#bo-workshop-sales-berubah-setelah-confirm) |
| JV-backed FINA approved forms/lists, Other Payment/Other Receipt approved flows, `JV.ID` vs `JV.JVID`, `jvid_fina`, Firebird error `Column unknown JV.ID` | [ID JV, nomor voucher, dan pencairan yang terposting](fina/troubleshooting.md#id-jv-nomor-voucher-dan-pencairan-yang-terposting) |
| FINA `Voucher No. ... already exist`, Spiritia settlement duplicate number, `TdmJV` payload `GLJV`, stored `JV.TRANSTYPE = 'JV'`, recovery after duplicate response, padded voucher, wrapped `data` rows, WIB date comparison | [Duplicate voucher number during FINA posting](fina/troubleshooting.md#duplicate-voucher-number-during-fina-posting) |
| edit atau hapus pencairan Open yang sudah terposting, respons FINA terputus saat edit atau hapus JV, penguncian settlement, perubahan detail tertunda di `JV_DATA`, finalisasi setelah FINA mengonfirmasi, hapus `CASH_ADVANCE_EDIT_DATA` | [Editing and deleting a posted advance](fina/troubleshooting.md#editing-and-deleting-a-posted-advance) |
| Review or Edit JV from Report Account History, restore applied filters and selected posting row after Save or Cancel, repeated `JVNUMBER` | [Kembali ke Account History](fina/troubleshooting.md#returning-from-jv-edit-to-account-history) |
| saving edited local Biz-A `JVDET` rows, preserving `JVDET.ID`, avoiding delete-all/recreate-all detail saves, deleting only detail IDs removed during edit, Other Payment/Other Receipt header rows with `SEQ = 0`, `header_jvdet_id` | [Simpan perubahan JVDET secara incremental](fina/troubleshooting.md#simpan-perubahan-jvdet-secara-incremental) |
| saving or updating FINA Item through `fml2fina`, FML XML, `ITEM.GUID`, `USERGUID`, `FML_GUID`, `PreferedVendor`, `PREFEREDVENDOR`, `categoryid`, `CategorId`, old/new value diffs, item Binloc/CF11, `EXMAS`, retry after partial item save | [Sinkronisasi Item melalui fml2fina](fina/troubleshooting.md#sinkronisasi-item-melalui-fml2fina) |
| FINA `Item No already exists`, Sub Part Number absent in Biz-A, Tambah Item FINA, existing item missing from local mapping | [Duplicate FINA item number](fina/troubleshooting.md#item-no-already-exists-in-fina) |
| akun potongan Pelunasan per invoice, FINA Customer Receipt, `ARINVPMT_DISC`, `DISCTAKENAMOUNT`, `DISCACCOUNT`, `INVPMTID`, nested discount in FML or `TdmARPayment`, kode alat per invoice pada tabel Biz-A lama, filter jenis akun Informasi Diskon, `GLACCNT.ACCOUNTTYPE` | [Akun potongan Customer Receipt per invoice](fina/troubleshooting.md#akun-potongan-customer-receipt-per-invoice) |
| FINA-backed document running numbers, SO number previews, `GETSONUMBER`, `SAVECTLNUMBER`, masked numbers like `SO-0121/____`, keeping Biz-A and FINA SO numbers synchronized | [Nomor dokumen Biz-A dan FINA tidak sinkron](fina/troubleshooting.md#nomor-dokumen-biz-a-dan-fina-tidak-sinkron) |

## Bank Book

| Gejala atau kata kunci | Referensi |
|---|---|
| Bank Book rows opening source forms, `openSourceForm`, `buildSourceFormQueryParams`, `mode=from_bankbook`, inconsistent readonly/back behavior after navigating from Bank Book, target forms using `applyFromBankBookMode` | [Mode readonly saat membuka dokumen sumber](bank-book/troubleshooting.md#mode-readonly-saat-membuka-dokumen-sumber) |
| Bank Book Biz-A rows, filtering approved/unapproved rows, Vendor Payment approved rows still appearing, `chequeid_fina`, `isfinasend`, `jvid_fina`, `APPROVED_BY_CTRL_PUSAT` | [Filter status approval Bank Book Biz-A](bank-book/troubleshooting.md#filter-status-approval-bank-book-biz-a) |
| FINA Bank Book/Petty Cash, akun lawan, baris atau saldo ganda, JV majemuk, `GLHISTID`, `COUNTER_ACCOUNTS` | [Akun lawan dan duplikasi baris Bank Book FINA](bank-book/troubleshooting.md#akun-lawan-dan-duplikasi-baris-bank-book-fina) |

## Laporan, cetak, dan Excel

| Gejala atau kata kunci | Referensi |
|---|---|
| Spiritia Report submenu numbering, nomor menu hilang setelah pindah halaman, `main` di `useLibrary` menimpa `onInit`, observer DOM terpasang berulang | [Penomoran submenu laporan hilang setelah navigasi](reports/troubleshooting.md#penomoran-submenu-laporan-hilang-setelah-navigasi) |
| Excel download recovery, `We found a problem with some content`, SheetJS/ExcelJS header colors, `sheetFormatPr`, missing `defaultRowHeight`, XLSX round trip passes but Microsoft Excel rejects file, NPWP/KTP identifier strings | [Excel meminta recovery saat membuka hasil ekspor](reports/troubleshooting.md#excel-meminta-recovery-saat-membuka-hasil-ekspor) |
| dropdown template import Excel, ExcelJS list validation, named range, pilihan dari master FINA, sheet opsi tersembunyi, kode dengan nol awal | [Dropdown pada template impor Excel](reports/troubleshooting.md#dropdown-pada-template-impor-excel) |
| `previewTemplateFina`, selectable or persisted FINA print templates, `templateid`, `TEMPLATE.TEMPLATETYPE`, named template filters, saved template resets to first option, Biz-A Print/Close preview, direct browser print, jsPDF Letter/Half Letter, landscape paper, fit to paper, hidden print iframe | [Pilihan template dan hasil cetak FINA](reports/troubleshooting.md#pilihan-template-dan-hasil-cetak-fina) |
| Simpan Sales Invoice omits `templateid`, Bill Panjang resets on reopen, `ARINV.TEMPLATEID`, exact Bill default | [Template selection on the Sales Invoice save form](reports/troubleshooting.md#template-selection-on-the-sales-invoice-save-form) |
| FINA print buram atau pecah piksel, `imageQuality`, JPEG compression, stroke thickness, upscaling, effective DPI, vector PDF | [Pixelated text and lines](reports/troubleshooting.md#pixelated-text-and-lines) |

## CLI dan runtime script

| Gejala atau kata kunci | Referensi |
|---|---|
| Halaman gagal setelah upload, `Unexpected token '{'`, `await is only valid in async functions`, `window.Function`, serializer CLI atau browser, destructuring parameter, deklarasi fungsi multiline | [Handler gagal setelah serialisasi fungsi](cli/troubleshooting.md#handler-gagal-setelah-serialisasi-fungsi) |
| `cli-script/`, konversi script Node, watcher, callback, `onInit(scriptData)`, argumen scheduler, `basic-ftp` | [Entry point watcher dan callback](cli/patterns.md#entry-point-watcher-dan-callback) |
| Biz-A CLI FTP watcher, FTP CSV files, saving pulled file names, scheduler `data.arguments` API config, `totalSaved: 0`, `Missing API config: url/dbindex`, Firebird date conversion errors from ISO strings, logging CSV rows as JSON, reducing large logs to error plus summary logs | [Watcher FTP menerima konfigurasi atau data yang salah](cli/troubleshooting.md#watcher-ftp-menerima-konfigurasi-atau-data-yang-salah) |

## Rilis dan rollback

| Gejala atau kata kunci | Referensi |
|---|---|
| Merge fitur Spiritia dari `v2` ke `Trunk`, revisi SVN memuat beberapa task, dependensi `useLibrary`, `svn copy` dengan riwayat asal | [Merge dan rollback fitur tertentu di SVN Trunk](deployment/patterns.md#merge-dan-rollback-fitur-tertentu-di-svn-trunk) |
| Skrip migrasi gabungan untuk beberapa fitur, sebagian kolom sudah punya migrasi di Trunk, urutan upgrade Firebird | [Migrasi gabungan](deployment/patterns.md#migrasi-gabungan-saat-sebagian-skema-sudah-ada-di-trunk) |
| Uji Jest hasil merge SVN saat `package.json` atau lockfile berkonflik, checkout Trunk terpisah, cocokkan hash file | [Uji merge saat manifest paket berkonflik](deployment/patterns.md#uji-merge-saat-manifest-paket-berkonflik) |
| SVN reverse merge, rollback paket fitur yang mencakup revisi koreksi, pertahankan commit Trunk setelah paket | [Reverse merge paket fitur](deployment/patterns.md#reverse-merge-paket-fitur-yang-sudah-di-commit) |

## Tampilan dan mobile

| Gejala atau kata kunci | Referensi |
|---|---|
| tampilan lebih baik, UI jelek/berantakan, visual consistency, theming, spacing, typography, alignment, density, responsive desktop/tablet/mobile/kiosk, light/dark, Material 3, WCAG contrast, hardcoded visual styles | [Biz-A Visual Design and Theming Index](visual-design-theming-index.md) |
| mobile layout, prototipe mobile, header/master/filter satu kolom, pasangan tanggal bersebelahan, jarak antarfield berlebih, ruang kosong hint/error Material, responsive cards, master hub dengan ikon/deskripsi, kartu kosong meskipun ada data, header/kolom native tidak dirender, tombol mobile hilang, pagination indicator kosong, Angular DomSanitizer menghapus `id`, `data-*`, atau `style`, banner terpecah pada host Formly inline, fallback typed row ID, cleanup helper UI | [Biz-A Mobile Layout Rules](mobile-layout-rules.md) |
| custom table columns, user-selected table columns, `visible_column`, column metadata with `key` / `value` / `label` / `type`, print table custom columns, formatting custom money columns | [Table Custom Column Flexible Rules](table-custom-column-flexible-rules.md) |

## Pola dan mutu implementasi

| Gejala atau kata kunci | Referensi |
|---|---|
| Pola implementasi umum, home, menu, library, lifecycle, query, save, otorisasi | [Indeks pola implementasi](pattern-index.md) |
| Helper, `lib_qry`, `lib_queryRaw`, `lib_utils`, batas tanggung jawab | [Aturan helper](helper-rules.md) |
| Lifecycle Proton, urutan inisialisasi, cleanup | [Lifecycle Proton](proton-lifecycle.md) |
| Pembuatan modul, refactor, TDD, cek mutu | [Checklist pembuatan](creation-checklist.md) |
| Refactor modul Biz-A, cek perilaku dan kontrak | [Checklist refactor](refactor-checklist.md) |
| TDD, fixture dan regresi | [Aturan TDD](tdd-rules.md) |
| Review akhir, quality gates | [Quality gates](quality-gates.md) |
| Debugging umum, loading, dialog, error runtime | [Panduan debugging](debug-reference.md) |
| Diagnosis berdasarkan pesan error Biz-A | [Indeks error](error-reference.md) |
| Learning Patterns PDF, learning-patterns-final-v1.1, Patterns.dev, Lydia Hallie, Addy Osmani, peta bab dan halaman sumber buku | [Learning Patterns - Referensi Utama](learning-patterns-reference.md) |
| Pattern dari Learning Patterns, Proxy, Prototype, Mixin, Mediator, Flyweight, Command, pendalaman Factory/Module/Singleton/Observer | [Learning Patterns - JavaScript Patterns](learning-patterns-javascript-patterns.md) |
| Provider, Container/Presentational, Render Props, Hooks, HOC/Higher-Order Component, Compound Component, prop drilling, reuse stateful logic | [Learning Patterns - Component Patterns](learning-patterns-component-patterns.md) |
| Rendering/performance patterns, CSR/SSR/SSG/iSSG, hydration, Server Components, Islands, loading sequence, import on visibility/interaction, route/bundle splitting, PRPL, tree shaking, preload/prefetch, list virtualization | [Learning Patterns - Rendering dan Performance](learning-patterns-rendering-performance.md) |
| Wajib sebelum membuat/mengubah setiap file proyek; pattern recognition/recognation Biz-A, kenali atau pilih design pattern, functional/plain object, Factory, Builder, Module/Closure, Singleton, Adapter, Strategy, Decorator/HOF, Observer/Pub-Sub, Middleware/Pipeline, Async Queue/concurrency | [Biz-A Design Pattern Recognition](biz-a-design-pattern-recognition.md) |
| custom privilege `view`, `create`, `edit`, `delete` per menu, `getCustomPrivileges`, akses form lewat URL langsung, izin dicabut sebelum simpan atau hapus | [Authorization & Privilege Pattern](patterns.md#custom-privilege-per-aksi) |
| pengingat Home mengikuti akses menu, `SYS$UGPRIV.PRIV`, `access: 'enabled'`, pencabutan akses saat refresh | [Pengingat yang mengikuti akses menu](patterns.md#pengingat-yang-mengikuti-akses-menu) |
| Supervisor ID `0` atau `"0"`, identitas sesi `getCurrentUser`, `isAdministrator`, mapping role dengan ID nol | [Sesi Supervisor dengan ID 0](patterns.md#sesi-supervisor-dengan-id-0) |
| repeated Biz-A patterns, extracting reusable helpers, moving query/data access out of form/list files, normalizing mode/navigation/button logic, reusing utilities | [Biz-A Normalize Pattern Rules](biz-a-normalize-pattern-rules.md) |
