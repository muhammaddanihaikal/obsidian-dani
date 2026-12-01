---
tags:
  - BSN
  - History
  - Decisions
  - AI-Context
date: 2026-12-01
project: BSN Lelang & Aset Baru
---

# 🗂️ 04 - Riwayat Diskusi & Keputusan BSN

> Ringkasan konteks diskusi, keputusan UI/UX, dan jejak riwayat pengerjaan project BSN agar AI / Open Bot langsung nyambung tanpa perlu mengulang penjelasan dari awal.

---

## 1. Keputusan & Diskusi Terbaru (Sesi Chat)

### A. Klarifikasi Alur Pengajuan Nasabah Aset Baru (`2026-11-20`)
* **Pertanyaan**: Setelah nasabah mengajukan peminatan Aset Baru, data masuk ke menu Internal mana (Leads atau Ticket)?
* **Keputusan / Fakta Alur**:
  1. Masuk ke **`Customer Management` → `Leads Aset Baru`** terlebih dahulu (bukan langsung ke Ticket).
  2. Baru setelah status Leads diproses ke **`Processing`**, sistem otomatis men-generate tiket di **`Customer Management` → `Ticket Aset Baru`**.
  3. Saat closing / berhasil beli, nasabah masuk ke **`Stock Management` → `Investor`**.

### B. Usulan Perbaikan Filter Katalog Aset Baru Eksternal (`2026-11-20`)
* **Masalah**:
  * Filter **Jenis Properti** hanya menampilkan tipe yang sudah ada unitnya (`Apartemen`, `Rumah`), padahal seharusnya menampilkan semua tipe dari master Internal (termasuk yang stoknya `0`).
  * Filter **Developer Rekanan** daftarnya kepanjangan ke bawah dan developer yang punya unit (`4`) malah tenggelam di urutan paling bawah.
* **Solusi Final yang Disepakati**:
  * **Jenis Properti**:
    * Tampilkan **semua jenis** sesuai master Internal.
    * Urutkan yang punya stok (> 0) di atas, yang kosong (`0`) di bawah (warna pudar).
    * Default tampil **5 teratas** (tanpa kotak pencarian, tanpa scroll).
    * Tambah tombol **"Lihat semua"** → membuka daftar lengkap dalam **kotak scroll (muat 6–7 baris)**, tombol berubah menjadi **"Lebih sedikit"**.
  * **Developer Rekanan**:
    * Tetap pakai kotak pencarian **"Cari developer"**.
    * Urutkan developer yang punya unit (> 0) di **paling atas**, yang kosong (`-`) di bawah.
    * Batasi tinggi daftar langsung dalam **kotak scroll (muat 5–6 baris)** tanpa tombol *"Lihat semua"*.

### C. Setup Open Bot & Standar Obsidian (`2026-11-30` – `2026-12-01`)
* Disusun **Single Source of Truth** di `[[00 - Master Knowledge Base BSN (AI & QA Guide)]]` mencakup FSD, alur bisnis, Bug Report Huly, SIT Excel, Automation Playwright, kebiasaan kerja Dani, metode eksplorasi Muse, serta referensi folder `skill\`.

---

## 2. Arsip Riwayat Kerja & Audit Sebelumnya di Obsidian

Untuk melihat riwayat temuan, audit, dan progress detail per modul, cek dokumen berikut:
* **Hasil Eksplorasi & Audit QA (Muse)**: folder `Projects\BSN\Laporan & Audit Muse\`
  * `Aset Baru & Approval\`
  * `Draft Bug Report\`
  * `External Aset Baru\`
  * `External Profil\`
  * `Leads & Tiket\` (termasuk `ringkasan-issue-leads-tiket-2026-11-25.md`)
  * `Pemahaman Project\`
  * `Retest\`
  * `Simulasi KPR\`
* **Progress Automation Harian**: [[Automation BSN - Progress & Notes]] (log perubahan commit dari Phase 0a s.d. Phase 3).
* **Master Tracker Bug**: [[Regression Test - BSN Fase 1]] (80 temuan bug, status Huly & retest).
