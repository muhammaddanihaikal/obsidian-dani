# Laporan Eksekusi Test Pengurangan Unit & Sinkronisasi Stok External — BSN

**Tanggal Uji:** 3 Desember 2026  
**Environment:** Sandbox (`https://terasrumah-sandbox.zegen.app`)  
**Rujukan Rencana:** `PLAN-TEST-PENGURANGAN-UNIT-EXTERNAL-2026-12-03.md`  
**Status Eksekusi:** Selesai 4 Tahap (Step 1–4) + Cleanup selesai (`BSNS-10004` & `JPMS-10014` dikembalikan ke `Belum Publish`, sesi Customer/Developer logout, semua tab browser ditutup)

---

## Ringkasan Hasil Per Tahap

| Tahap | Cakupan Uji | Aset Uji | Hasil Utama | Status Temuan |
|---|---|---|---|---|
| **Step 1** | Sinkronisasi badge & detail stok katalog External + pengurangan manual Internal | `BSNS-10002` (1), `MKSS-10005` (0), `BSNS-10004` (12) | Grid/List External tampilkan `Sisa 1 unit`, **namun Detail Aset selalu tampilkan `Stok Unit -`**; pengurangan manual Internal `BSNS-10004` (`-1`, `Cendana-02`) memotong ke `10 Stok / 2 Terjual` hanya setelah disetujui Internal | **Sebagian Gagal** (1 bug baru Detail `-`, re-konfirmasi `HULY-156`) |
| **Step 2** | Dampak Lead -> Tiket -> Booked External Nasabah ke stok Internal & External | `BSNS-10004`, tiket `#ENT-01m8-0283` | `Lead` & `Tiket New..Akad` tidak memotong stok (`10 Stok`). Saat `Booked`, **Detail Histori Mutasi mencatat `Sisa Stok Tersedia: 9 Unit` (`3 Terjual`)**, **namun Tabel `Aset Baru` & Summary (`680 Unit`) tetap `10 Stok / 2 Terjual`** | **Gagal** (Bug sinkronisasi tabel & card `Proyeksi Sisa Stok` + re-konfirmasi `HULY-41`) |
| **Step 3** | Pengajuan, approval, dan reject pengurangan unit dari Portal Developer (`developer@terasrumah.dev`) | `JPMS-10013` (5), `JPMS-10012`, `JPMS-10010` | **Skenario A aktif:** Form pengurangan tersedia di Portal Developer (termasuk di aset `Draft` & `Menunggu Verifikasi`). **Tombol `Tolak` Internal gagal HTTP 400 (`"asset: alasan penolakan wajib diisi"`)** karena mismatch field payload; aksi `Setujui` (`Melati-01`) menyinkronkan Internal (`4 Stok`) & Developer (`4 UNIT TERSEDIA`), namun `Histori Mutasi` Developer masih kosong/disabled | **Gagal di Reject** (Bug baru HTTP 400 + bug gate Draft/Verifikasi & tab `Publish` Developer) |
| **Step 4** | Uji batas stepper (`+`/`-`) & penurunan stok bertahap `2 → 1 → 0 (Sold Out)` | `JPMS-10014` (baru dibuat, 2 unit, `Rp 420 Jt`) | Stepper `+` terkunci di batas sisa stok (`4`, `2`, `1`) dan `-` di `1`. Transisi `2 → 1` (`Harmoni-01`) memunculkan badge **`SISA 1 UNIT`** otomatis di katalog External. Saat `1 → 0` (`Harmoni-02`): Developer & Histori Internal jadi `0 Stok`, namun **`Status Publish` tetap `Aktif (Published)`**, aset **tidak masuk `Sold out Aset`**, dan di katalog External **card `0` unit masih tayang tanpa label `Stok Habis` dengan tombol `Ajukan Pembiayaan` & `READY STOCK` aktif** | **Partial** (2→1 lolos, 0 unit tetap tayang & `Publish` aktif) |

---

## Detail Temuan Teknis & Bukti

### 1. Temuan Baru (Siap Diajukan ke Huly Setelah ACC)

#### A. `[BUG NEW]` — Internal (`Approval Aset Baru` -> `Approval Pengurangan Unit`): Tolak Permohonan Pengurangan Unit Gagal HTTP 400
- **Rekonstruksi:** Saat verifikator Internal menolak permohonan `JPMS-10013` (`Melati-01`, `-1 Unit`) pada modal **`Tolak pengurangan unit?`** dengan teks 88 karakter, klik **`Tolak Permohonan`** gagal dan memunculkan toast `"asset: alasan penolakan wajib diisi"`.
- **Tangkapan Jaringan & Error Verbatim:**
  - `PATCH https://terasrumah-sandbox.zegen.app/gateway/v1/assets/primary/stock-reductions/01M8XV1WNMCW49Z25PRGBWZFEF/reject` -> **HTTP 400**
  - Request payload yang dikirim frontend: `{"review_note":"Nomor SPR dan lampiran bukti penjualan perlu disesuaikan dengan stempel resmi developer."}`
  - Response: `{"code":400,"request_id":"8791022cd339b296c209704a0ddd9698","message":"asset: alasan penolakan wajib diisi","event_code":"ERROR","time":"2026-12-03T11:37:29.886574573Z"}`
- **Temuan minor satu menu:**
  - Di tabel `Approval Pengurangan Unit`, kolom `Stok sisa: X Unit (dari X)` ikut berubah dinamis mengikuti sisa stok terkini aset bukan stok sebelum pengurangan (contoh pada `JPMS-10014`, saat sisa menjadi `0`, baris `Harmoni-01` dan `Harmoni-02` sama-sama berubah tertulis `Stok sisa: 0 Unit (dari 0)`).
  - Counter `Total Permohonan 5` pada ringkasan atas sempat selisih terhadap pagination tabel `Menampilkan 1 - 6 dari 6 permohonan pengurangan unit`.

#### B. `[BUG NEW]` — Internal (`Stock Management` -> `Aset Baru`): Tabel Daftar Aset Baru Tidak Sinkron Setelah Tiket Peminatan Berstatus Booked & Card Proyeksi Tidak Mengurangi
- **Data Bukti (`BSNS-10004`, Tiket `#ENT-01m8-0283`):**
  - Setelah tiket `#ENT-01m8-0283` diselesaikan sampai **`Booked`**:
    - `Detail BSNS-10004` (`Histori Mutasi & Rekonsiliasi`) langsung mencatat `Penjualan BSN (1)`, `Terjual Tiket BSN: 1 Unit`, `Akumulasi Terjual: 3 Unit`, `Sisa Stok Tersedia: 9 Unit`.
    - Sebaliknya, tabel utama `Daftar Aset Baru Terdaftar` & card summary (`Stock Unit Tersedia: 680 Unit`) tetap menampilkan **`12 Unit | 83% Stok | 10 Stok | 2 Terjual`**.
  - Selain itu, pada card kanan **`Pengurangan Unit Terjual`** di Detail Aset Internal:
    - Pada `BSNS-10004` (sisa `9`, `Jumlah Pengurangan = 1`): `Proyeksi Sisa Stok` menampilkan `9 Unit` (seharusnya `8 Unit`).
    - Pada `JPMS-10014` (sisa `2`, `Jumlah Pengurangan = 2`): `Proyeksi Sisa Stok` tetap menampilkan `2 Unit` (di dalam modal `Sisa Kuota Baru` sudah benar `0 Unit`).
    - Card `Pengurangan Unit Terjual` di Internal hanya menggemakan sisa stok aktif (`remaining_stock`) dan tidak melakukan kalkulasi pengurangan seperti di Portal Developer.

#### C. `[BUG NEW]` — Internal (`Aset Baru` & `Sold out Aset`): Aset Stok 0 Tetap Berstatus Aktif Published & Tidak Masuk ke Daftar Sold Out Aset
- **Data Bukti (`JPMS-10014`, `2 → 0 Unit` via `Harmoni-01` & `Harmoni-02`):**
  - Setelah unit kedua terjual dan diverifikasi (`03 Des 2026, 18:48`), baris `JPMS-10014` pada tabel Internal berubah menjadi `2 Unit | 0% Stok | 0 Stok | 2 Terjual`, namun toggle `Status Publish` **tetap `Aktif (Published)`** (tidak otomatis nonaktif/unpublish).
  - Di menu **`Stock Management -> Sold out Aset`** (`/internal/stock-management/terjual`), `JPMS-10014` tidak muncul (daftar hanya menampilkan 3 aset Lelang: `MKSS-10017`, `MKSS-10015`, `BDGS-10001`).

#### D. `[BUG NEW]` — External Nasabah (`Detail Aset Baru`): Field Stok Unit Selalu Tampil Strip (`-`) & Label `READY STOCK` Tetap Muncul Saat Stok 0
- **Data Bukti (`BSNS-10002`, `BSNS-10004`, `MKSS-10005`, `JPMS-10014`):**
  - Meskipun di katalog `/aset-baru/` card sudah sinkron menampilkan `Sisa 1 unit` / `SISA 2 UNIT` saat stok > 0, di halaman detail `/detail-asset-jual/.../` kolom **`STOK UNIT`** selalu menampilkan **`-`** (diuji pada stok `10`, `2`, `1`, dan `0`).
  - Saat `JPMS-10014` mencapai stok `0`, katalog External `/aset-baru/?page=1` menghilangkan badge `SISA 1 UNIT` **tanpa** mengganti label `Stok Habis`/`Sold Out` (`Ajukan Pembiayaan` tetap aktif), sementara halaman detailnya masih menampilkan **`READY STOCK`**.

#### E. `[BUG NEW]` — External Developer (`Dashboard` & `Aset Saya`): Akses Pengurangan Aktif pada Aset Draft/Verifikasi, Status Publish Menyesatkan, dan Riwayat Mutasi/Leads Tidak Konsisten
- Pada Portal Developer (`developer@terasrumah.dev`):
  1. Tombol **`Buka Formulir Pengesahan Pengurangan`** tetap aktif pada aset yang belum terverifikasi/tayang, termasuk `JPMS-10012` (`Menunggu Verifikasi`) dan `JPMS-10010` (`Draft Pengajuan`), padahal aset `Draft`/`Verifikasi` belum memiliki stok live di katalog.
  2. Tab **`Publish 3`** pada `Aset Saya` dan badge **`Publish`** pada Dashboard Developer menampilkan `JPMS-10013` dan `JPMS-10007` seolah-olah sedang tayang, padahal kedua aset tersebut masih **`Belum Publish`** (`Disetujui verifikasi, belum tayang`) di Internal.
  3. Seksi **`Histori Mutasi & Rekonsiliasi`** pada Detail Aset Developer masih menampilkan `"Detail mutasi unit belum tersedia pada respons API detail aset"` dengan tombol **`Lihat Riwayat Mutasi`** nonaktif bahkan setelah ada mutasi disetujui (`JPMS-10013`), serta Dashboard menampilkan counter **`Leads KPR Syariah: 0 Calon`** / **`Lihat Semua Leads (0)`** di atas daftar berisi 3 data leads.

---

### 2. Re-Konfirmasi Bug Lama yang Masih Aktif (Retest Finding)
- **`HULY-156` (External Detail Aset Stok 0):** `MKSS-10005` (`0 Unit`) dan aset baru uji `JPMS-10014` (saat mencapai `0 Unit`) sama-sama masih tampil di katalog External tanpa penanda `Stok Habis` dengan tombol peminatan aktif.
- **`HULY-41` (External User Profile -> Daftar Pesanan):** Pada akun `customer@terasrumah.dev` setelah submit `#ENT-01m8-0283` (`BSNS-10004`), `/profiles/daftar-pesanan/` menampilkan `Semua Status (7)` tetapi counter setiap tab status (`Menunggu Dihubungi` s.d. `Tidak Berhasil`) tetap `(0)`, serta `DP Minimal` tampil `Rp 37.500.000` (5%) padahal DP aset 10% (`Rp 75.000.000`).
- **Developer Detail (`02 - Fasilitas Unit, Arah Mata Angin...`):** Pada aset baru `JPMS-10014`, Portal Developer menampilkan `6 Terpasang` (kehilangan item `Kamar Tidur` dan `Kamar Mandi` dari 8 fasilitas yang dipilih), `Row Jalan Depan: Belum tersedia`, dan data mitra/cabang belum tersedia.

---

## Catatan Keamanan & Kebersihan Data
- Seluruh pengujian dilakukan di lingkungan Sandbox menggunakan file bukti simulasi (`bukti_spr_penjualan.pdf`, `dokumen_legalitas_shm.pdf`, foto `rumah/tipe 1/`).
- Aset uji `BSNS-10004` sudah dikembalikan ke status **`Belum Publish`** (akhir pengujian Step 2).
- Aset uji baru 2-unit **`JPMS-10014`** (`Citra Residence - Harmoni - Tipe 40/50`) berakhir pada status **`0 Stok | 2 Terjual`** dan sudah dikembalikan ke **`Belum Publish`** (katalog External bersih di `total 8 Aset Baru Developer`).
- Sesi `Terasrumah Customer` dan `Terasrumah Developer` telah di-logout, dan seluruh tab browser terkait telah ditutup.
