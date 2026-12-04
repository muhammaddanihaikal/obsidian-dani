# Laporan Eksekusi Uji Kombinasi Stok, Multi-Nasabah & Pengurangan Unit — BSN

**Tanggal Uji:** 4 Desember 2026 (`05:27–06:55 WIB`)  
**Environment:** Sandbox (`https://terasrumah-sandbox.zegen.app`)  
**Rujukan Rencana:** [[PLAN-TEST-KOMBINASI-STOK-DAN-MULTI-NASABAH-2026-12-04]]  
**Status Eksekusi:** Selesai Blok 1–4 + Cleanup selesai (`BSNS-10006`..`BSNS-10009` & `JPMS-10014` berstatus `Belum Publish`, seluruh leads/tiket QA berstatus terminal `Selesai`/`Batal`/`Ditolak`, sesi Customer & Developer sudah logout, semua tab browser ditutup)

---

## Ringkasan Hasil Per Blok Uji

| Blok | Skenario Uji | Aset & Subjek Uji | Hasil Utama & Perilaku Sistem | Status |
|---|---|---|---|---|
| **Blok 1** | Pengadaan & pengurangan saat stok `0` lintas pintu masuk | `JPMS-10014` (`0`), `BSNS-10006` (`0`), `BSNS-10008` (`0`) | External & Internal `Hot Lead -> Akad` tidak memblokir stok `0` (`#ENT-01m8-3234` tembus `Booked` jadi **3/2 terjual**; `#ENT-01m8-2273` lolos sampai `Akad`). Dropdown `Buat Tiket Aset Baru` tetap menampilkan unit stok `0` Published. Pengurangan manual stok `0` terkunci di Internal & Developer, namun `Input Lead Baru` Developer tetap auto-memilih `JPMS-10014` (`0` stok). | **Gagal di Pengadaan** |
| **Blok 2** | Balapan multi-nasabah berbeda akun pada sisa `1` unit & `2` unit | `BSNS-10006` (`1`), `BSNS-10007` (`2`), 3 akun (`Customer A`, `Bagus B`, `Ratna C`) | **Tidak ada stock lock** pada tahap `Lead`, `New`, `Melengkapi Berkas`, `Diproses`, maupun `Disetujui`. Saat 1 pemenang mencapai `Booked` (sisa `0`), event `Aset Stock Depleted` memicu **auto-cancel** antrean aktif (`reason: "Stok aset habis"`). Namun tabel Internal, `Sold out Aset`, dan tampilan `Cancel` External tidak sinkron. | **Lolos Auto-Cancel, Gagal UI & Tabel** |
| **Blok 3** | Tabrakan pengurangan manual (offline) vs tiket nasabah aktif di `Disetujui` | `BSNS-10008` (`1`), `#ENT-01m8-0495` vs `Blok C-08` | Saat `#ENT-01m8-0495` sudah `Disetujui` lalu pengurangan manual `Blok C-08` (`-1 Unit`) disetujui Internal hingga stok `0`, event `Aset Stock Depleted` langsung membatalkan tiket (`Disetujui -> Batal`, `reason: "Stok aset habis"`). Namun di portal External nasabah muncul teks penolakan skor kredit palsu (`DSR threshold`, `KOL > 2`). | **Lolos Auto-Cancel, Gagal Narasi External** |
| **Blok 4** | Pelepasan kuota, double pending manual, & tabrakan pending manual vs `Booked` | `BSNS-10009` (`2`), `#ENT-01m8-7478` vs `Blok M-01` & `Blok M-02` | Internal mengunci total pending manual di batas sisa stok (`2/2` menunggu verifikasi), dan aksi `Tolak` gagal **HTTP 400**. Namun saat tiket `#ENT-01m8-7478` lebih dulu `Booked` (sisa `1`), persetujuan manual atas `Blok M-01` (`1 -> 0`) dan `Blok M-02` (`0 -> lolos`) tetap berhasil tanpa blokir hingga `BSNS-10009` **oversold `3 Unit Terjual dari 2 Unit Rilis`**. | **Gagal (Oversell `3/2` & Reject 400)** |

---

## Akun & Aset Uji yang Dipakai

| Peran / Entitas | Identitas Uji | Catatan |
|---|---|---|
| **Nasabah A** | `Terasrumah Customer` (`customer@terasrumah.dev`) | Akun uji utama |
| **Nasabah B** | `Bagus Setiawan` (`bagus.setiawan.qa01@terasrumah.dev`, `081234500101`) | Akun non-Google baru via `/register` (`05:36:50 WIB`) |
| **Nasabah C** | `Ratna Permata` (`ratna.permata.qa02@terasrumah.dev`, `081234500201`) | Akun non-Google baru via `/register` (`05:44:57 WIB`) |
| **Developer** | `PT Terasrumah Developer` (`developer@terasrumah.dev`) | Khusus inspeksi Portal Developer & `JPMS-10014` (`JPMS-10013` hanya dibaca stepper UI) |
| **Internal** | `M dani Haikal` (`Superadmin`) | Verifikasi Lead, Tiket, Approval Pengurangan, Audit Trail |
| **Aset Uji** | `JPMS-10014` (2), `BSNS-10006` (1), `BSNS-10007` (2), `BSNS-10008` (1), `BSNS-10009` (2) | Seluruh aset QA sudah dikembalikan ke `Belum Publish` |

---

## Detail Kronologi & Bukti Per Blok

### 1. Blok 1 — Uji Pengadaan & Pengurangan pada Aset Stok `0`
- **External Nasabah (`JPMS-10014`, stok `0` sejak 3 Des):**
  - `Terasrumah Customer` mengajukan `#ENT-01m8-3234` (`05:27 WIB`) melalui External dan lolos diproses Internal sampai **`Booked`** (`05:33:07 WIB`).
  - Akibatnya `Histori Mutasi & Rekonsiliasi` `JPMS-10014` mencatat `Total Rilis Proyek: 2 Unit`, `Terjual Tiket BSN: 1 Unit`, `Terjual Manual Luar: 2 Unit`, **`Akumulasi Terjual: 3 Unit`**, `Sisa Stok Tersedia: 0 Unit`.
- **External & Internal lanjutan pasca-`Booked` (`BSNS-10006`, stok `0` setelah `#ENT-01m8-7858` `Booked` `05:44:04 WIB`):**
  - `Ratna Permata` tetap dapat mengirim Lead `#ENT-01m8-2273` (`05:51:21 WIB`). Internal berhasil melakukan **`Hot Lead`** (`06:33 WIB`) menghasilkan tiket `01M8Z42MMCJ9K4T2G01R7ZNFFP`, lalu meloloskan tiket melewati `New -> Melengkapi Berkas -> Diproses -> Disetujui -> Akad` dengan tombol **`Lanjut ke Booked` aktif** tanpa hambatan stok `0`. Tiket dihentikan via **`Tolak Pengajuan`** (`06:35 WIB`) agar saldo penjualan `BSNS-10006` tidak dobel.
- **Internal `Buat Tiket Aset Baru` (`/internal/manajemen-peminat/tiket/aset-baru/buat`):**
  - Dropdown **`Pilih Unit Properti`** menampilkan unit stok `0` yang berstatus `Published` (`JPMS-10014`, `BSNS-10006`, `BSNS-10007`, `BSNS-10008`, `BSNS-10009`; tersembunyi setelah unit diubah ke `Belum Publish`).
  - Diuji pada `BSNS-10008` (`0` stok) hingga Step 3 dan 9/11 unggahan dokumen tanpa peringatan kuota habis *(aksi kirim akhir tertahan pada toast `"Masih ada 2 berkas wajib yang belum diunggah"` karena batasan tool browser uji maksimal 10 input file per tab)*.
- **Pengurangan Manual Stok `0` & `Input Lead Baru` Portal Developer:**
  - Di Internal Detail (`JPMS-10014`, `BSNS-10006`–`BSNS-10009`) tombol stepper `+` dan `Buka Formulir Pengesahan Pengurangan` terkunci (`disabled`) dengan pesan `"Tidak ada stok yang bisa dikurangi."`.
  - Di Portal Developer Detail `JPMS-10014` (`01M8XVDYEWF96HKV080FJMSTQ1`), kontrol pengurangan stok juga terkunci (`disabled`). Namun header & tabel Developer masih berstatus `READY` / `Publish` dengan hitungan **`0 tersedia / 2 terjual · total 2`** (tidak menghitung `#ENT-01m8-3234` `Booked`), `Histori Mutasi & Rekonsiliasi` tetap bertuliskan `"Detail mutasi unit belum tersedia pada respons API detail aset"`, dan menu **`Input Lead Baru`** (`/dashboard-portal/leads-saya/input/`) otomatis memilih `JPMS-10014` (`Unit Terpilih`, stok `0` & `Belum Publish`) sementara modal **`Ubah Unit`** (`Pilih & Ganti Aset Unit Properti`) menampilkan seluruh `12` unit termasuk yang masih `Draft` dan `Review` *(diverifikasi ulang 4 Des pukul 07:34 WIB)*.

### 2. Blok 2 — Balapan Multi-Nasabah (`1` Unit & `2` Unit) & Aturan Kunci Kuota
- **Penemuan aturan bisnis (*Stock Lock*):** BSN baru mengunci & mengurangi stok saat transaksi mencapai **`Booked`** (atau saat pengurangan manual disetujui). Selama masih di `Lead`, `New`, `Melengkapi Berkas`, `Diproses`, ataupun `Disetujui`, banyak nasabah boleh memproses unit yang sama secara paralel.
- **Kasus Sisa `1` Unit (`BSNS-10006`):**
  - `#ENT-01m8-7858` (`Terasrumah Customer`, `05:30:22 WIB`) vs `#ENT-01m8-4808` (`Bagus Setiawan`, `05:40:22 WIB`).
  - Saat `#ENT-01m8-7858` mencapai `Booked` (`05:44:04 WIB`), event `Aset Stock Depleted` langsung membatalkan `#ENT-01m8-4808` (`05:44:05 WIB`, Audit Trail `01M8Z11Q8G…2M0W7`: `status: NEED_CONFIRM -> CANCELED`, `reason: "Stok aset habis"`).
- **Kasus Sisa `2` Unit dengan 3 Nasabah (`BSNS-10007`):**
  - `#ENT-01m8-3807` (`Terasrumah Customer`, `05:31 WIB`) `Booked` (`05:51:09 WIB`, sisa `2 -> 1`).
  - `#ENT-01m8-4444` (`Bagus Setiawan`, `05:42 WIB`) berada di `Disetujui` (`05:52:28 WIB`), sedangkan `#ENT-01m8-4055` (`Ratna Permata`, `05:55:04 WIB`) masih lolos menjadi Tiket (`05:56:46 WIB`) dan naik ke `Diproses` (`05:57:45 WIB`).
  - Saat `#ENT-01m8-4444` mencapai `Booked` (`05:58:16 WIB`), `#ENT-01m8-4055` otomatis dibatalkan oleh sistem (`05:58:17 WIB`, Audit Trail `01M8Z1WN3Z…NK57N`: `status: PROCESSING -> CANCELED`, `reason: "Stok aset habis"`).
- **Sinkronisasi Modul & Dampak UI:**
  - `Stock Management -> Investor` sinkron (`Bagus Setiawan: 1 aset`, `Ratna Permata: 1 aset`, `Terasrumah Customer: 7 aset`).
  - Sebaliknya, tabel `Stock Management -> Aset Baru` tetap menulis `BSNS-10007` = `2 Stok | 0 Terjual` (`100% Stok`) dan `BSNS-10006` = `1 Stok | 0 Terjual` (`100% Stok`), katalog External saat `BSNS-10007` sempat Published masih menampilkan **`SISA 2 UNIT`**, dan `Sold out Aset` (`/internal/stock-management/terjual`) hanya menampilkan 3 aset lelang lama (`MKSS-10017`, `MKSS-10015`, `BDGS-10001`).
  - Pada `/profiles/daftar-pesanan/` akun `Ratna Permata`, kartu dan detail `#ENT-01m8-0495`, `#ENT-01m8-4055`, `#ENT-01m8-2273` seluruhnya menampilkan **`Cancel — Pembatalan Disetujui (Batal) — Refund 100% Selesai`** dengan alasan penolakan statis/mock **`DSR threshold`**, **`KOL > 2 (Perlu Perbaikan)`**, dan **`Belum Memenuhi Syarat`** *(kontradiktif dengan kolom kanan `DSCR Rasio 34% (Sangat Baik) - Terverifikasi`)*. Counter filter di atas daftar seluruhnya `(0)`.

### 3. Blok 3 — Tabrakan Pengurangan Manual vs Tiket Aktif (`BSNS-10008`, `1` Unit)
- `#ENT-01m8-0495` (`Ratna Permata`, `06:08:19 WIB`) diproses Internal sampai tahap **`Disetujui`** (`06:10:35 WIB`).
- Pengurangan manual offline `-1 Unit` (`Blok C-08`, `SPR-GNJ/CDN/XII/2026-001`) diajukan (`06:11:22 WIB`) lalu disetujui (`06:11:51 WIB`).
- Stok `BSNS-10008` turun `1 -> 0`, memicu `Aset Stock Depleted` yang otomatis membatalkan `#ENT-01m8-0495` dari `Disetujui -> Batal` (`06:11:51–06:11:52 WIB`, Audit Trail `01M8Z2MX05…RMQ26`: `status: PROCESSING -> CANCELED`, `reason: "Stok aset habis"`).

### 4. Blok 4 — Pelepasan Kuota, Double Pending Manual & Tabrakan vs `Booked` (`BSNS-10009`, `2` Unit)
- **Pelepasan Kuota:** Karena kuota tidak dikunci pada tahap `Lead` hingga `Disetujui`, aksi **`Tolak Pengajuan`** (`#ENT-01m8-2273` pada `BSNS-10006`) maupun `Batal Peminatan` (`#ENT-01m8-2683` pada `BSNS-10004`, pengujian sebelumnya) tidak mengurangi kuota stok; skenario pembatalan langsung oleh nasabah pada unit sisa `1` sebelum `Booked` tidak dijalankan terpisah pada sesi ini.
- **Double Pending Manual & Validasi Tolak (`BSNS-10009`, `2` Unit):**
  - Dua pengajuan pengurangan manual diajukan paralel: `Blok M-01` (`-1`, `SPR-GNJ/MRP/XII/2026-001`, `06:15 WIB`) dan `Blok M-02` (`-1`, `SPR-GNJ/MRP/XII/2026-002`, `06:16 WIB`). Setelah total pending `= 2`, panel kanan terkunci dengan teks `"2 unit masih menunggu verifikasi pengurangan. Tidak ada stok yang bisa dikurangi."`.
  - Percobaan **`Tolak Pengurangan Unit`** pada `Blok M-02` dengan alasan `"Bukti SPR kurang jelas, mohon unggah ulang."` gagal **HTTP 400** (`PATCH https://terasrumah-sandbox.zegen.app/gateway/v1/assets/primary/stock-reductions/01M8Z33GH10DA7HSP4C8M64PK0/reject`).
- **Tabrakan Pending Manual vs Tiket `Booked` (`BSNS-10009`, `2` Unit -> Oversell `3/2`):**
  - Ketika `Blok M-01` dan `Blok M-02` sama-sama berstatus `Menunggu Verifikasi`, katalog External tetap menampilkan `SISA 2 UNIT`. `Ratna Permata` mengajukan `#ENT-01m8-7478` (`06:43 WIB`) dan berhasil **`Booked`** (`06:45 WIB`, stok sisa menjadi `1 Unit`).
  - Internal membuka `Approval Pengurangan Unit`: `Blok M-01` disetujui (`06:47 WIB`, sisa `1 -> 0 Unit`). Baris `Blok M-02` tetap bertahan `Menunggu Verifikasi` (`Stok sisa: 0 Unit (dari 0)`) dengan tombol **`Setujui`** aktif; saat diklik (`06:48 WIB`), sistem meloloskan persetujuan sehingga **`Histori Mutasi & Rekonsiliasi` `BSNS-10009` kelebihan jual (`3` dari `2` rilis)**:
    - `Total Rilis Proyek`: `2 Unit` (`Rp 790 Juta`)
    - `Terjual Tiket BSN`: `1 Unit` (`#ENT-01m8-7478`)
    - `Terjual Manual Luar`: `2 Unit` (`Blok M-01` & `Blok M-02`)
    - `Akumulasi Terjual`: **`3 Unit`** (`Rp 1,19 Miliar`)
    - `Sisa Stok Tersedia`: `0 Unit`

---

## Ringkasan Bug Baru vs Re-Konfirmasi Bug Lama

### Bug Baru yang Ditemukan (Sudah Masuk Draf Resmi `Bug Report/` — Pending Huly 404)
1. **Stok Unit Jebol Melebihi Kuota Rilis (`3/2`) Karena Pengajuan Pasca-Stok-Nol & Approval Pengurangan Manual Tidak Diblokir saat Sisa Stok `0`** (`Internal/Stock Management/Tiket Aset Baru/06`).
2. **Tiket Auto-Cancel Akibat `"Stok aset habis"` Menampilkan Alasan Penolakan Skor Kredit Palsu (`DSR threshold`) di Akun Nasabah** (`External/User Profile/Daftar Peminatan/03`).
3. **Portal Developer `Input Lead Baru` Otomatis Memilih Unit Stok `0` (`Belum Publish`) dan Modal `Ubah Unit` Menampilkan Unit `Draft` & `Review`** (`Developer/Leads Saya/01` — *catatan: tombol `Ubah Unit` terverifikasi berfungsi membuka modal pilihan saat dicek ulang 07:34 WIB, namun daftarnya tetap memuat unit non-tayang*).

### Re-Konfirmasi Bug yang Sudah Terdokumentasi Sebelumnya
- `Approval Pengurangan Unit -> Tolak` masih gagal **HTTP 400** (`Approval Aset Baru/05`).
- Tabel `Aset Baru` tidak berkurang karena penjualan Tiket `Booked` (`Aset Baru/14`), status `Aktif (Published)` tidak otomatis mati saat stok `0`, dan unit `0` tidak masuk `Sold out Aset` (`Aset Baru/15`).
- Katalog/Detail External stok `0` tetap aktif (`Detail Aset/03` & `04`) serta tab counter & status `Daftar Peminatan` External (`Daftar Peminatan/01` & `02`).
- `Histori Mutasi` Developer kosong & jumlah terjual tidak sinkron dengan Tiket `Booked` (`List Aset Saya/02`).

---

## Hal yang Belum / Tidak Dapat Diverifikasi Penuh pada Sesi Ini
1. **Submit penuh `Buat Tiket Aset Baru` (`/internal/manajemen-peminat/tiket/aset-baru/buat`) untuk unit stok `0`:** Pengisian berhasil diverifikasi melewati Step 1–3 dan 9/11 unggahan dokumen tanpa blokir kuota `0`; klik `Kirim Tiket` tertahan toast `"Masih ada 2 berkas wajib yang belum diunggah"` karena keterbatasan tool upload browser (`maks. 10 input file per tab`).
2. **Skenario nasabah membatalkan sendiri (`Batal Peminatan`) pada unit sisa `1` sebelum `Booked`:** Tidak diuji ulang terpisah; berdasarkan observasi Blok 2 & 3 serta uji pembatalan sebelumnya (`#ENT-01m8-2683`), kuota baru terkunci saat `Booked` sehingga status pra-`Booked` tidak mengurangi sisa kuota.
