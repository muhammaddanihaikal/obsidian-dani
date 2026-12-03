# Laporan Pengujian Tahap 1 (Blok A–E) — Aset Baru External vs Internal

> Tanggal Uji: **Kamis, 3 Desember 2026** (±16:58–17:12 WIB)
> Rujukan Plan: [[PLAN-TEST-ASET-BARU-EXTERNAL-2026-12-03]]
> Scope: **Blok A–E** (`terasrumah-sandbox.zegen.app/aset-baru/` vs `terasrumah-sandbox.zegen.app/internal`)
> Kondisi Data Selesai Uji: **Bersih** (`BSNS-10004` sudah **Unpublish** balik, Favorit **0**, Bandingkan kembali **2** aset awal, **0** lead baru dikirim)

---

## 1. Ringkasan Cepat Hasil Pengujian

| Blok | Area Uji | Hasil | Status / Keterkaitan Huly |
|---|---|---|---|
| **A** | Sinkronisasi Published Internal (**6**) ↔ External (**8**) | ❌ Belum Sinkron | **HULY-109** (*In Progress*) — `JKHS-10001` & `JKHS-10004` belum publish masih tampil |
| **A** | Live **Publish → External → Unpublish** (`BSNS-10004`) | ✅ Berjalan | Publish langsung muncul (`8 → 9`), Unpublish langsung hilang (`9 → 8`) & URL detail 404 |
| **A** | Pemisahan **Aset Lelang** di Aset Baru External | ✅ Bersih | **HULY-78** (katalog, search, filter, Beranda **Aset Baru Populer**, & **Unit Serupa** bebas lelang). *Catatan:* **Tambah Aset** di **Bandingkan** mengarah ke `/after-search/` (berisi Aset Lelang) |
| **A** | Perilaku unit stok **0** (`MKSS-10005`) | ⚠️ Perlu Catatan | Tidak ada penanda habis/0 unit & tombol **Ajukan Peminatan Unit** tetap aktif |
| **B** | Card Aset (Grid & List View) | ⚠️ Sebagian Membaik | **HULY-76** (List View sudah rapi, namun **Harga Coret** & **Hemat** masih hilang di Card Grid/List; label subsidi `BSNS-10001` beda antara List View vs Bandingkan) |
| **C** | Filter **Jenis Properti** (`Apartemen` + `Lihat Semua`) | ✅ Sudah Membaik | **HULY-75** — memilih **Apartemen** menyaring ke **2** unit tanpa menghilangkan 13 tipe lainnya |
| **C** | Search Nama Developer & Harga Min > Max | ❌ Masih Gagal | Search `"One Prime"` & `"Permata"` menghasilkan **0** aset (**HULY-152** draf); Min > Max direset tanpa pesan validasi |
| **C** | Filter Lokasi, Developer, KT/KM, Sorting & Paginasi | ✅ Berjalan | Berfungsi baik (`DKI JAKARTA`, `One Prime 2`, `KT 4`, Sorting Harga/Terlama, Halaman 1–2) |
| **D** | Detail Aset (`HULY-139` *Ready To Test*) | ⚠️ Belum Tuntas | Peta & harga normal membaik, namun **Daya Listrik**, **Arah Hadap**, dan **Info Developer Rekanan** masih `-`, plus angka **Fasilitas** tanpa label |
| **E** | **Favorit** & **Bandingkan** (s.d. 4 aset) | ✅ Berjalan | Add/remove Favorit & komparasi 4 unit akurat; uji coba >4 tidak menambah slot baru |
| **E** | **Simulasi Pembiayaan** dari Detail (`BSNS-10002`, `JKHS-10007`) | ❌ Salah Hitung | **HULY-33** (*Todo*) — harga & subsidi terbawa ke URL/form, tapi hasil selalu **Plafon Rp 1.500.000** & **DP Rp 10.000.000** |

---

## 2. Detail Hasil Pengujian per Blok

### Blok A — Sinkronisasi Internal ↔ External & Anti-Bocoran Aset Lelang
1. **Perbandingan Published Internal (**6**) vs External (**8**):**
   - **Internal (`Published / Tayang`)** berisi **6** aset aktif: `BSNS-10002`, `BSNS-10001`, `MKSS-10010`, `JKHS-10007`, `JKHS-10003`, dan `MKSS-10005` (stok **0**).
   - **External (`/aset-baru/`)** menampilkan **8** aset (**6** halaman 1 + **2** halaman 2): seluruh **6** aset di atas ditambah **JKHS-10004** (Internal: **Butuh Revisi · Belum Publish**) dan **JKHS-10001** (Internal: **Menunggu Verifikasi · Belum Publish**).
2. **Uji Live Publish & Unpublish (`BSNS-10004` — PT Griya Nusantara Jaya):**
   - Saat `BSNS-10004` diubah ke **Publish** di Internal (**6 → 7**), katalog External langsung bertambah (**8 → 9**), angka sidebar **PT Griya Nusantara Jaya** berubah (`— → 1`), dan data dasar (LT 90 / LB 45, 3 KT / 2 KM, Rp 750 Juta, Cluster Cendana - Tipe 45/90) tampil cocok.
   - Saat di-**Hentikan Tayang (Unpublish)** kembali (**7 → 6**), `BSNS-10004` langsung hilang dari `/aset-baru/` (**9 → 8**) dan membuka URL detailnya langsung menampilkan `"Halaman yang kamu cari tidak ditemukan"`.
3. **Kebersihan dari Aset Lelang:**
   - Pada `/aset-baru/` (Grid, List, halaman 1–2, hasil Search/Filter), tab **Aset Baru Populer** di Beranda, serta section **Unit Properti Baru Serupa** di detail (`BSNS-10002`, `BSNS-10001`, `MKSS-10010`, `JKHS-10007`, `JKHS-10003`, `MKSS-10005`, `JKHS-10004`, `BSNS-10004`), **tidak ditemukan Aset Lelang** (`Lelang KPKNL`, `Cessie`, `SKM`, `BDGS-`).
4. **Unit Stok `0` (`MKSS-10005`):**
   - Di Internal tercatat `0 Unit | 0% Stok | 0 Stok | 0 Terjual`, namun di External tidak ada label habis/kosong dan tombol **Ajukan Peminatan Unit** tetap aktif.

### Blok B — Card Aset (Grid View & List View)
- **Yang sudah membaik (`HULY-76`):** Pada **Tampilan Daftar**, label **SUBSIDI** / **NON SUBSIDI**, `LT / LB`, `K. Tidur`, `K. Mandi`, `Angsuran est.`, spasi `Rp 300 Juta`, ikon **Favorit** (love), **Share**, **Simulasi**, dan **Ajukan Pembiayaan** sudah tampil rapi; keterangan `Diperbarui:` sudah hilang.
- **Yang belum sesuai:**
  1. **Harga Coret & badge Hemat belum tampil di Card:** `BSNS-10004` (Harga Normal `Rp 850 Juta` / `Hemat Rp 100 Juta` tampil di Detail) dan `MKSS-10005` (`Rp 480 Juta` / `Hemat Rp 30 Juta` tampil di Detail) tidak menampilkan harga coret maupun badge hemat di **Card Grid** maupun **Card List** (`/aset-baru/`).
  2. **Inkonsistensi label Subsidi `BSNS-10001`:** Di Internal tampil nilai boolean mentah `true`, di **Card List** External tertulis **SUBSIDI**, sedangkan di tabel **Bandingkan** dan URL **Simulasi** (`subsidi=0`) tampil **Non Subsidi**.
  3. **Beda alamat `JKHS-10003`:** Di Internal tertulis `Kepulauan Seribu Selatan, Kab. Kepulauan Seribu`, sedangkan di External Card & Detail tertulis `rusun flamboyan jakarta barat`.

### Blok C — Search, Filter, Sorting & Paginasi
- **Filter Jenis Properti (`HULY-75`): MEMBAIK ✅** — Klik **Lihat Semua** lalu pilih **Apartemen** menyaring ke **2** unit (`JKHS-10007`, `JKHS-10004`) dan ke-13 opsi properti lain tetap tampil (`Lebih Sedikit` tersedia).
- **Search Keyword:** `"Vimala"` (**2** hasil), `"Bogor"` (**4** hasil), `"Griya"` (**1** hasil saat `BSNS-10004` tayang), `"zzzqqq"` (**0** hasil empty state).
  - **Bug (`HULY-152` draf):** Search nama developer `"One Prime"` dan `"Permata"` menghasilkan **0** aset, padahal terdaftar di sidebar (`One Prime 2`, `PT. Permata 1`). Search kode `"BSNS-10002"` ikut mengembalikan `BSNS-10001` (**2** hasil).
- **Rentang Harga:** Chip `< 500 Jt` masih mengikutsertakan harga tepat **Rp 500 Juta** (`JKHS-10007`); input manual **Minimum > Maksimum** (`900.000.000 > 100.000.000`) mengosongkan `Maksimum` tanpa pesan validasi.
- **Lokasi (`DKI JAKARTA`), Developer (`One Prime 2`), KT (`4`), Reset Filter, Paginasi (`1 ↔ 2`), & Sorting:** Semua berfungsi akurat.

### Blok D — Detail Aset & Retest `HULY-139` (*Ready To Test*)
Diperiksa pada `BSNS-10002`, `BSNS-10001`, `MKSS-10010`, `JKHS-10007`, `JKHS-10003`, `MKSS-10005`, `JKHS-10004`, dan `BSNS-10004`:
- **Sudah membaik:** Peta Google Maps + pinpoint lokasi tampil (kecuali `BSNS-10001` yang koordinatnya memang kosong di Internal); harga coret fiktif 1,25x hilang (`BSNS-10002` tidak punya harga coret); `Fasilitas Aset` tidak duplikat; **Unit Properti Baru Serupa** bebas Aset Lelang.
- **Masih bermasalah (belum siap Done di `HULY-139`):**
  1. **`DAYA LISTRIK`** selalu `-` (di Internal `BSNS-10004` = `450 VA`, `BSNS-10002` = `1.300 VA`, `BSNS-10001` = `2.200 VA`).
  2. **`ARAH HADAP`** selalu `-` (di Internal `BSNS-10004` = `Utara`, `BSNS-10002` = `Selatan`, `MKSS-10010` = `Selatan`).
  3. **`INFORMASI DEVELOPER REKANAN`** selalu `-` dan tombol **Lihat Profil Developer** mengarah ke `/developer-list/` (halaman daftar semua developer).
  4. **`Fasilitas Aset`** menampilkan angka **`3`** dan **`2`** saja tanpa teks nama fasilitas kamar; destinasi strategis (seperti `Stasiun Bojong Gede` pada `BSNS-10004`) belum muncul; **PETUGAS PENDAMPING RESMI** statis `Tim BSN`; serta kartu **Unit Properti Baru Serupa** masih memakai nama generik `Developer Rekanan BSN`.

### Blok E — Favorit, Bandingkan & Simulasi Pembiayaan
- **Favorit:** Simpan dan hapus `BSNS-10002` langsung sinkron dengan `/profiles/favorit/` (`0 → 1 → 0 Properti`).
- **Bandingkan (`/bandingkan/`):** Penambahan **4** properti (`BSNS-10002`, `BSNS-10001`, `MKSS-10010`, `JKHS-10007`) tampil sesuai (`Harga`, `KT`, `KM`, `LT`, `LB`, `ROW Jalan`, `Lokasi`), aksi menambah aset ke-5 ditolak. *Catatan:* Klik tombol **Tambah Aset** pada slot kosong mengarah ke `/after-search/` yang menampilkan katalog campuran termasuk **Aset Lelang**.
- **Simulasi Pembiayaan (`HULY-33` Todo):** Parameter `harga`, `jenis`, dan `subsidi` (`1`/`0`) masuk dengan benar ke form `/simulasi-kpr/`, namun hasil hitungan selalu tetap: **Jumlah Pembiayaan Maksimal Rp 1.500.000**, **Uang Muka (DP) Rp 10.000.000**, dan **Angsuran Rp 1.107.111** (diuji pada `Rp 120 Juta Subsidi` maupun `Rp 500 Juta Non Subsidi`).

---

## 3. Rekomendasi Tindak Lanjut & Siap ACC
1. **Update Huly Eksisting (tunggu ACC):**
   - **`HULY-139`** (*Ready To Test*) → beri komentar retest bahwa peta & harga normal membaik, tapi **Daya Listrik**, **Arah Hadap**, **Info Developer Rekanan** masih `-`, plus **Fasilitas** `3`/`2` tanpa label → geser ke **Re-Open** (dengan bukti `01_detail_bsns10004_redbox.png`).
   - **`HULY-75`** (Tracker Re-Open) → catat bukti retest bahwa filter **Jenis Properti** sudah mempertahankan semua opsi saat dipilih (**siap Done** setelah konfirmasi ulang).
   - **`HULY-76`** (Card Aset) & **`HULY-109`** (Publish **6** vs External **8**) → kirim update temuan harga coret tidak tampil di Card `BSNS-10004` (`02_card_bsns10004_no_coret_redbox.png`) & kondisi terkini `6 vs 8` (`03_external_katalog_8_redbox.png`, `04_internal_published_6_redbox.png`).
2. **Draf Bug Baru / Update Draf Siap ACC (tersimpan lokal di `tmp_screenshots/draft_ext_aset_baru/`):**
   - **Card vs Detail:** Harga Coret (`Rp 850 Juta` / `Hemat Rp 100 Juta`) hanya muncul di Detail, belum di Card Katalog (Grid & List).
   - **Pencarian Nama Developer (`HULY-152` draf):** Search `"One Prime"` dan `"Permata"` menghasilkan `0` aset + input harga Min > Max terhapus tanpa validasi.
   - **Simulasi Pembiayaan (`HULY-33`):** Output simulasi statis (`Plafon Rp 1.500.000`, `DP Rp 10.000.000`) terlepas dari harga & DP input.
3. **Lanjut Tahap 2 (Blok F):** Pengajuan **1** peminatan uji dari `BSNS-10002` / `BSNS-10004` ke **Leads Aset Baru** Internal setelah ACC dari Dani.
