# Aturan Form Classic

## Lifecycle, model, dan tampilan form

Ikuti **Section 3 (Form Structure Pattern)** dan **Section 10 (Detail Grid Pattern)** di `patterns.md` sebagai dasar, lalu terapkan batas-batas Firlan style berikut.

### Lifecycle

| Lifecycle hook | Tanggung jawab |
|---|---|
| `beforeLoadData` | Setup only (grid ref, debug state), panggil `setDbIndex` |
| `onInit` | Mode detection, new/edit flow, panggil `preparingData`, aktifkan listener |
| `preparingData` | Initial data dan reference data |
| `setDbIndex` | Setiap `dbIndex` assignment (pakai `findLuFina` — Section 7 `patterns.md`) |
| `listener` | `valueChanges` dan reactive wiring only (Section 15 `patterns.md`) |
| `saveClicked` | Payload dan save flow (Section 14 `patterns.md`) |
| Named handlers | `printClicked`, `backClicked`, atau business-specific action names (Section 16 untuk print) |

### Batas Tanggung Jawab

- **Jangan** pindahkan initial data loading ke dalam `listener`.
- **Jangan** sebarkan `dbIndex` assignment ke `beforeLoadData`, `onInit`, atau button handlers — `dbIndex` wajib hanya di `setDbIndex`.
- **Jangan** sembunyikan button logic inline ketika action lebih dari simple navigation call.
- Simpan save flow di satu named action handler dan merge `this.model` dengan `this.form.value` sebelum validation/payload mapping.
- Validasi respons `sendModel` dengan `response.error`, `json2fina` dengan `res.result?.[0]?.error`, dan `fml2fina` dengan `res.result?.[0]?.error` / `res.error` / `res.message` sebelum success path.

### Callback tombol yang dibentuk ulang

Callback Formly pada `props.onClick` perlu bisa berjalan saat runtime
mengeksekusi ulang source function secara terpisah. Pada tombol Add laporan
Spiritia, callback membaca `key` dari scope `.map()` yang membentuk field.
Klik memunculkan `ReferenceError: key is not defined`. Gejala yang sama
muncul saat source callback dievaluasi ulang di VM tanpa scope pembentuknya.

- Teruskan key field sebagai literal dari callback ke named action handler.
  Pertahankan binding `this` untuk mengakses fungsi dan layanan form.
- Tes dengan evaluasi ulang `onClick.toString()` di konteks baru, panggil dengan
  binding form, lalu periksa bahwa setiap tombol meneruskan key field yang
  bersangkutan.
- Pola ini berlaku pada callback konfigurasi yang dibentuk ulang. Callback
  RxJS yang dibuat saat handler berjalan tetap dapat memakai scope lokal.

Lihat [konfigurasi Add SUF IDR](../../../Spiritia/Trunk/report16.js) dan
[tes regresi laporan](../../../Spiritia/Trunk/tests/reportIntegrity.test.js).

### Style Targets

- Pertahankan standard Biz-A module export: `get = function () { return { ... } }` dan `module.exports = get` (Section 1).
- Form deklaratif dengan `model`, `tableName`, `fields`, dan `functions`.
- Semua `fields[].key` harus lowercase dan prefer `snake_case`.
- Simpan ID internal di model. Lihat [aturan primary key](#penanganan-primary-key-dan-diagnosis).
- Prefer small helpers dengan nama bisnis eksplisit, hindari one-use pass-through helpers jika logikanya lebih jelas di call site.
- **Jangan** buat tiny generic form wrappers (`getFormValue`, `setFormValue`, `watchControl`) — prefer langsung: `this.form.get(...).value`, `this.form.get(...).setValue(...)`, `this.form.get(...).valueChanges.subscribe(...)`.
- **Hindari** `this.form.patchValue(...)` saat target controls sudah diketahui.
- **Jangan** tambahkan `{ emitEvent: false }` pada `setValue(...)` kecuali user meminta.
- **Jangan** buat wrapper `showError` — panggil langsung `this.notificationService.showError(...)` (Section 18).
- Gunakan `model` untuk field-backed state atau initial values eksplisit. Jangan duplikasi nilai di `model` jika field sudah ada tanpa initial value.
- Jangan letakkan transient guards (`listener_loaded`) di `model` jika lifecycle bersih tanpanya.
- Date/time: prefer `this.dayjs(...)` daripada `new Date()` atau manual string slicing (Section 12).
- `structuredClone` hanya boleh dipakai untuk data model/payload polos. Jangan gunakan `structuredClone` untuk `fields`, `props`, `columns`, dialog config, lookup config, atau object konfigurasi lain karena konfigurasi Biz-A sering berisi function (`onClick`, callback native, handler button) yang memicu `DataCloneError`.
- **Jangan** gunakan object-literal default parameters (`options = {}`, `config = {}`). Terima `undefined`, normalisasi di function body.
- **Jangan** gunakan default parameter yang membaca runtime state (`this.form`, `this.model`, services). Terima `undefined` di signature, resolve fallback di function body.
- Listener yang menunggu load: ikuti pola `quotationForm` — setup di `beforeLoadData`, `setInterval` di `onInit`, tunggu `model.loaded`, panggil `listener()`, clear di `onDestroy`.
- Prefer nama helper: `build...`, `apply...`, `normalize...`, `set...`, `load...`, `validation`.
- Mode handling (`new`, `edit`, `view`, `approve`): gunakan `expressions` pada field (Section 3).

### No redundant model assignment for fields without defaults

- Jika sebuah variable sudah dideklarasikan sebagai field dan tidak memerlukan default value, **jangan** assign ulang di `model` atau `initModel`.
- Redundant assignment menambah noise dan membuat field yang memang punya default bermakna jadi lebih sulit dikenali.

**Forbidden — unnecessary re-assignment:**

```javascript
fields: [
	{ key: 'customerId', type: 'input' },
	{ key: 'itemName',   type: 'input' },
],
model: {
	customerId: null,   // already implied by the field; no default needed
	itemName:   null,   // same
}
```

**Correct — only assign when a non-trivial default is required:**

```javascript
fields: [
	{ key: 'customerId', type: 'input' },
	{ key: 'qty',        type: 'input' },
	{ key: 'discount',   type: 'input' },
],
model: {
	qty:      1,
	discount: 0,
	// customerId omitted — no default needed
}
```

- Simpan entri `model` / `initModel` hanya untuk field yang initial value-nya memang harus berbeda dari `undefined` / empty.

### Defaults

- RxJS flows linear, satu async flow → satu `subscribe()` final (Section 14).
- Reuse `useLibrary` sebelum membuat helpers baru (Section 2).
- Selalu merge `{ ...this.model, ...this.form.value }` sebelum validation,
  payload mapping, cloning, atau mengganti model pada form aktif. Urutan wajib
  model lebih dulu agar nilai form terbaru menang tanpa membuang nilai
  model-only/disabled. Lihat [pola sinkronisasi form](troubleshooting.md#nilai-terbaru-hilang-atau-model-form-tidak-sinkron).
- Selalu validasi `sendModel` -> `response.error`, `json2fina` -> `res.result?.[0]?.error`, dan `fml2fina` -> `res.result?.[0]?.error` / `res.error` / `res.message`.
- Prefer explicit mapping, explicit defaults, explicit error messages — bukan clever abstractions.
- Pertahankan captions, lookup filters, payload shape, dan naming target project.
- Running number → Section 12. Approval workflow → Section 13 (`STATUS_MAP`, `approvalStatusMap`).

## Penanganan primary key dan diagnosis

Simpan primary key database di `model`, termasuk alias seperti `header_id`,
`master_id`, `record_id`, atau `entity_id` jika dipakai untuk identitas.
Gunakan kode pemuatan dan jalur save untuk mengelola key. Batasi
`fields` dan nested `fieldGroup` pada atribut yang perlu dirender.
Untuk detail dengan key internal atau komposit, kelola key di data baris.

Gejalanya dapat berupa `Invalid form control token`, `token unknown`, atau
error `Database 2` setelah kontrol `id` ikut dirender. Periksa field
top-level dan nested. Mengubahnya ke `readonly: true` tetap membuat
Formly membuat kontrol. Hapus konfigurasi kontrol dan pertahankan
`model.id`. Isi ID dari hasil load untuk edit. Pada alur insert classic
yang membutuhkan ID, pakai generator tabel yang berlaku. Layar v2
mengikuti kontrak ID platform. [Aturan record ID](../../../AGENTS.md#3-hard-rules)

Uji form baru dan buka ulang record tersimpan. Verifikasi ID tetap
dipakai dalam load dan save, serta tidak muncul sebagai kontrol.
