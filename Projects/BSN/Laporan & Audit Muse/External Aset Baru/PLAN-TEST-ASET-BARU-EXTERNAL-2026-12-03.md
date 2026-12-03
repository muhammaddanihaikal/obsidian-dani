# Test Plan — Aset Baru (External) & Sinkronisasi dengan Internal

> Disusun: **Kamis, 3 Desember 2026**
> Target: Portal External (`https://terasrumah-sandbox.zegen.app/aset-baru/`) vs Portal Internal (`https://terasrumah-sandbox.zegen.app/internal`)
> Status: **Menunggu ACC untuk Eksekusi**

---

## 1. Tujuan Pengujian
1. Memastikan seluruh aset yang tayang di **Aset Baru (External)** **100% sesuai** dengan aset yang berstatus **Published / Tayang** di **Aset Baru (Internal)** (baik daftar, jumlah, stok, harga, developer, maupun detailnya).
2. Memastikan **tidak ada satu pun Aset Lelang** (Lelang KPKNL, Cessie, SKM, Penjualan Bersama, Jual Sukarela) yang muncul atau tercampur di katalog, filter, rekomendasi **Unit Serupa**, maupun alur **Aset Baru (External)**.
3. Menguji seluruh fitur fungsional **Aset Baru (External)** hingga **End-to-End** (Pencarian, Filter, Card, Detail, Favorit, Bandingkan, Simulasi, hingga Pengajuan Peminatan → **Leads Aset Baru** Internal) serta me-retest issue Huly yang berstatus **Ready To Test** / **Re-Open**.

---

## 2. Kondisi Awal Sandbox & Status Huly (Snapshot 3 Des 2026)

### A. Perbandingan Data Live Internal vs External
- **Internal (`Stock Management → Aset Baru → Published / Tayang`)**: ada **6 aset aktif**:
  1. `BSNS-10002` — One Prime • Vimala Hils (`tipe 36/70`, **Rp 120.000.000**, Stok **1**, **Subsidi**, Bogor Selatan)
  2. `BSNS-10001` — One Prime • Vimala Hils (`tipe 36/70`, **Rp 8.000.000.000**, Stok **10**, Megamendung)
  3. `MKSS-10010` — PT. Permata • Sutera Elok (`Tipe A`, **Rp 5.000.000.000**, Stok **20**, **Non Subsidi**, Pasar Minggu)
  4. `JKHS-10007` — PT Harmoni Properti Nusantara • Harmoni Garden Residence (`Tipe 36/72`, **Rp 500.000.000**, Stok **50**, **Non Subsidi**, Cibinong)
  5. `JKHS-10003` — PT Harmoni Properti Nusantara • Harmoni Garden Residence (`Tipe 50/100`, **Rp 300.000.000**, Stok **12**, **Subsidi**, Kep. Seribu Selatan)
  6. `MKSS-10005` — PT Membangun Jupiter • Bhumi Earth Sutera (`TIPE 35/70`, **Rp 450.000.000**, **Stok 0**, **Subsidi**, Cisarua)
- **External (`/aset-baru/`)**: menampilkan **8 aset** (**6** di halaman 1 + **2** di halaman 2):
  - Ke-6 aset **Published** di atas tampil, ditambah **2 aset yang tidak ada di tab Published Internal**: `JKHS-10004` (Maple Garden - Tipe 45/90) dan `JKHS-10001` (Maple Garden - Tipe 36/72).
- **Aset uji baru (`PT Griya Nusantara Jaya`)**: `BSNS-10004` (**Terverifikasi · Belum Publish**) dan `BSNS-10005` (**Menunggu Verifikasi · Belum Publish**) **tidak bocor** ke External (siap dipakai untuk uji live **Publish → Unpublish**).

### B. Peta Isu Huly Terkait (`BSN LELANG (EXTERNAL)`)
| ID Huly | Judul / Topik | Status Huly | Fokus saat Pengujian |
|---|---|---|---|
| **HULY-109** | Aset yang Belum Publish Tampil di Katalog External | **In Progress** | Catat selisih terbaru (Internal **6** vs External **8**) dan siapkan update/komentar bukti baru bila diperlukan |
| **HULY-139** | Detail Aset Primary belum sesuai dengan Internal | **Ready To Test** | **Wajib Retest Penuh** dan catat sisa temuan (cek awal: `INFORMASI DEVELOPER REKANAN`, `DAYA LISTRIK`, `ARAH HADAP` masih `-`) |
| **HULY-78** | Data Aset Lelang tampil pada halaman Aset Baru | Selesai di Huly (`HULY-8` 6/8) | **Regression Check** di katalog, filter, detail (**Unit Serupa**), dan **Bandingkan** |
| **HULY-75** | Filter Jenis Properti belum berfungsi | Re-Open (Tracker) | Cek ulang apakah memilih 1 opsi properti (misal **Apartemen**) masih menghilangkan opsi properti lain |
| **HULY-76** | Tampilan Card Aset belum sesuai | Re-Open (Tracker) | Cek Grid & List View (`K. Tidur`, `K. Mandi`, `Angsuran est.`, tombol **Simulasi**, **Share**, **Favorit**, spasi rupiah, harga coret) |
| **HULY-77** | Nama aset masih menggunakan ID | Selesai di Huly | Pastikan judul card & detail menampilkan **Klaster - Tipe** yang benar |
| **HULY-110** | Form Pengajuan Peminatan belum sesuai Figma | Selesai / Cek Ulang (`HULY-153` Done) | Cek tampilan step form, prefill kamar & proyek, dan kirim peminatan ke Leads Internal |
| **HULY-41** | Daftar Pesanan `{Aset Baru}` | **In Review** | Cek sinkronisasi kartu pengajuan, counter status, dan nominal DP di profil nasabah |
| **HULY-33** | Simulasi Pembiayaan Aset Primary | **Todo** | Cek apakah harga, jenis, dan status subsidi ikut terbawa ke `/simulasi-kpr/` |

---

## 3. Skenario Pengujian (Test Plan A–G)

### Blok A — Sinkronisasi Internal ↔ External & Anti-Bocoran Aset Lelang
1. **Audit 1:1 Daftar Published vs External:** Cocokkan seluruh isi halaman 1 & 2 di `/aset-baru/` dengan tab **Published / Tayang** Internal (kode aset, developer, proyek, klaster, tipe, lokasi, harga, status subsidi).
2. **Audit Status Aset Bocor (`JKHS-10001` & `JKHS-10004`):** Konfirmasi ulang status verifikasi & publish kedua aset ini di Internal, apakah masih **Belum Publish** seperti temuan **HULY-109**.
3. **Uji Live Publish → External → Unpublish (`BSNS-10004`):**
   - Publikasikan aset uji `BSNS-10004` (**PT Griya Nusantara Jaya** — **Cluster Cendana**) dari Internal → cek apakah langsung muncul di `/aset-baru/` External dengan data identik (nama developer, proyek, klaster, LT 90 / LB 45, 3 KT / 2 KM, harga Rp 750 Jt, harga coret Rp 900 Jt, lokasi, dan foto).
   - Uji **Hentikan Tayang (Unpublish)** `BSNS-10004` → pastikan langsung hilang dari katalog External dan tidak bisa dibuka lagi.
4. **Cek Pemisahan Aset Lelang:** Pastikan tidak ada satu pun **Aset Lelang** (Lelang KPKNL, Cessie, SKM, Jual Bersama, Jual Sukarela, atau kode non-primary seperti `BDGS-`) di:
   - Katalog `/aset-baru/` (Grid & List, halaman 1 & 2)
   - Hasil Search / Filter / Dropdown lokasi di `/aset-baru/`
   - Section **Unit Properti Baru Serupa** pada halaman Detail tiap aset (cek seluruh kota: Bogor, Jakarta, dll.)
   - Halaman **Bandingkan** saat diakses dari menu **Aset Baru**
5. **Cek Perilaku Stok 0 (`MKSS-10005`):** Periksa apakah unit stok **0** tetap tampil di katalog External, apakah ada penanda habis/terkunci, dan apakah tombol peminatan ikut nonaktif.

### Blok B — Tampilan Card Aset (Grid View & List View)
1. Uji **Tampilan Grid** dan **Tampilan Daftar** pada semua kartu di `/aset-baru/`.
2. Verifikasi komponen wajib:
   - Jumlah foto, label **SUBSIDI** / non-subsidi, badge **SISA 1 UNIT** (bila stok `1`), format `Developer • Proyek`, `Kode Aset`, `Klaster - Tipe`, alamat, **LT / LB**, **K. Tidur**, **K. Mandi**.
   - Format **Harga** (spasi & satuan), **Harga Coret + badge Hemat** (khusus unit yang punya diskon asli vs unit tanpa diskon), serta **Angsuran est.**.
   - Fungsi tombol aksi pada card: **Favorit**, **Share**, **Simulasi**, dan **Ajukan Pembiayaan**.

### Blok C — Search, Filter, Sorting & Paginasi (`/aset-baru/`)
1. **Pencarian Kata Kunci:** Uji cari berdasarkan nama **Proyek** (`Vimala`), **Developer** (`One Prime`, `Permata`, `PT Harmoni`), **Lokasi** (`Bogor`), **Kode Aset** (`BSNS-10002`), serta kata kunci acak untuk cek empty state (`zzzqqq`).
2. **Filter Sidebar & Lokasi:**
   - Dropdown **Lokasi** (misal `JAWA BARAT`, `DKI JAKARTA`).
   - Checkbox **Jenis Properti** (pastikan opsi lain tidak hilang setelah memilih 1 jenis, terkait **HULY-75**).
   - **Rentang Harga** (tombol cepat `< 500 Jt`, `500 Jt – 1 M`, `1 M – 2.5 M`, `> 2.5 M`, serta input **Minimum > Maksimum**).
   - Checkbox **Developer Rekanan** & kecocokan angka jumlah aset di samping namanya.
   - Tab **Kamar Tidur (1–5+)**, **Kamar Mandi (Semua/1/2+/3+)**, status **Pilihan Akad Syariah**, dan tombol **Reset Filter**.
3. **Sorting & Paginasi:** Uji urutan **Rekomendasi Terpopuler**, **Harga Terendah**, **Harga Tertinggi**, **Terlama**, serta perpindahan halaman `1 ↔ 2` dan tombol **Selanjutnya**.

### Blok D — Halaman Detail Aset & Retest `HULY-139`
Buka halaman detail pada beberapa tipe data berbeda (`BSNS-10002`, `BSNS-10001`, `MKSS-10010`, `JKHS-10007`, serta `BSNS-10004` saat uji publish), lalu cocokkan dengan data Internal untuk:
1. **Header & Galeri:** Judul **Proyek - Klaster - Tipe**, lokasi + **Kode Listing**, preview foto (`Lihat Semua Foto`), tombol **Bagikan** & **Simpan (Favorit)**.
2. **Spesifikasi & Dimensi Fisik:** **Luas Tanah**, **Luas Bangunan**, **Kamar Tidur**, **Kamar Mandi**, **Carport**, **Daya Listrik**, **Arah Hadap**, dan **Lebar ROW Jalan**.
3. **Fasilitas & Aksesibilitas:** Kelengkapan & tidak adanya duplikasi fasilitas, tampilan **Google Maps** & **Pinpoint**, serta tombol **Buka Google Maps**.
4. **Sidebar Harga, Developer & Petugas:** Harga asli vs harga coret, **Informasi Developer Rekanan** (tidak `-`), tombol **Lihat Profil Developer**, dan **Petugas Pendamping Resmi**.
5. **Unit Properti Baru Serupa:** Pastikan hanya berisi **Aset Baru** yang masih sekawasan/relevan dan bebas **Aset Lelang**.

### Blok E — Favorit, Bandingkan & Simulasi Pembiayaan
1. **Favorit:** Simpan dan hapus favorit dari **Card** maupun **Detail Aset** → cek sinkronisasi pada halaman **Favorit** profil nasabah, lalu kembalikan ke kondisi semula.
2. **Bandingkan (`/bandingkan/`):**
   - Tambahkan **2 s.d. 4** **Aset Baru** (termasuk **Subsidi** vs **Non Subsidi**, dan unit dengan diskon vs non-diskon) → cocokkan seluruh baris perbandingan (`Harga`, `KT`, `KM`, `LT`, `LB`, `Lebar Jalan Depan`, `Subsidi`, `Kategori Penjualan`, `Lokasi`).
   - Cek tombol **Tambah Aset** pada halaman **Bandingkan**: saat ini mengarah ke `/after-search/` yang berisi **Aset Lelang** (`Lelang KPKNL`, `Cessie`, `SKM`, dll.) — uji dampaknya dan catat apakah memungkinkan percampuran **Aset Baru** dengan **Aset Lelang**.
   - Uji batas maksimal **> 4 properti** dan tombol **Bersihkan**.
3. **Simulasi Pembiayaan:** Klik tombol **Simulasi** dari **Card** dan **Hitung Simulasi Lengkap** dari **Detail** (cek unit **Subsidi** vs **Non Subsidi**) → pastikan nilai `harga`, `jenis`, dan `subsidi` terbawa serta perhitungan angsuran berhasil tanpa error.

### Blok F — End-to-End Peminatan → Leads Aset Baru Internal
*(Dilakukan pada tahap akhir bila di-ACC membuat **1** data peminatan uji)*
1. Login akun nasabah External (via OpenBot Vault / Mailpit OTP tanpa menghapus email).
2. Ajukan peminatan pada unit **Published** milik aset uji (`BSNS-10004` saat dipublish, atau `BSNS-10002`), cek kesesuaian step form (**HULY-110**), data unit & DP, validasi input (NIK, status pernikahan, WhatsApp), serta upload berkas uji.
3. Verifikasi data masuk ke **Daftar Pesanan** profil nasabah (**HULY-41**) dan tercatat di menu Internal **Customer Management → Leads Aset Baru** dengan nilai unit, DP, dan berkas yang cocok.

### Blok G — Aturan Keamanan Data & Kebersihan
- **Read-Only Data Existing:** Jangan mengubah/menghapus aset atau lead milik tim yang sudah ada.
- **Asset Uji Sendiri:** Untuk uji publish/unpublish & peminatan, prioritaskan `BSNS-10004` (PT Griya Nusantara Jaya) yang dibuat tim QA, lalu kembalikan statusnya ke **Belum Publish (Unpublish)** setelah selesai.
- **Data Form Peminatan:** Gunakan nama/PT yang wajar dan realistis (bukan label `[AUTO-QA]`).
- **Tutup Tab:** Tutup seluruh tab browser setelah sesi testing selesai dan catat temuan dalam format draf sebelum input ke Huly (approval gate).

---

## 4. Output Setelah Eksekusi Disetujui
1. Laporan hasil retest & temuan baru (`.md` di folder `External Aset Baru/`) + update hasil pada `HULY-139` / `HULY-109` (komentar/status setelah ACC).
2. Draf bug report siap ACC jika ditemukan bug baru (termasuk screenshot `1920x1080` original + kotak merah bernomor).
