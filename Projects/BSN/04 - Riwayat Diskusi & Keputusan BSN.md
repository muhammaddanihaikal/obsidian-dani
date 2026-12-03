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

### D. Verifikasi Fitur Developer Internal (`2026-12-03`)
* **Hasil Uji di Sandbox (`terasrumah-sandbox.zegen.app`)**:
  1. **Buat Developer di Internal**: Sudah bisa membuat developer baru melalui form **Create Developer** di **List Developer** (langsung aktif tanpa approval, pilihan segmen sudah bisa memilih **Subsidi** dan **Non Subsidi** sekaligus, dan langsung tampil di **List Developer**, **Dashboard Developer**, serta katalog **External**).
  2. **Tambah Proyek**: Modal tambah proyek pada halaman **Detail Mitra Developer** sudah berfungsi (`1 Proyek`: **Griya Nusantara Residence**, kode `PROP-GNJ-01`, luas **12.5 Ha**).
  3. **Tambah Cluster**: Sudah bisa menambah klaster pada proyek (`2 Klaster`: **Cluster Merpati** `CLS-GNJ-01` dan **Cluster Cendana** `CLS-GNJ-02`).
  4. **Tambah Tipe**: Sudah bisa menambah tipe unit pada masing-masing klaster (`2 Tipe`: **Tipe 36/72** `TIPE_36_72_GNJ` di **Cluster Merpati** dan **Tipe 45/90** `TIPE_45_90_GNJ` di **Cluster Cendana**).
* **Data Uji yang Tersimpan & Terverifikasi**:
  * **PT Griya Nusantara Jaya** (`GNJ`, Kabupaten Bogor, status aktif) → tercatat **0 Unit**, **1 Properti • 2 Klaster** di **List Developer** dan **1 Proyek • 2 Klaster Aktif** di **Dashboard Developer**.
* **Catatan Kecil & Batasan Tersisa**:
  * Dropdown **Kantor Cabang Pengampu** pada form tambah developer hanya menampilkan **Menara BTN** (dilaporkan ke Huly sebagai `BSN_I-205`).
  * Pilihan **Kota / Kabupaten** saat **Tambah Proyek** tidak ikut tersimpan sehingga lokasi proyek hanya tampil **Jawa Barat**.
  * Klik **Tambah Tipe** langsung dari baris klaster belum otomatis mengisi pilihan **Klaster** di modal (harus dipilih manual dari dropdown).
  * Form **Ubah Mitra Developer** belum menyediakan kolom edit **PIC Utama** (detail **PT Griya Nusantara Jaya** masih menampilkan `[AUTO-QA] PIC Internal`).

### E. Verifikasi Pendaftaran Developer External & Approval Internal (`2026-12-03`)
* **Hasil Uji di Sandbox (`terasrumah-sandbox.zegen.app`)**:
  1. **Daftar Developer via External**: Sudah bisa mendaftar sebagai developer melalui portal eksternal (**List Developer** → **Daftar sebagai Developer**) menggunakan akun Google (`muhammaddanihaikal.dev@gmail.com`).
  2. **Reject Pendaftaran Developer di Internal**: Sudah bisa menolak pengajuan di menu **Developer** → **Approval Developer** (`DEV-REG-2026-000010` — **[AUTO-QA] PT Dani Dev 202612031144**), dan status di profil nasabah (tab **Ditolak** pada menu **Pengajuan Developer**) langsung terbarui beserta alasan penolakannya.
  3. **Approve Pendaftaran Developer di Internal**: Sudah bisa menyetujui pengajuan di menu **Developer** → **Approval Developer** (`DEV-REG-2026-000011` — **[AUTO-QA] Dani Dev Approve 202612031148**), muncul notifikasi `"Pengajuan developer berhasil disetujui"` dan status berubah menjadi **Disetujui** (**Rekanan Aktif**, `CIF: 1234`, `Dev: DEV-BSN-1234`).
  4. **Sinkronisasi Riwayat Profil Nasabah (Uji Ulang `dainnaxjakarta94@gmail.com`)**: Sudah terverifikasi penuh untuk **Reject** (`DEV-REG-2026-000012` → tab **Ditolak (1)** beserta alasan penolakan asli) dan **Approve** (`DEV-REG-2026-000013` → tab **Disetujui (1)** dengan kode `DEV-BSN-0347`), serta seluruh tab filter di **Pengajuan Developer** menyaring kartu dengan benar.
* **Data Uji yang Tersimpan & Terverifikasi**:
  * **[AUTO-QA] PT Dani Dev 202612031144** (`DEV-REG-2026-000010`) → status **Ditolak**.
  * **[AUTO-QA] Dani Dev Approve 202612031148** (`DEV-REG-2026-000011`, `NIB: 2026120311482`, `NPWP: 9920261203114802`) → status **Disetujui** (`CIF: 1234`, `Dev: DEV-BSN-1234`, akun `muhammaddanihaikal.dev@gmail.com` naik ke **Verified Developer**).
  * **[AUTO-QA] Dani Dev Reject 202612031344** (`DEV-REG-2026-000012`, `NIB: 2026120313441`) → status **Ditolak** (`[AUTO-QA] Alasan penolakan uji history 202612031345`).
  * **[AUTO-QA] Dani Dev Approve 202612031347** (`DEV-REG-2026-000013`, `NIB: 2026120313472`) → status **Disetujui** (`CIF: 99120347`, `Dev: DEV-BSN-0347`).
* **Catatan Kecil & Yang Belum Dicek**:
  * Tabel **Approval Developer** internal masih menulis `"Registrasi Dibatalkan"` dan modal **Alasan Penolakan** menampilkan `"Registrasi Ditolak"` (berbeda dari teks alasan penolakan lengkap di profil nasabah).
  * Pilihan multi-segmen (**Subsidi** & **Non Subsidi**) hanya terbaca **Subsidi** di tabel **Approval Developer**, sedangkan di halaman detail sempat tampil kode mentah `01jptsub0000000000 & 01jptnon0000000000`; di **List Developer** internal, `DEV-BSN-0347` tampil **Segmen belum diisi**.
  * Kolom **TGL PENGAJUAN** masih menampilkan `Approved by -` pada data baru yang sudah **Disetujui**, tombol **Generate CIF** memunculkan **3** proyek bawaan (**Grand Harmoni Cibubur**, **Graha Harmoni Residence**, **Harmoni Commercial Park**), dan baris **Menunggu Approval** belum memiliki tombol **Lihat Detail**.
  * Pada `DEV-REG-2026-000013` yang memakai email `@example.com` di form, akun `dainnaxjakarta94@gmail.com` tetap berstatus **Investor Terverifikasi** (belum otomatis berpindah ke **Portal Developer** seperti akun pertama yang memakai email Google-nya sendiri).

### F. Verifikasi Alur Aset Baru Internal, Approval & Pengurangan Stok (`2026-12-03`)
* **Hasil Uji di Sandbox (`terasrumah-sandbox.zegen.app`)**:
  1. **Buat & Edit Aset Baru (6 Langkah)**: Sudah bisa membuat aset baru pada **PT Griya Nusantara Jaya** melalui **Simpan sebagai Draft → Edit → Ajukan** (`BSNS-10004`, **Cluster Cendana**, **Tipe 45/90**, stok **10 → 12**, akurasi **100%**) maupun **Ajukan Langsung** (`BSNS-10005`, **Cluster Merpati**, **Tipe 36/72**, stok **8**). Validasi stok `0`, harga coret di bawah harga riil, serta syarat minimal **4** foto + **1** **Denah / Site Plan** sudah berjalan.
  2. **Reject, Revisi & Ajukan Ulang**: Sudah bisa menolak `BSNS-10005` di **Approval Aset Baru** (status berubah ke **Butuh Revisi**, sakelar **Publish** terkunci, tidak bocor ke **External**, dan alasan penolakan tampil di **Riwayat Aktivitas Aset**), lalu mengedit berkas **SHM** dan mengajukan ulang hingga kembali **Menunggu Verifikasi**.
  3. **Approve, Publish & Unpublish**: Sudah bisa menyetujui `BSNS-10004` di **Approval Aset Baru** (status **Terverifikasi**, masuk tab **Disetujui** dan **Stok**), menayangkan ke katalog **External** lewat sakelar **Publikasikan** (terhitung `1` di filter **PT Griya Nusantara Jaya**), lalu menurunkan kembali via **Hentikan Tayang** (**Unpublish**).
  4. **Pengurangan Unit Terjual**: Pengajuan **-1 Unit** (`Cendana-01`, **Cash Keras**, PDF bukti) pada `BSNS-10004` menahan stok tetap **12** selama menunggu, pratinjau PDF terbuka di **Approval Pengurangan Unit**, dan setelah klik **Setujui** stok terpotong **12 → 11** (**1 Terjual**) serta tercatat di **Histori Mutasi**.
  5. **Filter & Reset**: Filter **Developer** (**PT Griya Nusantara Jaya**), dropdown **Klaster**, tab **Disetujui** di **Approval Aset Baru**, dan tombol **Reset** berfungsi dengan baik.
* **Data Uji yang Tersimpan & Terverifikasi**:
  * **`BSNS-10004`** (**PT Griya Nusantara Jaya** — **Cluster Cendana** — **Tipe 45/90**) → status **Terverifikasi · Belum Publish**, stok **11 Unit** (**1 Terjual**).
  * **`BSNS-10005`** (**PT Griya Nusantara Jaya** — **Cluster Merpati** — **Tipe 36/72**) → status **Menunggu Verifikasi · Belum Publish**, stok **8 Unit**.
* **Temuan Bug & Catatan yang Perlu Ditindaklanjuti**:
  * **Regresi/Baru — Spesifikasi Unit di Approval Aset Baru tampil `LT - / LB -`**: Pada `BSNS-10004` dan `BSNS-10005` yang baru dibuat, kolom **Spesifikasi Unit** kembali menampilkan `LT - / LB -` (sebelumnya `BSN_I-171` berstatus Done).
  * **Baru — Pilihan Tipe Aset terbatas & Kartu Info Developer kosong**: Dropdown **Tipe Aset** di form input hanya menampilkan **RUMAH** dan **RUKO** (belum ada **Apartemen**), dan kartu **PT Griya Nusantara Jaya** di form tertulis `Wilayah: - • Segmen: -`.
  * **Baru — Label Segmen `true`/`false` di Aset Baru**: Beberapa data lama (`JPMS-10013`, `BSNS-10001`, dll.) menampilkan boolean `false`/`true` alih-alih **Subsidi** / **Non Subsidi**.
  * **Isu Lama Masih Terbuka**: **Simpan sebagai Draft** masih lolos saat stok `0` (`BSN_I-172`), input **Persentase DP (%)** masih menerima `35`, **Sorting** tabel Aset Baru & Approval Aset Baru masih tidak mengurutkan (`BSN_I-170`), harga coret belum tampil di kartu **External** `BSNS-10004`, dan **External** masih menayangkan `JKHS-10004` (**Butuh Revisi**) serta `JKHS-10001` (`HULY-109`).

### G. Verifikasi Dashboard Aset Baru Internal (`2026-12-03`)
* **Fitur yang Sudah Bisa (Lulus Uji Baca-Saja)**:
  1. **Sync & Update Waktu**: Tombol **Sync** berhasil memuat ulang data dashboard dan memperbarui jam pada **Status Terakhir**.
  2. **Perbesar Peta & Informasi Provinsi**: Tombol **Perbesar Peta** membuka dan menutup tampilan peta besar Indonesia; marker wilayah (**JAWA BARAT** dan **DKI JAKARTA**), peringkat provinsi, serta info provinsi booked tertinggi tampil.
  3. **Filter Global (Provinsi, Kantor & Periode)**: Pilihan **Provinsi**, pencarian **Kantor** (**Menara BTN**, **KCS Jakarta Harmoni**, **KCS Makassar**, **KCS Bandung**), dan **Periode** tanggal kosong berhasil menyaring kartu atas, staging tiket, tipe properti, serta tabel bawah (termasuk tampilan kosong saat tidak ada data).
  4. **Kartu Staging Tiket & Navigasi**: Jumlah masing-masing kartu (**Melengkapi Berkas** `2`, **Proses** `1`, **Booked** `5`, **Cancel** `1`) sudah cocok dengan total **9** tiket di **Ticket Aset Baru**, dan tombol **Lihat Tiket** berhasil membuka halaman **Ticket Aset Baru**.
  5. **Grafik Portofolio & Tipe Properti**: Tombol ganti periode **MTD (Bulan Ini)**, **Q4 2026**, dan **YTD 2026** berhasil mengganti batang grafik; ringkasan **Distribusi Tipe Properti Aset** (**38 Total Unit**: Rumah `30`, Proyek Perumahan `3`, Apartemen `4`, Gedung Kantor `1`) cocok dengan total unit terdaftar di menu **Aset Baru**.
* **Temuan Bug High & Critical (Menunggu ACC ke Huly)**:
  * **[Critical] Total Pipeline Aktif salah hitung**: Tertulis `7 Tiket • Rp 14,67 M`, padahal jumlah kartu tahap aktif (`2 + 1 + 5`) adalah `8 Tiket • Rp 14,79 M` (ikut dikurangi `1` tiket **Cancel**).
  * **[Critical] Kolom tabel Entitas Developer dobel & tergeser**: Ada `8` kolom tahap ganda; angka developer masuk ke `4` kolom kanan, sedangkan **Total Rekonsiliasi** mengisi `4` kolom kiri dan tampil `-` di kanan.
  * **[High] Card "4 Mitra Pengembang PKS Aktif" tidak sinkron**: Panel sebelah tertulis `5 Developer` (`3` Jabar + `2` DKI), sementara di **List Developer** ada `23` mitra aktif dengan `0` nomor PKS.
  * **[High] Card "Total Plafond Aset Terdaftar" salah sumber nilai**: Tertulis `Rp 14,9 M` (total nominal `9` tiket), bukan nilai total aset terdaftar `Rp 28,4 Miliar` (`38` unit).
  * **[High] Akumulasi grafik portofolio selalu `Rp 0,00 Miliar`**: Nilai **Akumulasi s.d. 3 Des 2026** tidak bertambah di mode **MTD**, **Q4 2026**, maupun **YTD 2026**.
* **Catatan Kecil & Belum Dicek**:
  * Tombol **Reset** menyisakan teks provinsi lama di kotak filter saat dibuka ulang; filter **Periode** global tidak memengaruhi grafik portofolio; **Lihat Tiket** belum otomatis memfilter status; pin **DKI JAKARTA** menimpa sebagian pin **JAWA BARAT**; unit **Distribusi Tipe Properti** ikut menghitung aset draf/menunggu verifikasi.
  * Belum dicek: hak akses peran selain **Superadmin** (**Helpdesk** / **FSO**) serta **pagination** tabel multi-halaman (saat ini baru `4` developer / `1` halaman).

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
