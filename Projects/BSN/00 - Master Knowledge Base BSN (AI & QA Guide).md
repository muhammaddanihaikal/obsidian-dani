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
| **Bug Report** | `Regression Test - BSN Fase 1.md` & folder `Bug Report\` | `Bug Report\` & `tampungan ss.an\` |
| **SIT** | `SIT BSN - Format & Standar Penulisan Test Case.md` | `SIT\Script Test BSN .xlsx` & `SIT\screenshot\` |
| **Automation** | `Automation BSN - Progress & Notes.md` | `Automation Test\` (`AGENTS.md`, `CHEATSHEET.md`, `pages\`, `tests\`) |

---

## 7. Kebiasaan Kerja & Preferensi Dani (Cara AI Berinteraksi)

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

