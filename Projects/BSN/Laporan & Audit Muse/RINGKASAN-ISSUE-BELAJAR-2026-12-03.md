# Ringkasan List Issue untuk Dipelajari (3–4 Des 2026)

Catatan ringkas seluruh temuan dari **Test Pengurangan Unit**, **Dashboard Aset Baru**, **Leads Aset Baru**, dan **Tiket Aset Baru** (+ sinkronisasi External Nasabah).

---

## 1. Test Pengurangan Unit & Sinkronisasi Stok

### 1) `🐞 [BUG] | Aksi Tolak Pengurangan Unit Gagal Simpan dan Info Sisa Stok Berubah`
* **Status:** Draf siap (`Approval Aset Baru / 05`) — Pending Huly *(server 404)*
* **Penjelasan:** Menolak permohonan pengurangan unit selalu gagal karena sistem menolak pesan alasannya (`HTTP 400`), dan angka sisa stok di riwayat lama ikut berubah mengikuti stok terbaru.
* **SS:** `Bug Report/Internal/Stock Management/Approval Aset Baru/05 - Aksi Tolak Pengurangan Unit Gagal Simpan dan Info Sisa Stok Berubah/evidence_01_tolak_pengurangan_redbox.png`
![[evidence_01_tolak_pengurangan_redbox.png]]

### 2) `🐞 [BUG] | Stok Tabel Daftar Aset Tidak Berkurang setelah Tiket Booked dan Proyeksi Salah`
* **Status:** Draf siap (`Aset Baru / 14`) — Pending Huly *(server 404)*
* **Penjelasan:** Setelah tiket nasabah **Booked**, stok di detail mutasi berkurang, tetapi angka stok di tabel daftar aset & card atas tetap sama; angka **Proyeksi Sisa Stok** juga tidak berkurang.
* **SS:** `Bug Report/Internal/Stock Management/Aset Baru/14 - Stok Tabel Daftar Aset Tidak Berkurang setelah Tiket Booked dan Proyeksi Salah/`
![[evidence_01_tabel_stok_tetap_redbox.png]]
![[evidence_02_proyeksi_stok_salah_redbox.png]]

### 3) `🐞 [BUG] | Status Publish Tetap Aktif dan Aset Tidak Masuk Sold Out saat Stok Nol`
* **Status:** Draf siap (`Aset Baru / 15`) — Pending Huly *(server 404)*
* **Penjelasan:** Saat seluruh unit habis (**0 Stok**), status **Publish** tetap menyala aktif dan aset tidak muncul di menu **Sold out Aset**.
* **SS:** `Bug Report/Internal/Stock Management/Aset Baru/15 - Status Publish Tetap Aktif dan Aset Tidak Masuk Sold Out saat Stok Nol/`
![[evidence_01_publish_aktif_stok_nol_redbox.png]]
![[evidence_02_sold_out_aset_kosong_redbox.png]]

### 4) `🐞 [BUG] | Stok Unit Detail Aset Tampil Strip dan Ready Stock Muncul saat Stok Nol`
* **Status:** Draf siap (`External Detail Aset / 04`) — Pending Huly *(server 404)*
* **Penjelasan:** Kolom **Stok Unit** di Detail Aset publik selalu tampil `-`, dan unit berstok **0** tetap tampil **READY STOCK** tanpa badge habis dengan tombol peminatan masih aktif.
* **SS:** `Bug Report/External/Aset Baru/Detail Aset/04 - Stok Unit Detail Aset Tampil Strip dan Ready Stock Muncul saat Stok Nol/`
![[evidence_01_detail_stok_strip_redbox.png]]
![[evidence_02_detail_ready_stock_stok_nol_redbox.png]]
![[evidence_03_katalog_tanpa_badge_habis_redbox.png]]

### 5) `🐞 [BUG] | Form Pengurangan Aktif di Draf, Tab Publish Keliru, dan Leads Kosong`
* **Status:** Draf siap (`Developer List Aset Saya / 02`) — Pending Huly *(server 404)*
* **Penjelasan:** Di Portal Developer, tombol pengurangan unit aktif pada aset **Draft**, tab **Publish** menampilkan aset belum tayang, dan tombol Dashboard tertulis **Lihat 0 Leads** padahal ada 3 leads.
* **SS:** `Bug Report/Developer/Aset Saya/List Aset Saya/02 - Form Pengurangan Aktif di Draf, Tab Publish Keliru, dan Leads Kosong/`
![[evidence_01_draft_pengurangan_aktif_redbox.png]]
![[evidence_02_tab_publish_belum_tayang_redbox.png]]
![[evidence_03_dashboard_leads_nol_redbox.png]]

> **Catatan belum didraf (butuh ambil SS ulang yang lebih ke bawah):** Di Detail Aset Portal Developer (`JPMS-10013`), bagian **Histori Mutasi & Rekonsiliasi** masih kosong dan tombol **Lihat Riwayat Mutasi** nonaktif meski pengurangan stok sudah disetujui Internal.

---

## 2. Dashboard Aset Baru

### 1) `🐞 [BUG] | Total Pipeline Aktif Tidak Sesuai Jumlah Tiket di Card Tahapan`
* **Status:** Sudah di Huly — **BSN_I-220**
* **Penjelasan:** Card **Total Pipeline Aktif** tertulis **7 Tiket**, padahal jumlah 3 tahapan aktif di bawahnya (**Melengkapi Berkas**, **Proses**, **Booked**) ada **8 Tiket** karena ikut dikurangi 1 tiket **Cancel**.
* **SS:** `Bug Report/Internal/Dashboard/Dashboard Aset Baru/01 - Total Pipeline Aktif Tidak Sesuai Jumlah Tiket di Card Tahapan/evidence_01_total_pipeline_aktif_redbox.png`
![[evidence_01_total_pipeline_aktif_redbox.png]]

### 2) `🐞 [BUG] | Kolom Tabel Entitas Developer Ganda dan Tidak Sejajar dengan Total Rekonsiliasi`
* **Status:** Sudah di Huly — **BSN_I-221**
* **Penjelasan:** Kolom tahapan di tabel ringkasan developer muncul dobel jadi 8 kolom sehingga angka tiap developer bergeser ke kanan, tidak lurus dengan baris **Total Rekonsiliasi**.
* **SS:** `Bug Report/Internal/Dashboard/Dashboard Aset Baru/02 - Kolom Tabel Entitas Developer Ganda dan Tidak Sejajar dengan Total Rekonsiliasi/evidence_01_tabel_entitas_developer_redbox.png`
![[evidence_01_tabel_entitas_developer_redbox.png]]

### 3) `🐞 [BUG] | Card Mitra Pengembang PKS Aktif Tidak Sesuai Peringkat Provinsi dan List Developer`
* **Status:** Sudah di Huly — **BSN_I-222**
* **Penjelasan:** Card atas menulis **4 Mitra Pengembang PKS Aktif**, berbeda dengan panel provinsi di sampingnya (**5 Developer**) dan menu **List Developer** (23 aktif, belum punya PKS).
* **SS:** `Bug Report/Internal/Dashboard/Dashboard Aset Baru/03 - Card Mitra Pengembang PKS Aktif Tidak Sesuai Peringkat Provinsi dan List Developer/evidence_01_card_mitra_pks_redbox.png`
![[evidence_01_card_mitra_pks_redbox.png]]

### 4) `🐞 [BUG] | Card Total Plafond Aset Terdaftar Menampilkan Nilai Tiket Bukan Total Nilai Aset`
* **Status:** Sudah di Huly — **BSN_I-223**
* **Penjelasan:** Card kanan atas menampilkan **Rp 14,9 M** (nominal 9 tiket), bukan total nilai seluruh 38 aset terdaftar yang seharusnya **Rp 28,4 Miliar**.
* **SS:** `Bug Report/Internal/Dashboard/Dashboard Aset Baru/04 - Card Total Plafond Aset Terdaftar Menampilkan Nilai Tiket Bukan Total Nilai Aset/evidence_01_card_total_plafond_redbox.png`
![[evidence_01_card_total_plafond_redbox.png]]

### 5) `🐞 [BUG] | Nilai Akumulasi Grafik Penyebaran Nominal Portofolio Selalu Nol`
* **Status:** Sudah di Huly — **BSN_I-224**
* **Penjelasan:** Grafik batang portofolio sudah menampilkan nilai miliaran rupiah, tetapi ringkasan **Akumulasi** di pojok kanan bawah selalu tampil **Rp 0,00 Miliar**.
* **SS:** `Bug Report/Internal/Dashboard/Dashboard Aset Baru/05 - Nilai Akumulasi Grafik Penyebaran Nominal Portofolio Selalu Nol/evidence_01_akumulasi_portofolio_nol_redbox.png`
![[evidence_01_akumulasi_portofolio_nol_redbox.png]]

---

## 3. Leads Aset Baru

### 1) `🐞 [BUG] | Opsi Batal atau Tidak Memenuhi di Tindak Lanjut Tetap Membentuk Tiket Baru`
* **Status:** Draf baru siap (`Leads Aset Baru / 04`) — Pending Huly *(server 404)*
* **Penjelasan:** Saat Lead ditindaklanjuti memilih opsi **Batal / Tidak Memenuhi** lalu disimpan, Lead malah naik ke **Terverifikasi BSN** (`Terverifikasi` bertambah) dan otomatis bikin Tiket baru.
* **SS:** `Bug Report/Internal/Stock Management/Leads Aset Baru/04 - Opsi Batal atau Tidak Memenuhi Tetap Naik ke Terverifikasi dan Membentuk Tiket/evidence_01_leads_batal_jadi_terverifikasi_redbox.png`
![[evidence_01_leads_batal_jadi_terverifikasi_redbox.png]]

### 2) `🐞 [BUG] | Input Peminat Checkout Menimpa Data Lama dan Ubah PIC Gagal Tersimpan`
* **Status:** Draf baru siap (`Leads Aset Baru / 05`) — Pending Huly *(server 404)*
* **Penjelasan:** Mengisi nama peminat baru saat pengajuan di akun yang sama otomatis menimpa semua riwayat nama Lead lama; ganti PIC ke **Terasrumah Admin** kembali ke **User BSN** setelah muat ulang; pagination filter tampil **Menampilkan 10 dari 2 total leads**.
* **SS:** `Bug Report/Internal/Stock Management/Leads Aset Baru/05 - Input Peminat Checkout Menimpa Data Lama dan Ubah PIC Gagal Tersimpan/`
![[evidence_01_leads_overwrite_drawer_redbox.png]]
![[evidence_02_leads_pagination_filter_redbox.png]]

### 3) `🐞 [BUG] | Simulasi DP dan Angsuran pada Drawer Leads Tidak Sesuai Harga Aset` *(Issue Lama Retest)*
* **Status:** Masih gagal (**BSN_I-185**)
* **Penjelasan:** Untuk unit **Rp750 juta**, drawer Leads tetap memakai angka contoh statis **DP Rp85.000.000** dan angsuran **Rp6.380.000/bulan** (terlihat juga pada kotak 3 di `evidence_01_leads_overwrite_drawer_redbox.png`).

### 4) `🐞 [BUG] | Sorting pada Tabel Leads Hanya Berfungsi di 2 Kolom` *(Issue Lama Retest)*
* **Status:** Masih gagal (`Leads Aset Baru / 03` — Open di tracker)
* **Penjelasan:** Hanya kolom **ID Pesanan** dan **Kode Asset** yang bisa mengurutkan data; kolom **NO**, **Peminat**, **Waktu Peminatan**, dan **Status Lead** belum punya fungsi sortir (terlihat pada kotak 2 di `evidence_02_leads_pagination_filter_redbox.png`).

---

## 4. Tiket Aset Baru & Daftar Peminatan External

### 1) `🐞 [BUG] | Judul Transaksi Memakai AUTO-QA, Nama Pemohon Beda, dan Checklist Berkas Tanpa Aksi`
* **Status:** Draf baru siap (`Tiket Aset Baru / 04`) — Pending Huly *(server 404)*
* **Penjelasan:** Judul tiket dari pengajuan nasabah memakai teks **[AUTO-QA] Test Peminatan**, nama **Data Pemohon** ikut bocor dari draf checkout lain, **Checklist Berkas Awal** cuma 1 file **Pending** tanpa tombol verifikasi, dan **PIC Tiket** tampil **`-`**.
* **SS:** `Bug Report/Internal/Stock Management/Tiket Aset Baru/04 - Judul Transaksi Memakai AUTO-QA, Nama Pemohon Beda, dan Checklist Berkas Tanpa Aksi/evidence_01_tiket_nama_checklist_redbox.png`
![[evidence_01_tiket_nama_checklist_redbox.png]]

### 2) `🐞 [BUG] | Perpindahan Card Board Kembali Setelah Reload dan Hitungan Persentase VoA Salah`
* **Status:** Draf baru siap (`Tiket Aset Baru / 05`) — Pending Huly *(server 404)*
* **Penjelasan:** Persentase **Nilai Tiket VoA** tampil **-17,08%** untuk **1,80M vs 8,74M** (harusnya **-79,41%**), tombol bikin tiket berlabel **+ Create Leads**, avatar PIC di card **Board** rusak (*broken image*), dan hasil geser kartu di Board kembali ke kolom asal setelah dimuat ulang.
* **SS:** `Bug Report/Internal/Stock Management/Tiket Aset Baru/05 - Perpindahan Card Board Kembali Setelah Reload dan Hitungan Persentase VoA Salah/evidence_01_tiket_board_voa_create_leads_redbox.png`
![[evidence_01_tiket_board_voa_create_leads_redbox.png]]

### 3) `🐞 [BUG] | Status Card Nasabah Menggabungkan Empat Tahap dan Samakan Ditolak Jadi Cancel`
* **Status:** Draf baru siap (`Daftar Peminatan / 02`) — Pending Huly *(server 404)*
* **Penjelasan:** Portal nasabah menggabungkan 4 tahap tengah jadi **Diproses**, menyamakan tiket **Ditolak** & **Batal** menjadi **Cancel (Refund 100% Selesai)** dengan alasan contoh **KOL > 2** & plafon **750jt**, serta tetap menulis **SP3K Belum Diterbitkan** meski status tiket sudah **Booked**.
* **SS:** `Bug Report/External/User Profile/Daftar Peminatan/02 - Status Card Nasabah Menggabungkan Empat Tahap dan Samakan Ditolak Jadi Cancel/`
![[evidence_01_external_list_filter_cancel_redbox.png]]
![[evidence_02_external_booked_sp3k_belum_redbox.png]]
![[evidence_03_external_ditolak_alasan_palsu_redbox.png]]

### 4) `🐞 [BUG] | Counter Filter Status Selalu Nol dan Nominal DP Card Salah` *(Issue Lama Retest)*
* **Status:** Masih gagal (**HULY-151**)
* **Penjelasan:** Kelima tombol filter status di **Daftar Peminatan Aset** masih tampil **(0)** dan **DP Minimal** card masih terhitung 5% (**Rp 37,5 juta**), bukan 10% (`Rp 75 juta`).
* **SS:** `Bug Report/External/User Profile/Daftar Peminatan/01 - Counter Filter Status Nol, DP Kartu Salah, dan Tahap Lead Tampilkan Akad serta Data Mock/`
![[evidence_01_daftar_peminatan_list_redbox.png]]
![[evidence_02_daftar_peminatan_detail_redbox.png]]

### 5) `🐞 [BUG] | Kolom Nomor Tiket Menampilkan ID Lead dan VOA Rp0` *(Issue Lama Retest)*
* **Status:** Perbaikan parsial (`Tiket Aset Baru / 03` — Open di tracker)
* **Penjelasan:** Kartu **Nilai Tiket VoA** sudah tidak `Rp0` (kini berubah mengikuti nilai **Booked**), namun kolom **Nomor Tiket** di tabel masih menampilkan ID Lead (`ENT-...`). *(Terkait VoA -17,08% dilanjutkan di **Tiket Aset Baru / 05**).*
