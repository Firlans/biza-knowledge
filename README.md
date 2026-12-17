# Pusat kemampuan AI proyek

Semua materi AI yang dipelihara pengguna berada di folder ini.

| Folder | Isi |
|---|---|
| `skills/` | Skill pengguna, termasuk Biz-A, OpenProject Reader, Context7, PDF, dan penanda lock-changes yang deprecated |
| `rules/` | Rules Biz-A dan aturan eksekusi Codex di `exec/` |
| `references/` | [Indeks referensi aktif](references/INDEX.md) dan [pola pengelolaannya](references/reference-organization-pattern.md) |
| `docs/` | Manual, spesifikasi, dan dokumen pendukung yang sebelumnya di `.github/doc/` |
| `agents/` | Definisi agent yang dipelihara |
| `commands/` | Sumber command Claude dan perintah chat `close` untuk Codex |
| `instructions/` | Instruksi proyek dan prosedur Context7 |
| `config/` | Contoh konfigurasi MCP; konfigurasi asli di `private/` diabaikan Git |
| `archive/` | Naskah historis, termasuk referensi sebelum pemadatan di `archive/references/` |
| `scripts/` | Sinkronisasi entrypoint native aplikasi |
| `hooks/` | Hook Codex pembaca rules sebelum prompt, perintah terminal, dan edit file |

Edit materi di sini. Jalankan dari root proyek:

```powershell
python .agents/scripts/sync-native.py
```

`CLAUDE.md`, `.github/copilot-instructions.md`,
`.github/instructions/`, `.github/agents/`, dan `.claude/commands/` hanya
berisi pengarah dan metadata yang diperlukan aplikasi. Skill aktif berada di
`.agents/skills/`; salinan skill global dan `.github/skills/` telah digabungkan.

Sinkronisasi command juga membangun ulang `CLAUDE.md` dan
`.github/copilot-instructions.md`, yang dilacak SVN. Jalankan
`svn diff -- CLAUDE.md .github/copilot-instructions.md` setelah sinkronisasi
untuk memeriksa perubahan pada kedua pengarah itu.

Untuk menjalankan [penutupan chat](commands/close.md), kirim `close` di Codex
atau `/close` di Claude Code. Tambahkan `ringkasan saja` jika hanya perlu
ringkasan dan pesan commit SVN.

Generator menerbitkan file `commands/*.md` ke `.claude/commands/` untuk Claude
Code. Di Codex, pemicu pesan teks ditetapkan di
[`instructions/project.md`](instructions/project.md). Dukungan custom prompts
`/prompts:<nama>` sudah dihapus dari Codex CLI yang dipakai proyek ini
(0.166.0). [Perubahan Codex CLI](https://github.com/openai/codex/pull/16115)

`AGENTS.md` di root repo memuat panduan platform Biz-A yang dibagikan melalui
SVN. Untuk aturan Codex pribadi, gunakan `AGENTS.md` di direktori Codex pengguna
(`%USERPROFILE%\.codex` secara default) dan batasi instruksinya ke checkout ini.
Arahkan Codex ke `.agents/instructions/project.md` dan
`.agents/instructions/context7.md` dari root checkout.

Codex memerlukan `.codex/config.toml` dan `.codex/rules/default.rules`.
Script menghubungkannya ke sumber di sini memakai hard link NTFS, sehingga
keduanya membaca file yang sama. Jika filesystem tidak mendukung hard link,
script membuat salinan; jalankan ulang setelah perubahan. Jika editor
mengganti sebuah file secara atomik dan koneksi hard link terputus, selaraskan
isinya lalu jalankan script kembali. Script menolak menimpa konfigurasi native
yang berbeda agar perubahan manual tidak hilang.

Konfigurasi MCP Serena dan Context7 dipindahkan dari konfigurasi pengguna ke
`config/private/codex.toml`. File ini dan `.codex/config.toml` diabaikan Git
karena dapat berisi header autentikasi. Saat menyalin proyek ke komputer baru,
gunakan `config/codex.example.toml` sebagai dasar dan isi autentikasi secara
lokal sebelum menjalankan sinkronisasi.

Skill `.system`, paket plugin, metadata kepercayaan hook plugin, integrasi
runtime seperti `node_repl`, preferensi aplikasi, permission native
Claude/VS Code, login, sesi, dan cache tetap dikelola aplikasi masing-masing.
Materi tersebut bergantung pada instalasi aplikasi dan tidak disalin menjadi
skill proyek. Tidak ditemukan file memory pengguna untuk dipindahkan.

`migration-manifest.json` mencatat asal, checksum awal, penggabungan duplikat,
dan lokasi backup pemulihan di folder sementara di luar repository. Backup
bersifat lokal; simpan terpisah jika diperlukan untuk jangka panjang.

Penempatan skill lokal mengikuti
[dokumentasi OpenAI](https://learn.chatgpt.com/docs/build-skills);
entrypoint rules mengikuti
[dokumentasi Rules](https://learn.chatgpt.com/docs/agent-configuration/rules).
Mulai sesi Codex baru setelah migrasi untuk memuat ulang konfigurasi MCP dan
daftar skill dari path lokal.

Hook pembaca rules disinkronkan ke `.codex/hooks.json`. Aktivasi, cakupan,
dan pemeriksaannya dijelaskan di [hooks/README.md](hooks/README.md).
