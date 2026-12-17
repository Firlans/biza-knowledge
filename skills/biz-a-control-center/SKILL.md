---
name: biz-a-control-center
description: "Create, inspect, and document Biz-A Control Center application/domain configs and BPM approval workflows. Use for App Config, APPLICATION_CONFIG, DOMAIN_CONFIG, required metadata, uploaded source names, script handler wiring, PR_BPM, workflow states/transitions, task assignment, and approval roles. Ordinary legacy form/list business logic uses the relevant Biz-A skill."
---

# Biz-A Control Center

Gunakan untuk konfigurasi aplikasi/domain, analisis script, dan workflow approval
Biz-A Control Center.

## Kontrak platform

Mulai dari [AGENTS.md di root repo](../../../AGENTS.md). Ikuti dokumen topik
`_agent-guide/` yang dirujuk di sana, serta instruksi khusus aplikasi jika ada.
Jika referensi lokal atau contoh lama berbeda soal perilaku platform, ikuti
kontrak root dan laporkan bagian yang sudah usang.

Gunakan fitur dan API yang dipublikasikan. Bila kebutuhan belum tercakup
dalam kontrak, sebutkan bagian yang belum jelas dan minta developer
mengonfirmasi ke tim platform. Catat temuan runtime pada konteks versi dan
database yang diuji.

## Struktur folder domain

Gunakan susunan ini untuk paket domain baru serta saat menata ulang paket
domain. Missi Idea memakai susunan ini di dalam `biz-a-domain/`.

```text
<root-domain>/
├── config/
│   ├── <domain1>/
│   │   ├── application.js
│   │   └── <domain1>Config.js
│   └── <domain2>/
│       ├── application.js
│       └── <domain2>Config.js
├── libraries/
│   ├── <library1>.js
│   └── <library2>.js
└── workflows/
    └── <WORKFLOW>.json
```

- Simpan file library browser `.js` langsung di `libraries/`.
- Gunakan satu folder `config/<domain>/` per domain. Letakkan `application.js`
  dan file konfigurasi domain berdampingan di dalamnya.
- Simpan hanya definisi BPM `.json` di `workflows/`.
- Unggah `libraries/` sebagai satu bundle, lalu unggah folder
  `config/<domain>/` yang dipilih dengan `--publish`. Daftarkan guard melalui
  **Admin → CLI Script** dengan nama sesuai `guardRuleKey` sebelum
  memublikasikan definisi BPM.
  [Panduan deploy](../../../_agent-guide/08-deploy-with-biza.md)
  [Panduan BPM](../../../_agent-guide/04-bpm.md)
  [Contoh Missi Idea](../../../Missi%20Idea/README.md#siapkan-bundle-library-domain)

## App Config dan Domain Config

- Untuk metadata, versi, menu, dan pemisahan classic/domain, baca panduan
  struktur aplikasi dan referensi lokal konfigurasi. [Struktur aplikasi](../../../_agent-guide/01-app-structure.md)
  [Metadata dan source domain](../../references/control-center/rules.md#metadata-source-domain-dan-event-binding)
- Cocokkan `domains[key].source` dengan `metadata.name@metadata.version`
  domain. Untuk masalah menu atau handler, telusuri menu, entry point,
  entity, structure, event binding, handler, dan paket library yang dimuat.
  [Library browser dan effects](../../../_agent-guide/02-client-libs-and-effects.md)

### Pola handler

Gunakan `<folder>.<file>.<nama function>` pada `events.<event>.handler` dan
`this.doFunction`. Segmen pertama memakai nama bundle yang diturunkan dari
folder unggah. Segmen kedua memakai nama file dalam huruf kecil tanpa
ekstensi. Segmen ketiga memakai nama fungsi persis seperti yang diekspor.
`eventBindings[].handler` memakai key event yang dideklarasikan di `events`.

Contoh `libraries.lib_quotationimport.createImportFunctions` menunjuk ke
fungsi `createImportFunctions` dalam `libraries/lib_quotationImport.js`.
[Config Quotation](../../../Missi%20Idea/biz-a-domain/config/quotation/quotationConfig.js)

## Workflow approval BPM

- Tentukan apakah instance mengikuti header atau detail. Cocokkan entity dan
  ID pada save atau initiate, lookup instance, transisi, serta history.
  Periksa role transisi, assignment task, dan guard sesuai workflow yang
  sedang dikerjakan. [Panduan BPM](../../../_agent-guide/04-bpm.md)
  [Contoh approval Procurement](../../references/workflow/rules.md#deklarasi-workflow-berdasarkan-pr_bpm)
- Gunakan engine BPM dengan role dari sesi terverifikasi. Untuk `DOMAIN_RULE`,
  periksa nama dan pemasangan CLI script sebelum publikasi workflow.
  [Panduan CLI script](../../../_agent-guide/03-cli-scripts.md)

## Verifikasi dan publikasi

- Nyatakan cakupan hasil secara eksplisit. Parsing, pengujian lokal, pembuatan
  template, dan eksekusi di browser memberikan bukti yang berbeda.
- Jika pengguna meminta deploy, gunakan `biza` global dan target test yang
  disebut secara lengkap sesuai `AGENTS.md`. Untuk domain, unggah library
  terlebih dahulu, lalu config. Gunakan jalur publikasi BPM yang didokumentasikan
  untuk definisi workflow. [Panduan deploy](../../../_agent-guide/08-deploy-with-biza.md)
