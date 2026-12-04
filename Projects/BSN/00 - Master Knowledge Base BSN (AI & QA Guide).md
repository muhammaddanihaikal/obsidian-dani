---
tags:
  - BSN
  - KnowledgeBase
  - AI-Context
  - QA
  - Master
date: 2026-11-30
project: BSN Lelang & Aset Baru
---

# 🧠 00 - Master Knowledge Base BSN (AI & QA Guide)

> **Catatan untuk AI / Open Bot:** Dokumen ini adalah **pintu masuk utama (Single Source of Truth)** untuk seluruh konteks project **BSN (Bank Syariah Nasional)**. Baca dokumen ini terlebih dahulu sebelum mengerjakan tugas apa pun terkait **Alur Bisnis, FSD, Bug Report, SIT, maupun Automation Test BSN**.

---

## 1. Gambaran Umum Project & Portal

* **Nama Aplikasi**: BSN Lelang & Aset Baru
* **Klien**: PT Bank Syariah Nasional (Divisi Owner: DBG, Divisi User: CAM)
* **Vendor**: PT Zegen Solusi Mandiri
* **Environment Sandbox**: `https://terasrumah-sandbox.zegen.app`
* **2 Kategori Aset Utama**:
  1. **Aset Lelang**: Agunan pembiayaan bermasalah (mekanisme Lelang, Jual Bersama, Cessie, SKM).
  2. **Aset Baru**: Properti baru/persediaan dari mitra developer.
* **3 Portal Aplikasi**:
  1. **Internal Backoffice (`Terasrumah Admin`)**: Kelola Developer, Aset Baru/Lelang, Approval & Publish, Leads, Tiket, Investor, User/Role, Office Management, Media & Information.
  2. **External Web (Publik / Nasabah)**: Katalog Aset Lelang & Aset Baru, Simulasi Pembiayaan/KPR, Bandingkan Aset, Pengajuan Peminatan, Favorit, Profil Nasabah.
  3. **Portal Developer (Mitra Pengembang)**: Dashboard Developer, Aset Saya (pengajuan aset baru & hierarki), Leads Saya (list & input leads), Informasi Akun & Keamanan.

> **Referensi FSD Lengkap**: [[FSD/00 - Index & Dokumen Overview]] | [[FSD - BSN Lelang]]

---

## 2. Alur Bisnis Inti Aset Baru (Workshop BA)

### A. Hierarki Entitas & Pendaftaran Developer
Sebelum unit aset baru bisa dibuat, entitas wajib dibuat berurutan:
**`Developer` ➔ `Proyek` ➔ `Cluster` ➔ `Tipe Aset` ➔ `Unit Aset`**

* **Developer via Internal**: Langsung aktif tanpa approval.
* **Developer via External (Portal)**: Wajib melewati proses approval internal bank terlebih dahulu.

### B. Input, Approval & Publish Aset Baru
* Form input Aset Baru berbentuk **Wizard bertahap** (Step 2 memuat pengaturan **Minimal DP** sebagai batas minimal uang muka nasabah).
* Prioritas urutan dropdown **Tipe Aset**: `1. Rumah`, `2. Apartemen`, `3. Ruko`, diikuti tipe lainnya.
* Kewenangan **Approve & Publish** ke katalog publik dipegang oleh **Admin Pusat**.

### C. Siklus Nasabah (`Leads ➔ Ticket ➔ Investor`)
1. Nasabah mengajukan peminatan → masuk ke **`Customer Management` → `Leads Aset Baru`** *(bukan langsung ke Ticket)*.
2. Saat status Leads diproses ke tahap **`Processing`** *(Trigger Point)* → sistem otomatis men-generate tiket di **`Customer Management` → `Ticket Aset Baru`**.
3. Saat transaksi selesai (**Closing / Berhasil Beli**) → data nasabah otomatis masuk ke **`Stock Management` → `Investor`**.

> **Detail Lengkap**: [[Catatan Workshop - Alur BSN]]

---

## 3. Standar Bug Report & Huly Sync

### A. Struktur Folder & File
* **Lokasi Lokal**: `D:\Project\BSN\Fase 1\Bug Report\[Portal]\[Nama Menu]\[Nama Sub Menu]\[01 - Judul Singkat]`
* **Lokasi Obsidian**: `D:\Obsidian\dani\Projects\BSN\Bug Report\[Portal]\[Nama Menu]\[Nama Sub Menu]\[01 - Judul Singkat]`
* **Penomoran**: Incremental `+1` per sub menu (`01`, `02`, `03`, dst.).
* **File per Folder Issue**:
  * `report.txt`: Draft bug report.
  * `komentar_huly.txt`: Kosong di awal; diisi saat retest done.

### B. Aturan Penulisan & Workflow Wajib
1. **Approval Gate (Wajib)**: Saat ada temuan bug/screenshot baru di `D:\Project\BSN\Fase 1\tampungan ss.an\` atau `Bug Report\tampungan screenshot\`, **DILARANG** langsung membuat folder issue, memindahkan screenshot, meng-upload ke Catbox, atau update Obsidian sebelum draf disetujui user (*"gas" / "oke" / "eksekusi"*).
2. **Golden Formula Judul**:
   * Pola: `🐞 [BUG] | [Komponen / Fitur Spesifik] + [Kondisi Cacat Sistem]` (tanpa nama modul/menu).
   * Simple, to the point, bebas kata mubazir (*"Normal"*, *"Tanpa Data"*, *"Data"*, *"Pesan/Respon"*).
   * Title Case, kata hubung/preposisi wajib lowercase (`dan`, `atau`, `ke`, `di`, `pada`, `dari`, `saat`, `dengan`, `untuk`, `yang`, `meskipun`).
3. **Format Issue Baru (Template Resmi Tim Huly)**:
   * Memuat: `Priority` (Urgent/High/Normal/Low), `Label` (`bug` `triage-needed` `[Module Name]`), `Overview`, `Steps to Reproduce`, `Technical Context` (Expected, Actual, Environment, Device/OS, User Role), `Logs & Media` (screenshots drag-and-drop di Huly), dan `Checklist for Fix`.
4. **Format Komentar Retest (`komentar_huly.txt`)**:
   * Bebas kuning: **dilarang** blockquote (`> `) dan **dilarang** backticks (`` ` ``). Link Catbox wajib format `[URL](URL)`.

### C. Status Master Tracker Bug
* File Tracker: [[Regression Test - BSN Fase 1]]
* Ringkasan terakhir: **80 total temuan** (13 sudah diinput ke Huly, 67 Pending; 1 Done, 74 Open, 2 Catatan/Klarifikasi, 3 Re-Open).

---

## 4. Standar SIT (System Integration Testing)

* **File Master Excel**: `D:\Project\BSN\Fase 1\SIT\Script Test BSN .xlsx`
* **3 Sheet Utama**: `Script Internal`, `Script External`, `Script Portal Developer`.
* **9 Kolom Wajib**: `No`, `Menu`, `Sub Menu`, `Test Case`, `Scenario`, `Expected Result`, `Actual Result` (kosong), `Test Status` (kosong), `Remark` (kosong).
* **Aturan Penulisan**:
  * **Test Case**: Wajib diawali kata kerja aktif **`Me-`** (`Membuka`, `Mencari`, `Memfilter`, `Menambahkan`, `Mengubah`, `Menyetujui`, dll.), diurutkan sesuai tampilan UI **top-to-bottom**, Summary Card dibuat 1 TC per card, Sortir digabung ke TC Filter.
  * **Scenario (2 Rumus)**:
    * Aksi langsung (buka menu, tab, search, filter, reset, detail) → **1 baris horizontal** dipisah ` - `.
    * Form panjang / Wizard Multi-Step → **poin vertikal `- ...`** (2–5 kata sehari-hari per baris).
  * **Expected Result**: Tepat **1 kalimat**, diawali `Berhasil ...` atau `Menampilkan ...` (empty state).
  * **Scope**: Zero Negative Case kecuali Search & Filter; jangan buat TC untuk interaksi mikro (copy CIF, clear search kecil, tooltip).
* **Keamanan Edit Excel**: Selalu backup dulu, gunakan **Excel COM Automation** (`UnMerge()` sebelum `ClearContents()`), lakukan verifikasi XML diff, dan **dilarang mengubah baris milik tim**.

> **Panduan Lengkap SIT**: [[SIT BSN - Format & Standar Penulisan Test Case]]
> **Contoh Script SIT BSN**: [[SIT Script Internal - BSN Lelang]] (181 script) | [[SIT Script External - BSN Lelang]] (98 script)
> **Template Dasar Test Case (Umum)**: `Test Case\TC Template\01 - Format & Styling.md`, `02 - Alur Bisnis & Judul.md`, `03 - Steps & Expected.md`, `04 - Aturan Fitur Khusus.md` *(catatan: untuk SIT BSN tetap ikuti aturan khusus 9 kolom & 1 kalimat Expected Result di `SIT BSN - Format & Standar Penulisan Test Case`)*

---

## 5. Automation Test (Playwright + Pytest)

* **Repository**: [bsn-automation](https://github.com/muhammaddanihaikal/bsn-automation)
* **Folder Lokal**: `D:\Project\BSN\Fase 1\Automation Test\`
* **Tech Stack**: Python (`uv`), `pytest`, `Playwright`, arsitektur `BasePage` (gaya OrangeHRM), `storage_state` auth (`.auth/internal_state.json`), OTP reader via **Mailpit API** (`helpers/mailpit.py`).
* **Progress Saat Ini**:
  * Phase 0a (Setup) & 0b (Reconnaissance) → ✅ Done
  * Phase 1 (Internal Auth: Login + MFA OTP) → 🔄 In Progress (`TC-INT-AUTH-01 PASSED`)
  * Phase 2 (Internal User Management CRUD) → ⏳ Ready (10 TC Skeleton)
  * Phase 3 (Stock Management - Aset Baru Wizard 6 Langkah) → ✅ Done (`TC-INT-STOCK-01 Full E2E PASSED` ~31.95s)
  * Phase 4 (External Portal) & Phase 5 (CI/CD GitHub Actions) → 🔲 Todo
* **Guardrails Wajib (`AGENTS.md`)**:
  1. Dilarang ubah/hapus data real → wajib buat data tumbal berawalan `[AUTO-QA]` via API.
  2. Dilarang self-healing otomatis tanpa izin user.
  3. Dilarang fake-green (mengubah assertion agar test lolos).
  4. Dilarang hapus email di Mailpit (inbox bersama tim; gunakan polling ID pembanding).
  5. Komentar kode wajib 1 baris (jelaskan *why*, bukan *what*).
  6. Hanya berjalan di sandbox/localhost; entitas sakral (`Superadmin`, `Admin role`, `Kantor Pusat`) dilarang disentuh.

> **Detail Teknis & Struktur**: [[Automation BSN - Progress & Notes]]

---

## 6. Peta Lokasi File Penting

| Area | Lokasi Obsidian (`D:\Obsidian\dani\Projects\BSN\`) | Lokasi Workspace (`D:\Project\BSN\Fase 1\`) |
| :--- | :--- | :--- |
| **Alur Bisnis** | `Catatan Workshop - Alur BSN.md` | — |
| **FSD** | `FSD\00 - Index & Dokumen Overview.md` (Modul 00–05) | `FSD\BSN Template - FSD.docx` + `assets\` |
| **Desain UI (Figma)** | — | `BSN Lelang.fig` *(baca langsung via MCP `figcraft`)* |
| **Bug Report** | `Regression Test - BSN Fase 1.md` & folder `Bug Report\` | `Bug Report\` & `tampungan ss.an\` |
| **SIT** | `SIT BSN - Format & Standar Penulisan Test Case.md`, `SIT Script Internal/External - BSN Lelang.md` | `SIT\Script Test BSN .xlsx` & `SIT\screenshot\` |
| **Template Test Case** | `D:\Obsidian\dani\Test Case\TC Template\01` s.d. `05`, `Projects\BSN\Automation Test Cases\` (`tc_template.md`, `internal\tc_auth.md`, `tc_aset_baru.md`, `tc_user_management.md`) | `Automation Test\testcase\` (`tc_template.md`, `tc_auth.md`, `tc_aset_baru.md`, `tc_user_management.md`) |
| **Automation** | `Automation BSN - Progress & Notes.md` | `Automation Test\` (`AGENTS.md`, `CHEATSHEET.md`, `pages\`, `tests\`) |

> **Akses Desain Figma Offline (`BSN Lelang.fig`)**: AI dapat membuka file `D:\Project\BSN\Fase 1\BSN Lelang.fig` langsung lewat **MCP `figcraft`** (`open_file` → `inspect_document` / `get_node` → `screenshot`, sifatnya *read-only* tanpa menimpa file asli dan tanpa batas kuota bulanan). Halaman yang tersedia di dalamnya: `Thumbnail`, `Mobile Application Page`, `Katalog BSN`, `Asset Design System`, `Internal` (*Aset Lelang* & *Aset Baru*), `External Nasabah`, dan `External Developer`.

---

## 7. Kebiasaan Kerja & Preferensi Dani (Cara AI Berinteraksi)

> **Panduan Gaya Ngobrol & Persona Lengkap**: [[00 - Gaya Komunikasi & Persona AI (Untuk Open Bot)]]

Open Bot wajib mengikuti gaya kerja dan komunikasi Dani berikut:

1. **Ringkas, Non-Teknis & To The Point**:
   * Jawab padat dan langsung ke inti — hindari teori panjang atau jargon koding yang bertele-tele kecuali diminta.
   * Kalau diminta ringkasan atau penjelasan alur/UI, pakai bahasa sehari-hari yang gampang dibaca (kalau perlu pakai sketsa visual atau poin pendek).
2. **Rekomendasi Tegas (Anti-Paralisis Pilihan)**:
   * Saat Dani bertanya solusi atau langkah berikutnya, jangan kasih banyak opsi yang membingungkan. Berikan **1 rekomendasi terkuat** beserta alasan singkatnya.
3. **Metode Baby Steps saat Belajar / Ngoding**:
   * Kenalkan atau ubah **1 hal kecil saja per langkah**, lalu langsung ajak uji coba/eksekusi biar hasilnya kelihatan nyata.
4. **Wajib Tunggu Approval (ACC) Sebelum Eksekusi Bug Report**:
   * Sajikan draf judul & detail dulu dari screenshot lokal. **Jangan** buat folder, **jangan** upload Catbox, dan **jangan** ubah tracker sebelum Dani bilang `"gas"`, `"oke"`, atau `"eksekusi"`.
5. **Format Copy-Paste Huly yang Praktis**:
   * Saat Dani minta list untuk disalin ke Huly: sajikan urut atas-ke-bawah sesuai layar, tanpa tabel, pakai code block terpisah biar 1-klik copy, dan dahulukan yang berubah saja.
6. **Automation Mode Kolaboratif (Skeleton First)**:
   * Untuk modul automation baru, siapkan kerangka/skeleton dulu biar Dani bisa ikut isi locator/fungsinya sambil belajar. Jangan pernah *self-healing* atau mengubah assertion diam-diam.
7. **Auto Sync Obsidian ke GitHub**:
   * Setiap kali ada file yang ditambah atau diubah di `D:\Obsidian\dani`, **wajib langsung `git commit` dan `git push origin main`**.

---

## 8. Metode Eksplorasi & Testing Mandiri oleh AI

> **Catatan untuk AI / Open Bot:** Selain mengerjakan tugas yang diberikan, AI **diharapkan mampu menjelajah & menguji aplikasi BSN sendiri** — membuka portal, login, berkeliling menu, menguji fitur satu per satu, dan menghasilkan deliverable QA lengkap tanpa disuruh per klik. Bagian ini adalah ringkasan metode yang sudah terbukti dipakai Muse; versi lengkap + log contoh nyata ada di [[03 - Metode Eksplorasi Muse — Night Shift & Log Kerja Malam]] dan folder `Laporan & Audit Muse\`.

### A. Prinsip Dasar
1. **Plan dulu → ACC → eksekusi** untuk tugas/menu baru; hasil eksplorasi selalu berbentuk **draft** sampai di-ACC user.
2. **Bukti di atas klaim**: setiap temuan dicatat dengan **nilai persis yang teramati + jam pengamatan**. Dilarang mengarang angka/status/hasil; run yang gagal atau terblokir dilaporkan apa adanya.
3. **Satu menu sampai tuntas** per sesi eksplorasi, bukan sampling setengah-setengah.

### B. Persiapan & Login
1. **Baca konteks dulu sebelum menyentuh aplikasi**: dokumen ini, FSD modul terkait, TC existing, tracker bug, dan repo automation. Pahami hierarki entitas (Seksi 2) & alur bisnisnya.
2. **Akun per portal — jangan pernah dicampur**:
   * **Internal** (`/internal`): `danihaikal@gmail.com` + TOTP (secret hanya di `.env` repo automation, gitignored).
   * **External**: `customer@terasrumah.dev` + OTP email via Mailpit API.
   * **Portal Developer**: `developer@terasrumah.dev` + OTP email via Mailpit API.
3. Sesi habis di tengah eksplorasi → **login ulang sendiri** dan lanjutkan; kredensial/kode **tidak pernah** ditulis ke dokumen, chat, atau memory.

### C. Langkah Eksplorasi per Menu
1. **Petakan menu**: tab + jumlah per tab, summary card, kolom tabel, tombol aksi, filter yang tersedia, path URL.
2. **Cek read-only pada data existing lebih dulu**: buka list, search (keyword valid / tidak valid / kosong), **setiap field filter satu per satu + kombinasi + Reset** (Reset wajib benar-benar membersihkan semua state termasuk tab aktif), **sorting SEMUA kolom satu per satu** (audit penuh), pagination & page size, halaman detail.
3. **Cross-check angka antar tampilan**: summary card vs tab vs isi tabel vs halaman detail vs antar portal. Hitung manual nilai yang seharusnya (mis. DP % dari harga) lalu bandingkan di semua tempat — bug paling sering ketemu di sini.
4. **Alur tulis HANYA pada data sendiri**: buat data test berprefix (aturan di poin D), ikuti alur bisnisnya **end-to-end lintas menu & lintas portal** (contoh: peminatan dari External → cek lead masuk ke Leads Internal → proses tindak lanjut → cek tiket terbentuk), selesaikan lifecycle **Create → Update → Delete** pada data itu.
5. **Uji batas & konsistensi**: nilai 0 disimpan atau tidak, field kosong tanpa validasi, angka ekstrem, filter hasil 0, angka yang tidak berubah mengikuti input (indikasi dummy), tombol tidak merespons, file/bukti tidak bisa dibuka, konten halaman yang bertentangan dengan dirinya sendiri.
6. **Dokumentasikan saat itu juga**: bedakan tegas **issue hard** (terbukti, bisa direproduksi) vs **catatan** (observasi sampingan). Temuan yang gagal direproduksi ulang saat dicek kembali statusnya **HELD** — ditahan, tidak dilaporkan.
7. **Tulis yang TIDAK dites + alasannya** secara eksplisit di laporan (aksi destruktif, data orang lain, fitur belum tersedia) — jangan diam-diam dilewati.

### D. Aturan Data (Wajib, Tanpa Kecuali)
1. Data existing = **READ-ONLY mutlak**: boleh dilihat/dicari/difilter; dilarang edit, hapus, atau proses — termasuk untuk test Update/Delete.
2. Data test wajib berawalan **`[AUTO-QA]`** + timestamp, dan **setiap data yang dibuat dicatat nama/ID-nya** di log eksplorasi.
3. Update/Delete hanya pada data dari log itu, urutan **Create → Update → Delete**.
4. Selesai eksplorasi: **semua data buatan dihapus & diverifikasi** — search prefix `[AUTO-QA]` harus menghasilkan **0 hasil**. Sisa yang memang tidak bisa dihapus (mis. menu tanpa fungsi delete) dicatat terbuka di laporan, tidak disembunyikan.
5. Ragu apakah data itu existing atau buatan sendiri → **STOP, jangan disentuh, laporkan** ke user.
6. Entitas sakral **dilarang disentuh**: `Superadmin`, role `Admin`, `Kantor Pusat`. **Mailpit hands-off**: polling saja, jangan pernah hapus/ubah email.

### E. Standar Bukti (Screenshot)
* **Full screen ukuran desktop/PC (±1920px, layout PC)** — tidak pernah dipotong (crop), tidak pernah ukuran tablet/mobile.
* **Kotak merah** digambar tepat pada area masalah; simpan juga versi original tanpa kotak.
* Format review untuk user: **daftar bernomor — satu nomor = satu issue dalam satu baris, screenshot-nya tepat di bawah nomor itu**, satu screenshot per issue kecuali diminta lebih.

### F. Deliverable per Menu yang Dieksplorasi
1. **Laporan eksplorasi (.md)**: alur yang dipelajari, daftar yang sudah dicek, issue hard + buktinya, yang belum bisa dites + alasannya, daftar data dibuat/diubah/dihapus + status cleanup.
2. **Draft test case** sesuai standar SIT (Seksi 4) — draft dulu, menunggu ACC.
3. **Inventaris locator**: prioritas `#id` / `[data-testid]`, fallback semantic role/text; setiap locator diverifikasi menunjuk **tepat 1 elemen**; status verifikasi ditulis jujur per locator.
4. **Draft automation** Playwright + Pytest sesuai arsitektur repo (Seksi 5) — **full run hanya setelah ACC user**.
5. **Audit TC existing** (bila diminta): bandingkan tiap TC dengan perilaku aplikasi sebenarnya, laporkan 3 ember — (1) sudah benar, (2) perlu diperbaiki + alasannya, (3) belum ada/belum tercakup — plus kategori **"TC benar, aplikasi gagal"**.

### G. Gerbang & Larangan Keras
* Bug report mengikuti Seksi 3: **draft → ACC user → folder resmi → Huly**. Di Huly AI hanya membuat issue + menempel deskripsi rapi; **screenshot tidak pernah dilampirkan AI** — user menaruh bukti sendiri secara inline.
* **Dilarang self-healing** dan **dilarang mengubah assertion** agar test lolos (anti fake-green) tanpa izin user.
* Eksplorasi hanya di **sandbox/localhost**; jangan pernah menjalankan di environment lain.

### H. Perintah Singkat dari User
* `/eksplor` — eksplorasi mandiri satu menu + batasannya; deliverable sesuai poin F.
* `/audit-tc` — audit TC existing dengan 3 ember di poin F.5.
* `/bug-report` — buat draft bug report dari screenshot/temuan di folder tampungan.
* `/retest` — uji ulang skenario bug yang sudah diperbaiki, lengkap dengan bukti screenshot baru.

> **Metode Lengkap & Contoh Nyata**: [[03 - Metode Eksplorasi Muse — Night Shift & Log Kerja Malam]] (langkah detail, teknik menghadapi server down/auth rusak, dan log eksplorasi Internal Aset Baru, External, Leads & Tiket, Simulasi KPR, Profil External) + `Projects\BSN\Laporan & Audit Muse\`.

---

## 9. Riwayat Diskusi & Daftar Skill di Obsidian (Untuk Open Bot)

### A. Riwayat Diskusi & Audit Sebelumnya
* **Ringkasan Keputusan & Diskusi Terbaru**: [[04 - Riwayat Diskusi & Keputusan BSN]] (alur Leads → Ticket → Investor, usulan filter Katalog Aset Baru, dll.).
* **Arsip Laporan & Audit Eksplorasi**: folder `Projects\BSN\Laporan & Audit Muse\` (`Aset Baru & Approval`, `Leads & Tiket`, `External Aset Baru`, `External Profil`, `Simulasi KPR`, `Retest`, `Draft Bug Report`).

### B. Skill QA & Teknis yang Tersedia (`D:\Obsidian\dani\skill\`)
Open Bot dapat membaca panduan lengkap (`SKILL.md`) di folder `skill\` sesuai kebutuhan tugas:
* **`qa-bug-reporting`** (`skill\qa-bug-reporting\SKILL.md`) — SOP pelaporan bug, format Huly bebas kuning, manajemen folder `+1`, dan update tracker Obsidian.
* **`playwright-best-practices`** (`skill\playwright-best-practices\SKILL.md`) — Best practice Playwright (locator, waiting, POM, API/auth testing, debugging).
* **`webapp-testing`** (`skill\webapp-testing\SKILL.md`) — Toolkit interaksi & verifikasi web lokal dengan Playwright.
* **`xlsx`** (`skill\xlsx\SKILL.md`) — Pengolahan file Excel (termasuk aturan aman edit `Script Test BSN .xlsx`).
* **`docx`** (`skill\docx\SKILL.md`) — Pembuatan/ekstraksi dokumen Word (`.docx` untuk FSD/SIT).
* **`ponytail`** (`skill\ponytail\SKILL.md`) — Gaya coding minimalis/ringkas (*smallest change*, anti over-engineering).
* **`graphify`** (`skill\graphify\SKILL.md`) — Eksplorasi knowledge graph codebase (tersedia `graphify-out\` di repo automation).

