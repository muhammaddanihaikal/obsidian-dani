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

## 2. Daftar Ringkas Status Fitur (Hari Ini)

### Internal
* Tambah developer internal ✓
* Tambah proyek ✓
* Tambah cluster ✓
* Tambah tipe ✓
* Approve & reject pendaftaran developer ✓
* Buat, edit draf, & ajukan aset baru ✓
* Approve, reject, publish, & unpublish aset ✓
* Filter developer, klaster, tab disetujui, & reset di Aset Baru / Approval ✓
* Proses tiket peminatan nasabah sampai Booked ✓
* Preview PDF & setujui pengurangan unit terjual ✓
* Sync dashboard, perbesar peta, filter global, & grafik tipe properti ✓
* Dropdown kantor cabang pengampu tambah developer — [BSN_I-205](https://project.zegenbox.com/workbench/bsnlelang/tracker/BSN_I-205)
* Card closing akad di Dashboard Developer — [BSN_I-207](https://project.zegenbox.com/workbench/bsnlelang/tracker/BSN_I-207)
* Filter segmen & kantor wilayah di List Developer — [BSN_I-208](https://project.zegenbox.com/workbench/bsnlelang/tracker/BSN_I-208)
* Kolom LT/LB di Approval Aset Baru — [BSN_I-212](https://project.zegenbox.com/workbench/bsnlelang/tracker/BSN_I-212)
* Info wilayah & segmen developer di form input aset — [BSN_I-218](https://project.zegenbox.com/workbench/bsnlelang/tracker/BSN_I-218)
* Label segmen tabel Aset Baru — [BSN_I-219](https://project.zegenbox.com/workbench/bsnlelang/tracker/BSN_I-219)
* Card Total Pipeline Aktif Dashboard Aset Baru — [BSN_I-220](https://project.zegenbox.com/workbench/bsnlelang/tracker/BSN_I-220)
* Kolom tabel Entitas Developer & Total Rekonsiliasi — [BSN_I-221](https://project.zegenbox.com/workbench/bsnlelang/tracker/BSN_I-221)
* Card Mitra Pengembang PKS Aktif — [BSN_I-222](https://project.zegenbox.com/workbench/bsnlelang/tracker/BSN_I-222)
* Card Total Plafond Aset Terdaftar — [BSN_I-223](https://project.zegenbox.com/workbench/bsnlelang/tracker/BSN_I-223)
* Nilai akumulasi grafik portofolio — [BSN_I-224](https://project.zegenbox.com/workbench/bsnlelang/tracker/BSN_I-224)
* Sinkronisasi stok tabel daftar & proyeksi sisa stok setelah Booked — Pending Huly (Internal Aset Baru/14)
* Nonaktif otomatis status publish & masuk Sold out Aset saat stok 0 — Pending Huly (Internal Aset Baru/15)
* Tolak pengurangan unit & stok sisa riwayat tetap — Pending Huly (Internal Approval Aset Baru/05)

### External (Nasabah & Developer)
* Daftar developer via External & sinkronisasi Approve/Reject di profil ✓
* Live publish & unpublish aset muncul/hilang di katalog External ✓
* Katalog, search, & filter bebas Aset Lelang ✓
* Filter jenis properti, lokasi, developer, kamar, sorting, & paginasi ✓
* Favorit (tambah & hapus) ✓
* Bandingkan maksimal 4 aset ✓
* Pengurangan unit dari Developer & update badge `SISA X UNIT` di External ✓
* Form pengajuan peminatan nasabah & masuk ke Internal ✓
* Sinkronisasi unit belum publish tidak tayang di External — [HULY-109](https://project.zegenbox.com/workbench/bsnlelang/tracker/HULY-109)
* Harga coret & badge hemat di Card Katalog — [HULY-76](https://project.zegenbox.com/workbench/bsnlelang/tracker/HULY-76)
* Kelengkapan data Detail Aset (Listrik, Arah Hadap, Info Developer, Fasilitas) — [HULY-139](https://project.zegenbox.com/workbench/bsnlelang/tracker/HULY-139)
* Search nama developer & validasi rentang harga Min > Max — Draf lokal *(eks HULY-152)*
* Hitung Simulasi Pembiayaan — [HULY-33](https://project.zegenbox.com/workbench/bsnlelang/tracker/HULY-33)
* Counter tab & minimal DP Daftar Peminatan — [HULY-41](https://project.zegenbox.com/workbench/bsnlelang/tracker/HULY-41)
* Tombol Tambah Aset di halaman Bandingkan — [HULY-157](https://project.zegenbox.com/workbench/bsnlelang/tracker/HULY-157)
* Penanda stok habis & nonaktif peminatan saat stok 0 — [HULY-156](https://project.zegenbox.com/workbench/bsnlelang/tracker/HULY-156)
* Tampilan kolom Stok Unit di Detail Aset & status Ready Stock stok 0 — Pending Huly (External Detail Aset/04)
* Form pengurangan di Draft, filter tab Publish, & counter Leads Dashboard (Developer) — Pending Huly (Developer List Aset Saya/02)
