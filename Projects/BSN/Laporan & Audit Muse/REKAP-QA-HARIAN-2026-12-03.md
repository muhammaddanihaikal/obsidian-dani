# Rekap QA Harian BSN — 3 Desember 2026

## 1. Bug Report yang Sudah Diinput ke Huly Hari Ini

### Internal (`BSN LELANG (INTERNAL)`)

| No | ID Huly | Menu | Judul Bug | Status |
|---|---|---|---|---|
| 1 | [BSN_I-205](https://project.zegenbox.com/workbench/bsnlelang/tracker/BSN_I-205) | Developer → List Developer | Dropdown Kantor Cabang Pengampu pada Form Tambah Developer Hanya Menampilkan Menara BTN | Diinput hari ini *(pengganti BSN_I-202)* |
| 2 | [BSN_I-207](https://project.zegenbox.com/workbench/bsnlelang/tracker/BSN_I-207) | Developer → Dashboard Developer | Card Realisasi Akad Pembiayaan Menampilkan 0 Closing Akad meskipun Plafon Cair Rp 9,0 Miliar | Diinput hari ini |
| 3 | [BSN_I-208](https://project.zegenbox.com/workbench/bsnlelang/tracker/BSN_I-208) | Developer → List Developer | Filter Segmen Hasilkan Nol Data dan Filter Kantor Wilayah Hanya Menara BTN | Diinput hari ini |
| 4 | [BSN_I-212](https://project.zegenbox.com/workbench/bsnlelang/tracker/BSN_I-212) | Stock Management → Approval Aset Baru | Kolom Spesifikasi Unit Masih Tampilkan Strip pada Pengajuan Baru | Diinput hari ini |
| 5 | [BSN_I-218](https://project.zegenbox.com/workbench/bsnlelang/tracker/BSN_I-218) | Stock Management → Aset Baru | Info Wilayah dan Segmen Developer Masih Tampil Strip pada Form Input | Diinput hari ini |
| 6 | [BSN_I-219](https://project.zegenbox.com/workbench/bsnlelang/tracker/BSN_I-219) | Stock Management → Aset Baru | Label Segmen Tampilkan Nilai Boolean Mentah dan Beda dengan Portal External | Diinput hari ini |
| 7 | [BSN_I-220](https://project.zegenbox.com/workbench/bsnlelang/tracker/BSN_I-220) | Dashboard → Dashboard Aset Baru | Total Pipeline Aktif Tidak Sesuai Jumlah Tiket di Card Tahapan | Diinput hari ini |
| 8 | [BSN_I-221](https://project.zegenbox.com/workbench/bsnlelang/tracker/BSN_I-221) | Dashboard → Dashboard Aset Baru | Kolom Tabel Entitas Developer Ganda dan Tidak Sejajar dengan Total Rekonsiliasi | Diinput hari ini |
| 9 | [BSN_I-222](https://project.zegenbox.com/workbench/bsnlelang/tracker/BSN_I-222) | Dashboard → Dashboard Aset Baru | Card Mitra Pengembang PKS Aktif Tidak Sesuai Peringkat Provinsi dan List Developer | Diinput hari ini |
| 10 | [BSN_I-223](https://project.zegenbox.com/workbench/bsnlelang/tracker/BSN_I-223) | Dashboard → Dashboard Aset Baru | Card Total Plafond Aset Terdaftar Menampilkan Nilai Tiket Bukan Total Nilai Aset | Diinput hari ini |
| 11 | [BSN_I-224](https://project.zegenbox.com/workbench/bsnlelang/tracker/BSN_I-224) | Dashboard → Dashboard Aset Baru | Nilai Akumulasi Grafik Penyebaran Nominal Portofolio Selalu Nol | Diinput hari ini |

### External (`BSN LELANG (EXTERNAL)`)

| No | ID Huly | Menu | Judul Bug | Status |
|---|---|---|---|---|
| 1 | [HULY-156](https://project.zegenbox.com/workbench/bsnlelang/tracker/HULY-156) | Aset Baru → Detail Aset | Unit Stok Nol Tidak Tampilkan Penanda Habis dan Tombol Peminatan Tetap Aktif | Diinput hari ini |
| 2 | [HULY-157](https://project.zegenbox.com/workbench/bsnlelang/tracker/HULY-157) | Bandingkan → Bandingkan Aset | Tombol Tambah Aset Mengarah ke Katalog Campuran Aset Lelang | Diinput hari ini |
| 3 | [HULY-149](https://project.zegenbox.com/workbench/bsnlelang/tracker/HULY-149) | Bandingkan → Bandingkan Aset | Tabel Perbandingan Tidak Menampilkan Jumlah Kamar dan Melabeli Unit Subsidi sebagai Non Subsidi | Retest → Done hari ini |
| 4 | [HULY-153](https://project.zegenbox.com/workbench/bsnlelang/tracker/HULY-153) | Aset Baru → Form Pengajuan Peminatan | Data Kamar dan Nama Proyek Belum Tampil | Retest → Done hari ini |

> Catatan: 5 temuan uji stok sore/malam ini (3 Internal, 1 External, 1 Developer) sudah tersimpan di folder Bug Report Obsidian namun belum terinput ke Huly karena server Huly sedang mengembalikan HTTP 404.

---

## 2. Daftar Ringkas Status Fitur per Menu (Hari Ini)

### Internal

#### Dashboard → Dashboard Aset Baru
**Sudah bisa:**
* Sync dashboard & update waktu terakhir ✓
* Perbesar peta, marker wilayah, & peringkat provinsi ✓
* Filter global (provinsi, kantor, & periode) ✓
* Kartu staging tiket & tombol **Lihat Tiket** ✓
* Grafik portofolio & distribusi tipe properti ✓

**Belum:**
* Total Pipeline Aktif salah hitung — [BSN_I-220](https://project.zegenbox.com/workbench/bsnlelang/tracker/BSN_I-220)
* Kolom tabel Entitas Developer ganda & geser — [BSN_I-221](https://project.zegenbox.com/workbench/bsnlelang/tracker/BSN_I-221)
* Card Mitra Pengembang PKS Aktif tidak sinkron — [BSN_I-222](https://project.zegenbox.com/workbench/bsnlelang/tracker/BSN_I-222)
* Card Total Plafond Aset Terdaftar salah sumber nilai — [BSN_I-223](https://project.zegenbox.com/workbench/bsnlelang/tracker/BSN_I-223)
* Nilai akumulasi grafik portofolio selalu nol — [BSN_I-224](https://project.zegenbox.com/workbench/bsnlelang/tracker/BSN_I-224)

#### Developer → List Developer
**Sudah bisa:**
* Tambah developer internal ✓
* Tambah proyek ✓
* Tambah cluster ✓
* Tambah tipe ✓

**Belum:**
* Dropdown kantor cabang pengampu tambah developer hanya **Menara BTN** — [BSN_I-205](https://project.zegenbox.com/workbench/bsnlelang/tracker/BSN_I-205)
* Filter segmen & kantor wilayah — [BSN_I-208](https://project.zegenbox.com/workbench/bsnlelang/tracker/BSN_I-208)

#### Developer → Approval Developer
**Sudah bisa:**
* Approve pendaftaran developer external ✓
* Reject pendaftaran developer external ✓

#### Developer → Dashboard Developer
**Sudah bisa:**
* Ringkasan proyek & klaster aktif ✓

**Belum:**
* Card Realisasi Akad Pembiayaan tampil 0 closing akad — [BSN_I-207](https://project.zegenbox.com/workbench/bsnlelang/tracker/BSN_I-207)

#### Stock Management → Aset Baru
**Sudah bisa:**
* Buat, edit draf, & ajukan aset baru ✓
* Publish & unpublish aset ke External ✓
* Filter developer, klaster, & reset ✓
* Pengajuan & setujui pengurangan unit manual ✓

**Belum:**
* Info wilayah & segmen developer strip di form input — [BSN_I-218](https://project.zegenbox.com/workbench/bsnlelang/tracker/BSN_I-218)
* Label segmen tampil boolean mentah — [BSN_I-219](https://project.zegenbox.com/workbench/bsnlelang/tracker/BSN_I-219)
* Sorting tabel Aset Baru & Approval — [BSN_I-170](https://project.zegenbox.com/workbench/bsnlelang/tracker/BSN_I-170)
* Simpan draf saat stok 0 masih lolos — [BSN_I-172](https://project.zegenbox.com/workbench/bsnlelang/tracker/BSN_I-172)
* Stok tabel daftar & proyeksi sisa stok tidak berkurang setelah **Booked** — Pending Huly (draf Internal Aset Baru 14)
* Status publish tetap aktif saat stok 0 — Pending Huly (draf Internal Aset Baru 15)

#### Stock Management → Approval Aset Baru
**Sudah bisa:**
* Approve & reject pengajuan aset baru ✓
* Filter tab **Disetujui** & reset ✓
* Preview PDF & setujui pengurangan unit terjual ✓

**Belum:**
* Kolom LT/LB tampil strip pada pengajuan baru — [BSN_I-212](https://project.zegenbox.com/workbench/bsnlelang/tracker/BSN_I-212)
* Aksi tolak pengurangan unit gagal simpan & stok sisa riwayat berubah — Pending Huly (draf Internal Approval Aset Baru 05)

#### Stock Management → Sold out Aset
**Belum:**
* Aset baru stok 0 tidak masuk ke daftar **Sold out Aset** — Pending Huly (draf Internal Aset Baru 15)

#### Customer Management → Leads & Tiket Aset Baru
**Sudah bisa:**
* Terima pengajuan peminatan nasabah di **Leads Aset Baru** ✓
* Proses tiket peminatan nasabah sampai **Booked** ✓

---

### External (Nasabah)

#### Daftar Developer
**Sudah bisa:**
* Daftar sebagai developer via External ✓

#### Aset Baru → Katalog & Card Aset
**Sudah bisa:**
* Katalog, search, & filter Aset Baru bebas Aset Lelang ✓
* Live muncul/hilang saat Publish & Unpublish ✓
* Filter jenis properti, lokasi, developer, kamar, sorting, & paginasi ✓
* Update badge **SISA X UNIT** otomatis saat stok berkurang ✓

**Belum:**
* Unit belum publish masih tayang di katalog — [HULY-109](https://project.zegenbox.com/workbench/bsnlelang/tracker/HULY-109)
* Harga coret & badge hemat di Card Katalog — [HULY-76](https://project.zegenbox.com/workbench/bsnlelang/tracker/HULY-76)
* Search nama developer & validasi harga Min > Max — Draf lokal (eks HULY-152)
* Card stok 0 tanpa penanda habis & tombol peminatan tetap aktif — [HULY-156](https://project.zegenbox.com/workbench/bsnlelang/tracker/HULY-156)

#### Aset Baru → Detail Aset & Form Peminatan
**Sudah bisa:**
* Peta lokasi & daftar **Unit Properti Baru Serupa** bebas lelang ✓
* Form pengajuan peminatan nasabah & kirim ke Internal ✓

**Belum:**
* Daya Listrik, Arah Hadap, Info Developer, & label Fasilitas — [HULY-139](https://project.zegenbox.com/workbench/bsnlelang/tracker/HULY-139)
* Kolom Stok Unit tampil strip & **READY STOCK** tetap muncul saat stok 0 — Pending Huly (draf External Detail Aset 04)

#### Simulasi Pembiayaan
**Belum:**
* Hitung simulasi pembiayaan (hasil selalu statis) — [HULY-33](https://project.zegenbox.com/workbench/bsnlelang/tracker/HULY-33)

#### Bandingkan → Bandingkan Aset
**Sudah bisa:**
* Bandingkan maksimal 4 aset ✓
* Tampilan kamar tidur, kamar mandi, & status subsidi ✓

**Belum:**
* Tombol **Tambah Aset** mengarah ke katalog campuran Aset Lelang — [HULY-157](https://project.zegenbox.com/workbench/bsnlelang/tracker/HULY-157)

#### User Profile
**Sudah bisa:**
* Tambah & hapus **Favorit** ✓
* Sinkronisasi status Approve/Reject pendaftaran developer ✓

**Belum:**
* Counter tab status nol & minimal DP **Daftar Peminatan** salah — [HULY-151](https://project.zegenbox.com/workbench/bsnlelang/tracker/HULY-151) (parent [HULY-41](https://project.zegenbox.com/workbench/bsnlelang/tracker/HULY-41))

---

### External (Portal Developer)

#### Dashboard Developer
**Belum:**
* Tombol ringkasan tetap tertulis **Lihat 0 Leads** — Pending Huly (draf Developer List Aset Saya 02)

#### Aset Saya
**Sudah bisa:**
* Pengajuan pengurangan unit terjual & update sisa stok setelah disetujui ✓

**Belum:**
* Form pengurangan unit aktif di aset **Draft** — Pending Huly (draf Developer List Aset Saya 02)
* Tab **Publish** memuat aset yang belum tayang — Pending Huly (draf Developer List Aset Saya 02)
* Row Jalan Depan & fasilitas kamar di Detail Aset — [HULY-147](https://project.zegenbox.com/workbench/bsnlelang/tracker/HULY-147) & Draf lokal (eks HULY-154)
