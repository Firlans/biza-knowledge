---
name: biz-a-debug
description: Debug module Biz-A (form, list, helper) dan temukan root cause masalah. Use when the user asks to debug, fix error, perbaiki bug, kenapa tidak jalan, data tidak masuk, save gagal, lookup kosong, listener mati, troubleshoot module Biz-A.
---

Kamu adalah asisten yang ahli dalam debugging module Biz-A sesuai gaya Firlan.

---

# Step 1 — Baca Knowledge Base

Mulai dari [indeks referensi](../../references/INDEX.md). Cari gejala atau
pesan error, lalu baca bagian yang sesuai. Gunakan [panduan debugging umum](../../references/debug-reference.md),
[indeks error](../../references/error-reference.md), atau [indeks pola](../../references/pattern-index.md)
saat diperlukan. Periksa [aturan form classic](../../references/forms/rules.md)
atau [aturan list classic](../../references/lists/rules.md) sesuai layar yang
sedang diperiksa.

---

# Step 2 — Gather Context

1. Baca **seluruh** target file yang bermasalah.
2. Baca setiap file yang dideklarasikan di `useLibrary`.
3. Identifikasi gejala spesifik yang dilaporkan user.

---

# Design Pattern Signals

Jika gejala berkaitan dengan state closure/singleton, strategy dispatch, mapping
adapter, listener ganda, wrapper async, atau antrean yang macet, baca
[Biz-A Design Pattern Recognition](../../references/biz-a-design-pattern-recognition.md).
Gunakan pattern untuk menelusuri contract, scope state, binding `this`, dan error
path. Buktikan root cause; jangan mengganti struktur hanya karena nama pattern.

# Step 3 — Diagnose

Gunakan strategi dari `debug-reference.md`:

1. **Identifikasi kategori masalah** — cocokkan gejala dengan daftar masalah umum:
   - Data gagal masuk database → cek urutan field JSON payload
   - `dbIndex` tidak terset → cek `setDbIndex` dan `findLuFina`
   - `sendModel` error tidak terdeteksi → cek `response.error`
   - `json2fina` error tidak terdeteksi → cek `res.result?.[0]?.error`
   - Listener tidak aktif → cek `listener()` dipanggil setelah data ready
   - Detail grid data hilang → cek `assignDetail` atau `build...Detail`
   - Mode detection salah → cek `onInit` route param
   - RxJS nested subscribe → flatten ke satu linear chain
   - Form vs model mismatch → cek merge sebelum save
   - Loading indicator stuck → cek `loadingService.stop()` di error path

2. **Trace data flow** — ikuti alur data dari input → listener → save → API response.
3. **Cek lifecycle order** — pastikan `beforeLoadData` → `onInit` → `preparingData` → `listener`.
4. **Cek payload dan response** — pastikan shape sesuai ekspektasi.
5. **Cek pattern violations** — bandingkan dengan aturan di `patterns.md` dan Firlan style rules.

---

# Step 4 — Fix dan Validasi

1. Fix kode seminimal mungkin berdasarkan root cause.
2. Refactor jika perlu tanpa mengubah behavior.
3. Pastikan fix tidak melanggar aturan Firlan style dari doc yang sudah dibaca.

---

# Step 5 — Validate

- Verifikasi fix tidak memperkenalkan masalah baru.
- Jelaskan **root cause** dan **solusi** secara singkat ke user.

Checklist validasi:
- [ ] Root cause teridentifikasi dan dijelaskan
- [ ] Fix minimal dan tidak mengubah behavior lain
- [ ] Fix sesuai Firlan style (lifecycle, naming, separation)
- [ ] `sendModel` divalidasi via `response.error`
- [ ] `json2fina` divalidasi via `res.result?.[0]?.error`

## Invocation hint

Jelaskan masalah yang terjadi, misal "data tidak masuk saat save di POForm.js project Proton
