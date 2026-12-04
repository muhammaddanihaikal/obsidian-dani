# Regression Test - BSN Fase 1

Tracking progres regression test dan bug yang ditemukan selama sesi pengetesan.
**PIC QA**: Dani | **Tanggal Mulai**: 2026-10-23

---

## 📊 Progress Summary

| No | Menu | Sub Menu | Status |
|----|------|----------|--------|
| 1 | Authentication | Logout | 🐞 Bug |
| 2 | Authentication | Login | 🐞 Bug |
| 3 | User Management | Role | 🐞 Bug |
| 4 | User Management | User | 🐞 Bug & 🟢 Done |
| 5 | Office Management | Office Type | 🐞 Bug |
| 6 | Authentication (External) | Register Nasabah | 🐞 Bug |
| 7 | Authentication (External) | Login | 🐞 Bug |
| 8 | Beranda (External) | Home Page | 🐞 Bug |
| 9 | Developer | List Developer | 🐞 Bug |
| 10 | Media & Information | FAQ | 🐞 Bug |
| 11 | Media & Information | Article | 🐞 Bug |
| 12 | Media & Information | Banner Setting | 🐞 Bug |
| 13 | User Management | User Block | 🐞 Bug |
| 14 | User Management | User External | 🐞 Bug |
| 15 | Stock Management | Aset Baru | 🐞 Bug |
| 16 | Aset Baru (External) | Filter Pencarian | 🐞 Bug |
| 17 | Aset Baru (External) | Card Aset | 🐞 Bug |
| 18 | Aset Baru (External) | Detail Aset | 🐞 Bug |
| 19 | Simulasi Pembiayaan (External) | Form Simulasi | 🐞 Bug |
| 20 | Daftar Developer (External) | Card Developer | 🐞 Bug |
| 21 | Stock Management | Approval Aset Baru | 🐞 Bug |
| 22 | Aset Baru (External) | Katalog | 🐞 Bug |
| 23 | Aset Baru (External) | Form Pengajuan Peminatan | 🐞 Bug |
| 24 | Stock Management | Leads Aset Baru | 🐞 Bug |
| 25 | Stock Management | Tiket Aset Baru | 🐞 Bug |
| 26 | Aset Saya (Developer) | Pengajuan Aset Baru | 🐞 Bug |
| 27 | User Profile (External) | Profil dan Berkas Tersimpan | 🐞 Bug |
| 28 | Authentication (External) | Logout | 🐞 Bug |
| 29 | Aset Saya (Developer) | List Aset Saya | 🐞 Bug |
| 30 | Aset Saya (Developer) | Detail Aset | 🐞 Bug |
| 31 | Bandingkan (External) | Bandingkan Aset | 🐞 Bug |
| 32 | User Profile (External) | Daftar Peminatan | 🐞 Bug |
| 33 | Aset Saya (Developer) | Master Hierarki Aset | 🐞 Bug |
| 34 | Dashboard | Dashboard Aset Baru | 🐞 Bug |
| 35 | Leads Saya (Developer) | Input Lead Baru | 🐞 Bug |

---

## 📌 Status Input Issue ke Huly

| No | Modul / Sub Menu | Total Bug | Status Huly | Rincian Issue |
|----|------------------|-----------|-------------|---------------|
| 1 | **Authentication** | 4 | ⏳ Pending (0/4) | Logout (2), Login (1), Lupa Kata Sandi (1) |
| 2 | **User Management** | 9 | ⏳ Pending (0/9) | Role (4), User (2), User Block (2), User External (1) |
| 3 | **Office Management** | 3 | ⏳ Pending (0/3) | Office Type (3) |
| 4 | **Developer** | 6 | 🔄 Reported (3/6) | List Developer (5 — BSN_I-205, BSN_I-208 sudah diinput ke Huly, parent BSN_I-7), Dashboard Developer (1 — BSN_I-207 sudah diinput ke Huly, parent BSN_I-52) |
| 5 | **Media & Information** | 3 | ⏳ Pending (0/3) | FAQ (1), Article (1), Banner Setting (1) |
| 6 | **Authentication (External)** | 19 | ✅ Reported (3/19) | Register Nasabah (8), Login (8), Lupa Kata Sandi (2), Logout (1) — 3 issue Register Nasabah diinput ke Huly: HULY-121, HULY-123, HULY-124 (parent HULY-35) |
| 7 | **Beranda (External)** | 2 | ⏳ Pending (0/2) | Header (2) |
| 8 | **User Profile (External)** | 5 | 🔄 Reported (1/5) | Profile Tabs (1), Profil dan Berkas Tersimpan (1), Daftar Peminatan (3 — HULY-151 sudah diinput ke Huly, parent HULY-41; 2 temuan baru 4 Des pending Huly 404) |
| 9 | **Stock Management** | 21 | 🔄 Reported (9/21) | Aset Baru (16), Approval Aset Baru (5) — 9 issue sudah diinput ke Huly: BSN_I-169 s.d. BSN_I-174, BSN_I-212, BSN_I-218, BSN_I-219; 3 temuan baru 3 Des pending Huly (404) |
| 10 | **Aset Baru (External)** | 10 | 🔄 Reported (4/10) | Filter Pencarian (1), Card Aset (1), Detail Aset (4 — HULY-156 sudah diinput ke Huly, parent HULY-8; HULY-150 dihapus dari Huly 2 Des, simpan draf; 1 temuan baru 3 Des pending Huly 404), Katalog (2 — HULY-109; HULY-152 dihapus dari Huly 2 Des), Form Pengajuan Peminatan (2 — HULY-110, HULY-153) |
| 11 | **Simulasi Pembiayaan (External)** | 1 | ⏳ Pending (0/1) | Form Simulasi (1) |
| 12 | **Daftar Developer (External)** | 1 | ⏳ Pending (0/1) | Card Developer (1) |
| 13 | **Leads & Tiket Aset Baru** | 11 | 🔄 Reported (2/11) | Tiket Aset Baru (6 — BSN_I-182, BSN_I-183, BSN_I-184 dihapus 25 Nov; 3 temuan baru 4 Des pending Huly 404), Leads Aset Baru (5 — BSN_I-185, BSN_I-186; BSN_I-187 dihapus 25 Nov; 2 temuan baru 4 Des pending Huly 404) |
| 14 | **Aset Saya (Developer)** | 13 | 🔄 Reported (3/13) | Pengajuan Aset Baru (8 — HULY-144 dihapus dari Huly 2 Des), List Aset Saya (2 — HULY-146 sudah diinput ke Huly; 1 temuan baru 3 Des pending Huly 404), Detail Aset (2 — HULY-147 sudah diinput ke Huly; HULY-154 dihapus dari Huly 2 Des, simpan draf), Master Hierarki Aset (1 — HULY-155 sudah diinput ke Huly) |
| 15 | **Bandingkan (External)** | 1 | ✅ Reported (1/1) | Bandingkan Aset (1 — HULY-149 Done; HULY-157 dihapus 4 Des 2026) |
| 16 | **Dashboard** | 5 | ✅ Reported (5/5) | Dashboard Aset Baru (5 — BSN_I-220 s.d. BSN_I-224 sudah diinput ke Huly, parent BSN_I-27) |
| 17 | **Leads Saya (Developer)** | 1 | ⏳ Pending (0/1) | Input Lead Baru (1 — temuan baru 4 Des pending Huly 404) |
| **Total** | | **116** | **32 Reported / 84 Pending** | |

---

## 🏷️ Matriks Status Issue QA

| Status | Total | Rincian Issue |
|--------|:-----:|---------------|
| 🟢 **Done** | 3 | • `Internal/User Management/User/01`: Dropdown Kantor pada Form Tambah User Kosong<br>• `Internal/Stock Management/Approval Aset Baru/01`: Value pada Kolom Spesifikasi Unit dan Jumlah Unit Belum Tampil (`BSN_I-171`)<br>• `Internal/Stock Management/Approval Aset Baru/03`: File Bukti pada Approval Pengurangan Unit Tidak Bisa Dibuka (`BSN_I-174`) |
| 🔴 **Open** | 108 | 59 Issue Internal, 35 Issue External, 14 Issue Developer |
| 🟡 **Catatan / Klarifikasi** | 2 | • `External/Authentication/Register Nasabah/03`: Validasi Kata Sandi Breached Muncul di Akhir<br>• `External/Authentication/Login/05`: Label Banner Login External Tertulis Sistem Portal Internal |
| 🔄 **Re-Open** | 3 | • `External/Aset Baru/Card Aset/01`: Informasi Developer & Harga Coret Belum Sesuai<br>• `External/Aset Baru/Filter Pencarian/01`: Filter Jenis Properti Belum Berfungsi<br>• `External/Daftar Developer/Card Developer/01`: Logo, Segmen, dan Jumlah Aset Belum Sesuai |

---

### 🐞 [BUG] | Field Nama / Nomor Unit Aset Belum Diganti Menjadi Stok Unit

> * **Menu**: Stock Management → Aset Baru
> * **Status**: Open
> * **Overview**: Field "Nama / Nomor Unit Aset" pada form tambah Aset Baru masih tampil di aplikasi, padahal di desain Figma sudah diganti menjadi field "Stok Unit" beserta helper text "Jumlah Stok Unit".
> * **Expected**: Field "Stok Unit" dengan helper text "Jumlah Stok Unit" tampil sesuai desain Figma
> * **Actual**: Field "Nama / Nomor Unit Aset" dengan placeholder "Contoh: Blok B3 No. 12" masih tampil
> * **Evidence Awal**:
>   * Figma Stok Unit: [https://files.catbox.moe/pie7mg.png](https://files.catbox.moe/pie7mg.png)
>   * App Nama Nomor Unit: [https://files.catbox.moe/yaqejq.png](https://files.catbox.moe/yaqejq.png)
<br>

### 🐞 [BUG] | Gagal Menambah Aset Baru Muncul Error

> * **Menu**: Stock Management → Aset Baru
> * **Status**: Open
> * **Overview**: Sistem memunculkan error "Oops something went wrong" saat user menekan tombol "Selesai dan Ajukan Aset", sehingga proses penambahan aset baru gagal disimpan.
> * **Expected**: Aset baru berhasil diajukan dan tersimpan ke sistem tanpa memunculkan pesan error
> * **Actual**: Muncul toast error "Oops something went wrong, Contact Developer for the issue" dengan Support ID: 88f79a1f1f4b8aa999a25427101dc922
> * **Evidence Awal**:
>   * Toast Error Ajukan Aset: [https://files.catbox.moe/ugr7f1.png](https://files.catbox.moe/ugr7f1.png)
<br>

### 🐞 [BUG] | Gagal Menyimpan Draf Aset Baru Muncul Error

> * **Menu**: Stock Management → Aset Baru
> * **Status**: Open
> * **Overview**: Sistem memunculkan error "Oops something went wrong" saat user menekan tombol "Simpan sebagai Draft", sehingga draf aset baru gagal disimpan.
> * **Expected**: Draf aset baru berhasil disimpan ke sistem tanpa memunculkan pesan error
> * **Actual**: Muncul toast error "Oops something went wrong, Contact Developer for the issue" dengan Support ID: 53ee322503b6b74edde680b93f606f95
> * **Evidence Awal**:
>   * Toast Error Simpan Draf: [https://files.catbox.moe/rbbzha.png](https://files.catbox.moe/rbbzha.png)
<br>

### 🐞 [BUG] | Urutan dan Waktu Riwayat Aktivitas Aset Tidak Sesuai

> * **Menu**: Stock Management → Aset Baru
> * **Status**: Open
> * **Overview**: Timeline pada Riwayat Aktivitas Aset tidak menampilkan urutan dan waktu yang sesuai, di mana aktivitas terbaru seperti "Menunggu Verifikasi" setelah edit aset justru tampil di bawah dan jamnya tidak ter-update.
> * **Expected**: Riwayat Aktivitas Aset terurut kronologis dari aktivitas terbaru di paling atas dengan tanggal dan jam yang akurat
> * **Actual**: Aktivitas baru "Menunggu Verifikasi" tampil di bawah status "Terverifikasi" lama dan jamnya tidak ter-update sesuai waktu edit (hanya status "Terverifikasi" yang urutan dan jamnya benar)
> * **Evidence Awal**:
>   * Urutan Riwayat Aktivitas Salah: [https://files.catbox.moe/6goyhu.png](https://files.catbox.moe/6goyhu.png)
<br>

### 🐞 [BUG] | Label Dokumen Legalitas pada Detail Aset Belum Sesuai Berkas yang Dipilih

> * **Menu**: Stock Management → Aset Baru
> * **Status**: Open
> * **Overview**: Pada section Dokumen Legalitas & Perizinan di detail aset, kartu berkas yang diunggah hanya menampilkan label statis "Dokumen", bukan nama jenis berkas legalitas yang dipilih saat penginputan (seperti "Akta Jual Beli (AJB)" atau "Akta Kuasa Menjual (SKM/KUM)").
> * **Expected**: Setiap kartu berkas menampilkan nama jenis dokumen legalitas yang sesuai dengan pilihan saat upload (misal: "Akta Jual Beli (AJB)" dan "Akta Kuasa Menjual (SKM/KUM)")
> * **Actual**: Seluruh kartu berkas hanya menampilkan label umum statis "Dokumen"
> * **Evidence Awal**:
>   * Form Pilihan Berkas Legalitas: [https://files.catbox.moe/onrymc.png](https://files.catbox.moe/onrymc.png)
>   * Detail Aset Label Dokumen: [https://files.catbox.moe/4e7ege.png](https://files.catbox.moe/4e7ege.png)
<br>

### 🐞 [BUG] | Field Spesifikasi Dimensi dan Ruang Utama Belum Memiliki Tanda Bintang

> * **Menu**: Stock Management → Aset Baru
> * **Status**: Open
> * **Overview**: Pada form tambah Aset Baru section Spesifikasi Dimensi & Ruang Utama, field Luas Tanah, Jumlah Lantai, Kamar Tidur, dan Kamar Mandi tidak menampilkan tanda bintang merah (*), padahal seluruh field tersebut bersifat wajib diisi (mandatory) dan memicu validasi error "Wajib diisi".
> * **Expected**: Seluruh label field mandatory (Luas Tanah, Jumlah Lantai, Kamar Tidur, dan Kamar Mandi) menampilkan tanda bintang merah (*) penanda wajib diisi
> * **Actual**: Label field Luas Tanah, Jumlah Lantai, Kamar Tidur, dan Kamar Mandi tidak memiliki tanda bintang merah (*), meskipun memunculkan pesan validasi "Wajib diisi"
> * **Evidence Awal**:
>   * Field Tanpa Bintang Mandatory: [https://files.catbox.moe/u6o9ia.png](https://files.catbox.moe/u6o9ia.png)
<br>

### 🐞 [BUG] | Fitur Search pada Field Tipe Aset dan Pilihan Klaster Bermasalah

> * **Menu**: Stock Management → Aset Baru
> * **Status**: Open
> * **Overview**: Terdapat kendala pada fitur pencarian form Aset Baru: search pada field Tipe Aset belum berfungsi (opsi tidak terfilter saat mengetik), dan belum tersedia fitur search pada field Pilihan Klaster.
> * **Expected**: Pencarian pada field Tipe Aset berfungsi memfilter opsi dropdown, dan field Pilihan Klaster menyediakan fitur search
> * **Actual**: Search pada field Tipe Aset belum berfungsi memfilter data, serta field Pilihan Klaster belum memiliki fitur search
> * **Evidence Awal**:
>   * Search Tipe Aset Tidak Berfungsi: [https://files.catbox.moe/wwbw8q.png](https://files.catbox.moe/wwbw8q.png)
>   * Pilihan Klaster Tanpa Search: [https://files.catbox.moe/zpu7zl.png](https://files.catbox.moe/zpu7zl.png)
<br>

### 🐞 [BUG] | Urutan Opsi Dropdown Tipe Aset Belum Sesuai Ketentuan

> * **Menu**: Stock Management → Aset Baru
> * **Status**: Open
> * **Overview**: Urutan opsi pada dropdown Tipe Aset belum sesuai aturan prioritas 3 teratas (1. Rumah, 2. Apartemen, 3. Ruko). Saat ini urutan opsi pada sistem masih menampilkan Apartemen, Gedung Kantor, Gudang, Hotel, dst.
> * **Expected**: Tiga opsi teratas pada dropdown Tipe Aset berurutan: 1. Rumah, 2. Apartemen, 3. Ruko (diikuti tipe aset lainnya)
> * **Actual**: Urutan opsi dropdown Tipe Aset belum sesuai aturan prioritas (menampilkan Apartemen, Gedung Kantor, Gudang, dst.)
> * **Evidence Awal**:
>   * Urutan Dropdown Tipe Aset: [https://files.catbox.moe/8n0yoi.png](https://files.catbox.moe/8n0yoi.png)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -

### 🐞 [BUG] | Total pada Card Stok Unit Tersedia Tidak Sesuai

> * **Menu**: Stock Management → Aset Baru
> * **Status**: Open
> * **Huly**: BSN_I-169 (sudah diinput ke Huly)
> * **Overview**: Card "STOK UNIT TERSEDIA" di halaman Aset Baru menulis total 547 unit sebagai stok katalog. Padahal angka itu adalah jumlah unit dari semua aset, termasuk yang masih Draf dan belum tayang di katalog. Jadi angka di card lebih besar dari stok yang sebenarnya tersedia.
> * **Expected**: Card STOK UNIT TERSEDIA menampilkan total unit yang benar-benar tersedia di katalog (aset Terverifikasi / Published)
> * **Actual**: Card menampilkan 547 unit, yaitu total unit dari semua status aset termasuk Draf dan Menunggu Verifikasi
> * **Evidence Awal**:
>   * Card Stok 547: evidence_01_chip_stok.png (file lokal di folder issue `Internal/Stock Management/Aset Baru/09`, drag & drop ke Huly)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -
<br>

### 🐞 [BUG] | Sorting pada Tabel Aset Baru dan Approval Aset Baru Tidak Berfungsi

> * **Menu**: Stock Management → Aset Baru dan Approval Aset Baru
> * **Status**: Open
> * **Huly**: BSN_I-170 (sudah diinput ke Huly)
> * **Overview**: Tombol urutkan (sorting) di tabel Aset Baru dan tabel Approval Aset Baru tidak bekerja. Ada yang diklik tapi urutannya tidak berubah sama sekali, ada juga yang berubah tapi urutannya acak. Dari 12 kolom yang dicoba di kedua tabel, tidak ada satu pun yang mengurutkan dengan benar.
> * **Expected**: Setiap kolom berikon sort mengurutkan baris dengan benar, klik pertama menaik dan klik kedua menurun
> * **Actual**: Harga dan Developer mati total, Kode dan Status Verifikasi acak, dan seluruh kolom di Approval Aset Baru mati total
> * **Evidence Awal**:
>   * Header Sorting Harga: evidence_01_sorting_harga.png (file lokal di folder issue `Internal/Stock Management/Aset Baru/10`, drag & drop ke Huly)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -
<br>

### 🐞 [BUG] | Stok 0 Tetap Bisa Disimpan sebagai Draf pada Edit Aset Baru

> * **Menu**: Stock Management → Aset Baru
> * **Status**: Open
> * **Huly**: BSN_I-172 (sudah diinput ke Huly)
> * **Overview**: Saat mengedit aset, stok diisi 0 itu sebenarnya tidak boleh — tombol Selanjutnya saja yang menolaknya. Tapi tombol "Simpan sebagai Draft" tidak ikut memeriksa: modal konfirmasi tetap muncul dan draf dengan stok 0 tetap bisa disimpan.
> * **Expected**: Tombol Simpan sebagai Draft menjalankan validasi yang sama seperti tombol Selanjutnya dan menolak penyimpanan stok 0
> * **Actual**: Modal konfirmasi simpan draf tetap muncul meskipun stok 0, sehingga draf tidak valid dapat disimpan
> * **Evidence Awal**:
>   * Modal Konfirmasi Stok 0: evidence_01_simpan_draf_stok0.png (file lokal di folder issue `Internal/Stock Management/Aset Baru/11`, drag & drop ke Huly)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -
<br>

### 🐞 [BUG] | Info Wilayah dan Segmen Developer Masih Tampil Strip pada Form Input

> * **Menu**: Stock Management → Aset Baru
> * **Status**: Done
> * **Huly**: BSN_I-218 (Done 4 Des 2026 — Parent: BSN_I-10)
> * **Overview**: Pada form Input Aset Baru langkah pertama, saat memilih mitra pengembang seperti PT Griya Nusantara Jaya, ringkasan info Wilayah dan Segmen di bawah dropdown masih menampilkan tanda strip (`-`). Padahal data wilayah dan segmen pengembang tersebut sudah terdaftar di sistem.
> * **Expected**: Kolom Wilayah dan Segmen pada ringkasan developer tampil terisi sesuai data profil pengembang
> * **Actual**: Kolom Wilayah dan Segmen tampil tanda strip (`Wilayah: - • Segmen: -`) meskipun Kode dan NPWP tampil normal
> * **Evidence Awal**:
>   * Info Developer Wilayah & Segmen Strip (`12`): `evidence_01_internal_info_dev_strip_redbox.png` (file lokal di folder issue `Internal/Stock Management/Aset Baru/12 - Info Wilayah dan Segmen Developer Masih Tampil Strip pada Form Input`, diupload inline ke Huly)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * Retest 4 Des 2026: Done — Saat memilih developer di form Input Aset Baru (One Prime), ringkasan Wilayah (JAWA BARAT) dan Segmen (Subsidi) sudah tampil sesuai profil developer.
<br>

### 🐞 [BUG] | Label Segmen Tampilkan Nilai Boolean Mentah dan Beda dengan Portal External

> * **Menu**: Stock Management → Aset Baru
> * **Status**: Done
> * **Huly**: BSN_I-219 (Done 4 Des 2026 — Parent: BSN_I-10)
> * **Overview**: Pada tabel Aset Baru Internal, beberapa aset masih menampilkan teks mentah `true` atau `false` di kolom SPESIFIKASI & SEGMEN alih-alih Subsidi atau Non Subsidi. Selain itu, data aset seperti BSNS-10001 terbaca SUBSIDI di daftar External tetapi tampil Non Subsidi di halaman Bandingkan, serta alamat JKHS-10003 berbeda antara Internal dan External.
> * **Expected**: Seluruh aset menampilkan label Subsidi atau Non Subsidi dengan rapi, serta data segmen dan alamat seragam di Internal maupun External
> * **Actual**: Tabel Internal masih menampilkan `true` (`BSNS-10001`, `BSNS-10003`) dan `false` (`JPMS-10013` dkk.), status subsidi `BSNS-10001` berbeda antar halaman External, dan alamat `JKHS-10003` tidak sama
> * **Evidence Awal**:
>   * Label Segmen Boolean Mentah (`13`): `evidence_01_internal_segmen_true_redbox.png` (file lokal di folder issue `Internal/Stock Management/Aset Baru/13 - Label Segmen Tampilkan Nilai Boolean Mentah dan Beda dengan Portal External`, diupload inline ke Huly)
> * **Bukti Retest (Done)**:
>   * `retest_done_2026-12-04.png` (file lokal di folder issue `13 - Label Segmen Tampilkan Nilai Boolean Mentah dan Beda dengan Portal External`)
> * **Catatan Retest**:
>   * Retest 4 Des 2026: Done — Kolom SPESIFIKASI & SEGMEN di tabel Aset Baru Internal sudah menampilkan label Subsidi atau Non Subsidi (tidak ada lagi true/false).
<br>

### 🐞 [BUG] | Stok Tabel Daftar Aset Tidak Berkurang setelah Tiket Booked dan Proyeksi Salah

> * **Menu**: Stock Management → Aset Baru
> * **Status**: Open
> * **Huly**: **BSN_I-225** (Parent: BSN_I-10)
> * **Overview**: (1) Setelah tiket peminatan nasabah berstatus Booked, angka stok dan terjual pada tabel Aset Baru (BSNS-10004: 10 Stok · 2 Terjual) serta kartu STOK UNIT TERSEDIA (680 Unit Total) tidak ikut berkurang, padahal sisa stok sebenarnya sudah menjadi 9 Unit. (2) Di panel Pengurangan Unit Terjual halaman detail, Proyeksi Sisa Stok tetap menampilkan 9 Unit saat Jumlah Pengurangan diisi 1 Unit. Harusnya: Stok di tabel daftar, kartu atas, dan Proyeksi Sisa Stok langsung terpotong akurat.
> * **Expected**: Stok pada kolom JUMLAH UNIT, kartu STOK UNIT TERSEDIA, dan Proyeksi Sisa Stok berkurang otomatis mengikuti transaksi Booked dan jumlah pengurangan
> * **Actual**: Tabel daftar tetap menampilkan 10 Stok · 2 Terjual dan kartu 680 Unit Total, sementara Proyeksi Sisa Stok tetap 9 Unit saat Jumlah Pengurangan bernilai 1
> * **Evidence Awal**:
>   * Tabel & Kartu Stok Tetap (`14`): `evidence_01_tabel_stok_tetap_redbox.png` (file lokal di folder issue `Internal/Stock Management/Aset Baru/14 - Stok Tabel Daftar Aset Tidak Berkurang setelah Tiket Booked dan Proyeksi Salah`, siap upload inline Huly)
>   * Proyeksi Sisa Stok Salah (`14`): `evidence_02_proyeksi_stok_salah_redbox.png` (file lokal di folder issue `Internal/Stock Management/Aset Baru/14 - Stok Tabel Daftar Aset Tidak Berkurang setelah Tiket Booked dan Proyeksi Salah`, siap upload inline Huly)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -
<br>

### 🐞 [BUG] | Status Publish Tetap Aktif dan Aset Tidak Masuk Sold Out saat Stok Nol

> * **Menu**: Stock Management → Aset Baru & Sold out Aset
> * **Status**: Open
> * **Huly**: **BSN_I-226** (Parent: BSN_I-10, Linked: HULY-156)
> * **Overview**: (1) Saat seluruh unit habis (0 Stok · 2 Terjual, 0% Stok), sakelar STATUS PUBLISH pada daftar Aset Baru (JPMS-10014) tetap Aktif (Published) dan tidak nonaktif otomatis. (2) Aset baru yang stoknya sudah habis tidak muncul di menu Sold out Aset (masih hanya menampilkan 3 aset lelang lama). Harusnya: Saat stok menyentuh 0, status publish otomatis nonaktif dan aset berpindah ke daftar Sold out Aset.
> * **Expected**: Status Publish otomatis nonaktif saat stok 0 dan aset tampil pada menu Sold out Aset
> * **Actual**: JPMS-10014 tetap berstatus Aktif (Published) dengan 0 Stok dan menu Sold out Aset tidak menampilkannya
> * **Evidence Awal**:
>   * Publish Tetap Aktif di Stok 0 (`15`): `evidence_01_publish_aktif_stok_nol_redbox.png` (file lokal di folder issue `Internal/Stock Management/Aset Baru/15 - Status Publish Tetap Aktif dan Aset Tidak Masuk Sold Out saat Stok Nol`, siap upload inline Huly)
>   * Sold Out Aset Kosong (`15`): `evidence_02_sold_out_aset_kosong_redbox.png` (file lokal di folder issue `Internal/Stock Management/Aset Baru/15 - Status Publish Tetap Aktif dan Aset Tidak Masuk Sold Out saat Stok Nol`, siap upload inline Huly)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -
<br>

### 🐞 [BUG] | Value pada Kolom Spesifikasi Unit dan Jumlah Unit di Menu Approval Aset Baru Belum Tampil

> * **Menu**: Stock Management → Approval Aset Baru (Tab Pengajuan Masuk)
> * **Status**: Done
> * **Huly**: BSN_I-171 (sudah diinput ke Huly & Done)
> * **Overview**: Di daftar Approval Aset Baru, kolom SPESIFIKASI UNIT dan JUMLAH UNIT isinya hanya tanda strip di semua baris. Padahal data aslinya ada, misalnya luas tanah/bangunan dan jumlah unit tampil normal di halaman Aset Baru dan di halaman detail.
> * **Expected**: Kolom SPESIFIKASI UNIT menampilkan LT/LB dan kolom JUMLAH UNIT menampilkan jumlah unit sesuai data aset
> * **Actual**: Kedua kolom tampil tanda strip di seluruh 16 baris antrean
> * **Evidence Awal**:
>   * Kolom Approval Strip: evidence_01_approval_kolom_kosong.png (file lokal di folder issue `Internal/Stock Management/Approval Aset Baru/01`, drag & drop ke Huly)
> * **Bukti Retest (Done)**:
>   * Kolom Spesifikasi & Jumlah Unit (1 Des 2026): [https://files.catbox.moe/3rwaef.png](https://files.catbox.moe/3rwaef.png)
> * **Catatan Retest**:
>   * Kolom `SPESIFIKASI UNIT` dan `JUMLAH UNIT` sudah menampilkan nilai LT/LB dan jumlah unit sesuai data asli (contoh `JPMS-10001`: `LT 100 m² / LB 90 m²`, `34 Unit`).
<br>

### 🐞 [BUG] | Filter pada Menu Approval Aset Baru Menampilkan Hasil Kosong

> * **Menu**: Stock Management → Approval Aset Baru (Tab Pengajuan Masuk)
> * **Status**: Open
> * **Huly**: BSN_I-173 (sudah diinput ke Huly)
> * **Overview**: Filter di menu Approval Aset Baru tidak bisa dipercaya, ada 3 kejadian: (1) Tab "Disetujui" menulis ada 4 pengajuan, tapi saat diklik daftarnya kosong, (2) Filter tipe "Rumah" hasilnya kosong, padahal semua 16 pengajuan tipenya Rumah, (3) Pencarian di tab Pengajuan ikut mengubah angka di tab Pengurangan Unit dari 2 menjadi 0, padahal tab itu tidak sedang diutak-atik.
> * **Expected**: Tab Disetujui menampilkan 4 pengajuan, filter Rumah menampilkan 16 pengajuan, dan pencarian di tab Pengajuan tidak mengubah angka tab Pengurangan Unit
> * **Actual**: Tab Disetujui dan filter Rumah menghasilkan 0 baris, pencarian "JPMS" mengubah angka tab Pengurangan Unit dari 2 menjadi 0, dan tombol Reset tidak membersihkan tab status yang aktif
> * **Evidence Awal**:
>   * Tab Disetujui Kosong: evidence_01_chip_disetujui.png (file lokal di folder issue `Internal/Stock Management/Approval Aset Baru/02`, drag & drop ke Huly)
>   * Filter Rumah Kosong: evidence_02_filter_tipe_aset.png (file lokal di folder issue yang sama, drag & drop ke Huly)
>   * Search Bocor Antar Tab: evidence_03_search_bocor_antar_tab.png (file lokal di folder issue yang sama, drag & drop ke Huly)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -
<br>

### 🐞 [BUG] | File Bukti pada Approval Pengurangan Unit Tidak Bisa Dibuka

> * **Menu**: Stock Management → Approval Aset Baru (Tab Pengurangan Unit)
> * **Status**: Done
> * **Huly**: BSN_I-174 (sudah diinput ke Huly & Done)
> * **Overview**: Di tab Approval Pengurangan Unit, file bukti penjualan (SPR/kuitansi) hanya tampil sebagai nama file biasa yang tidak bisa diklik, dan tidak ada tombol untuk melihat detailnya. Jadi reviewer tidak bisa membuka bukti sama sekali, tapi tetap harus memilih Setujui atau Tolak.
> * **Expected**: Nama file bukti dapat diklik untuk dibuka/diunduh, atau tersedia tombol Detail untuk memeriksa bukti sebelum memutuskan
> * **Actual**: Nama file hanya teks mati dan tidak ada tombol Detail; satu-satunya aksi pada baris adalah Setujui dan Tolak
> * **Evidence Awal**:
>   * Bukti Pengurangan Teks Mati: evidence_01_bukti_pengurangan.png (file lokal di folder issue `Internal/Stock Management/Approval Aset Baru/03`, drag & drop ke Huly)
> * **Bukti Retest (Done)**:
>   * Preview File Bukti PDF (1 Des 2026): [https://files.catbox.moe/mkrmhg.png](https://files.catbox.moe/mkrmhg.png)
> * **Catatan Retest**:
>   * Nama file bukti pada tab `Approval Pengurangan Unit` sudah bisa diklik dan membuka modal pratinjau PDF (`Bukti Pengesahan`) beserta tombol `Buka di Tab Baru`.
<br>

### 🐞 [BUG] | Kolom Spesifikasi Unit Masih Tampilkan Strip pada Pengajuan Baru

> * **Menu**: Stock Management → Approval Aset Baru
> * **Status**: Done
> * **Huly**: BSN_I-212 (Done 4 Des 2026 — Parent: BSN_I-19)
> * **Overview**: Di daftar Approval Aset Baru, kolom Spesifikasi Unit untuk pengajuan baru masih tampil `LT - / LB -` dan label segmennya tidak muncul. Padahal di menu Aset Baru dan halaman detail, luas tanah, luas bangunan, serta segmennya sudah terisi lengkap.
> * **Expected**: Kolom Spesifikasi Unit pada Approval Aset Baru menampilkan nilai LT, LB, dan label segmen sesuai data asli yang tersimpan di Aset Baru
> * **Actual**: Pengajuan baru di Approval Aset Baru menampilkan `LT - / LB -` tanpa label segmen, meskipun di Aset Baru nilainya tampil lengkap (`LT 72 m² / LB 36 m²`, `LT 90 m² / LB 45 m²`, `LT 96 m² / LB 36 m²`)
> * **Evidence Awal**:
>   * Approval Aset Baru LT/LB Strip (`04`): `evidence_01_approval_lt_lb_strip_redbox.png` (file lokal di folder issue `Internal/Stock Management/Approval Aset Baru/04 - Kolom Spesifikasi Unit Masih Tampilkan Strip pada Pengajuan Baru`, diupload inline ke Huly)
>   * Pembanding Menu Aset Baru Terisi (`04`): `evidence_02_aset_baru_lt_lb_terisi_redbox.png` (file lokal di folder issue `Internal/Stock Management/Approval Aset Baru/04 - Kolom Spesifikasi Unit Masih Tampilkan Strip pada Pengajuan Baru`, diupload inline ke Huly)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * Retest 4 Des 2026: Done — Kolom Spesifikasi Unit di Approval Aset Baru (termasuk tab Menunggu Verifikasi) sudah menampilkan LT, LB, kamar, lantai, dan label segmen.
<br>

### 🐞 [BUG] | Tidak Bisa Melakukan Reject Pengajuan Pengurangan Unit

> * **Menu**: Stock Management → Approval Aset Baru (Tab Approval Pengurangan Stok)
> * **Status**: Approved Dani (Hold Huly)
> * **Huly**: BSN_I-227 — DIHAPUS sementara dari Huly 4 Des 2026 atas arahan Dani (Parent: BSN_I-19, sudah di-approve untuk kelompok Pengurangan Unit)
> * **Overview**: (1) Menolak pengajuan pengurangan unit pada modal Tolak pengurangan unit? gagal disimpan meskipun alasan penolakan sudah diisi lengkap. (2) Keterangan Stok sisa pada baris riwayat yang sudah disetujui (BSNS-10004) ikut berubah menjadi Stok sisa: 9 Unit (dari 9), mengikuti stok terbaru bukan sisa stok saat pengajuan diproses. Harusnya: Aksi penolakan berhasil menyimpan alasan dan memindahkan status ke Butuh Revisi / Ditolak, serta riwayat menyimpan angka sisa stok tetap.
> * **Expected**: Penolakan tersimpan dengan alasan valid dan pindah ke Butuh Revisi / Ditolak, serta Stok sisa riwayat tetap sesuai kondisi saat diproses
> * **Actual**: Klik Tolak Permohonan gagal menyimpan meski alasan terisi, dan Stok sisa pada riwayat BSNS-10004 ikut berubah menjadi 9 Unit (dari 9)
> * **Evidence Awal**:
>   * Gagal Tolak & Sisa Stok Berubah (`05`): `evidence_01_tolak_pengurangan_redbox.png` (file lokal di folder issue `Internal/Stock Management/Approval Aset Baru/05 - Aksi Tolak Pengurangan Unit Gagal Simpan dan Info Sisa Stok Berubah`, siap upload inline Huly)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -
<br>

### 🐞 [BUG] | Tiket Tidak Terbentuk setelah Lead Ditindaklanjuti

> * **Menu**: Stock Management → Tiket Aset Baru
> * **Status**: Open
> * **Huly**: BSN_I-182 — DIHAPUS dari Huly 25 Nov 2026 atas arahan Muhammad, karena tiket lead tes akhirnya terbentuk (25 Nov 2026 pukul 11:53); issue tidak dilanjutkan
> * **Overview**: Lead tes #ENT-01m8-8153 yang sudah ditindaklanjuti dan berstatus Terverifikasi tidak membentuk tiket di Tiket Aset Baru, baik di Board, Tabel, maupun pencarian.
> * **Expected**: Setelah lead Terverifikasi, tiket terbentuk otomatis di Tiket Aset Baru dan lead dapat diproses ke tahap berikutnya
> * **Actual**: Tidak ada tiket untuk lead tes di Board, Tabel, maupun pencarian Tiket Aset Baru
> * **Evidence Awal**:
>   * Tiket Tidak Terbentuk: evidence_01_tiket-tidak-terbentuk_redbox.png (file lokal di folder issue `Internal/Stock Management/Tiket Aset Baru/01`, drag & drop ke Huly)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -
<br>

### 🐞 [BUG] | Nomor Tiket Duplikat pada Dua Lead Berbeda

> * **Menu**: Stock Management → Tiket Aset Baru
> * **Status**: Open
> * **Huly**: BSN_I-183 — DIHAPUS dari Huly 25 Nov 2026 atas arahan Muhammad
> * **Overview**: Lead tes #ENT-01m8-8153 dan lead Elina sama-sama menampilkan nomor tiket #TKT-2024-0891. Tahun pada nomor tiket adalah 2024, padahal lead dibuat tahun 2026.
> * **Expected**: Setiap lead / tiket memiliki nomor tiket unik yang berbeda, dengan tahun sesuai tahun pembuatan
> * **Actual**: Kedua lead menampilkan nomor tiket yang sama: #TKT-2024-0891
> * **Evidence Awal**:
>   * Nomor Tiket Duplikat: evidence_02_nomor-tiket-duplikat_redbox.png (file lokal di folder issue `Internal/Stock Management/Tiket Aset Baru/02`, drag & drop ke Huly)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -
<br>

### 🐞 [BUG] | Kolom Nomor Tiket Menampilkan ID Lead dan Card VOA Menampilkan Rp0

> * **Menu**: Stock Management → Tiket Aset Baru
> * **Status**: Open
> * **Huly**: BSN_I-184 — DIHAPUS dari Huly 25 Nov 2026 atas arahan Muhammad
> * **Overview**: Kolom Nomor Tiket pada tabel Tiket menampilkan ENT-01m7-2727, yaitu ID lead Elina, bukan nomor tiket. Card VOA Nilai Tiket Aset Baru menampilkan Rp0, padahal ada tiket Elina senilai Rp300.000.000 yang sedang tahap Proses.
> * **Expected**: Kolom Nomor Tiket menampilkan nomor tiket (format #TKT-...) dan card VOA menampilkan total nilai tiket aktif (Rp300.000.000)
> * **Actual**: Kolom Nomor Tiket menampilkan ID lead ENT-01m7-2727 dan card VOA menampilkan Rp0
> * **Evidence Awal**:
>   * Nomor Tiket ID Lead: evidence_08_nomor-tiket-id-lead-voa-nol_redbox.png (file lokal di folder issue `Internal/Stock Management/Tiket Aset Baru/03`, drag & drop ke Huly)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * Retest 3 Des 2026: Nilai Tiket VoA kini sudah tampil & bertambah saat Booked (bukan Rp0 lagi), namun kolom Nomor Tiket masih memakai ID Lead (ENT-...) dan persentase MoM VoA salah (dilanjutkan di `Tiket Aset Baru / 05`).
<br>

> * **Menu**: Stock Management → Leads Aset Baru
> * **Status**: Open
> * **Overview**: Nilai simulasi DP dan angsuran pada drawer Leads sama untuk harga aset yang berbeda: lead tes (aset Rp500.000.000) dan lead Elina (aset Rp300.000.000) sama-sama tampil DP Rp85.000.000 dan angsuran Rp6.380.000/bln. Nilai yang benar untuk lead tes: DP 10% x Rp500.000.000 = Rp50.000.000; sebagai pembanding, detail tiket Elina menampilkan angka yang benar (DP Rp30.000.000).
> * **Expected**: DP tampil 10% dari harga aset masing-masing lead (lead tes Rp50.000.000, Elina Rp30.000.000) dan angsuran dihitung dari plafon serta tenor lead tersebut
> * **Actual**: Kedua lead menampilkan DP Rp85.000.000 dan angsuran Rp6.380.000/bln yang sama persis
> * **Evidence Awal**:
>   * Simulasi DP Sama: evidence_03_simulasi-dp-dummy_redbox.png (file lokal di folder issue `Internal/Stock Management/Leads Aset Baru/01`, drag & drop ke Huly)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * Retest 3 Des 2026: Masih gagal — drawer Leads untuk aset BSNS-10004 (Rp750jt) tetap menampilkan DP Rp85.000.000 dan angsuran Rp6.380.000/bln.
<br>

### 🐞 [BUG] | Card Perlu Tindak Lanjut Tidak Berubah setelah Tindak Lanjut Disimpan (BSN_I-186)

> * **Menu**: Stock Management → Leads Aset Baru
> * **Status**: Open
> * **Overview**: Setelah tindak lanjut lead tes disimpan, tab berubah benar menjadi Tindak Lanjut 2 / Terverifikasi 2, tapi card Perlu Tindak Lanjut tetap menampilkan 4 dengan keterangan "2 SLA Kritis" (harusnya 2). Card juga tidak berubah saat filter dipakai: tetap 4 walaupun hasil filter 0 lead.
> * **Expected**: Card Perlu Tindak Lanjut ikut berubah mengikuti data terbaru (menjadi 2, sama seperti tab Tindak Lanjut)
> * **Actual**: Card tetap menampilkan 4 ("2 SLA Kritis") setelah tindak lanjut disimpan, dan tetap 4 saat hasil filter 0 lead
> * **Evidence Awal**:
>   * Card Tidak Berubah: evidence_04_kartu-tindak-lanjut-tidak-update_redbox.png (file lokal di folder issue `Internal/Stock Management/Leads Aset Baru/02`, drag & drop ke Huly)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * Retest 3 Des 2026: Jumlah global pada card Perlu Tindak Lanjut kini ikut berubah mengikuti tindak lanjut (10 → 9), namun tetap menampilkan angka global (9) saat filter Primary Main menyaring tabel ke 2 baris.
<br>

### 🐞 [BUG] | Sorting pada Tabel Leads Hanya Berfungsi di 2 Kolom

> * **Menu**: Stock Management → Leads Aset Baru
> * **Status**: Open
> * **Huly**: BSN_I-187 — DIHAPUS dari Huly 25 Nov 2026 atas arahan Muhammad
> * **Overview**: Sorting pada tabel Leads hanya tersedia di 2 kolom: ID Pesanan dan Kode Asset. Kolom Peminat, Waktu Peminatan, dan Status Lead tidak memiliki kontrol sorting.
> * **Expected**: Kolom Peminat, Waktu Peminatan, dan Status Lead memiliki kontrol sorting seperti kolom ID Pesanan dan Kode Asset
> * **Actual**: Sorting hanya ada di kolom ID Pesanan dan Kode Asset; tiga kolom lain tidak memiliki kontrol sorting
> * **Evidence Awal**:
>   * Sorting Terbatas: evidence_06_sorting-terbatas_redbox.png (file lokal di folder issue `Internal/Stock Management/Leads Aset Baru/03`, drag & drop ke Huly)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * Retest 3 Des 2026: Masih sama — hanya kolom ID Pesanan dan Kode Asset yang bisa sortir (`NO`, `Peminat`, `Waktu Peminatan`, `Status Lead` tidak berfungsi).
<br>

### 🐞 [BUG] | Opsi Batal atau Tidak Memenuhi di Tindak Lanjut Tetap Membentuk Tiket Baru

> * **Menu**: Stock Management → Leads Aset Baru
> * **Status**: Open
> * **Huly**: **BSN_I-228**
> * **Overview**: (1) Setelah Lead (#ENT-01m8-3641) ditindaklanjuti memilih Batal / Tidak Memenuhi lalu disimpan, header drawer justru menampilkan Sudah Ditindaklanjuti dan Tervalidasi BSN beserta #TKT-2024-0891; (2) Jumlah pada tab Terverifikasi naik (2), bukan masuk ke tab Batal; (3) Data tabel ikut terverifikasi & tertimpa nama peminat baru; (4) Muncul tombol Lihat di Tiket Leads karena tiket aktif ikut terbentuk. Harusnya: Memilih Batal / Tidak Memenuhi memindahkan Lead ke Batal tanpa membuat tiket baru.
> * **Expected**: Lead berpindah ke tab/status Batal tanpa naik ke Terverifikasi dan tanpa membentuk tiket baru di Ticket Aset Baru
> * **Actual**: Tab Terverifikasi bertambah, header drawer bertuliskan Tervalidasi BSN, dan tiket aktif baru tetap terbentuk di Ticket Aset Baru
> * **Evidence Awal**:
>   * Opsi Batal Jadi Terverifikasi (`04`): `evidence_01_leads_batal_jadi_terverifikasi_redbox.png` (file lokal di folder issue `Internal/Stock Management/Leads Aset Baru/04 - Opsi Batal atau Tidak Memenuhi Tetap Naik ke Terverifikasi dan Membentuk Tiket`, siap upload inline Huly)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -
<br>

### 🐞 [BUG] | Input Peminat Checkout Menimpa Data Lama dan Ubah PIC Gagal Tersimpan

> * **Menu**: Stock Management → Leads Aset Baru
> * **Status**: Open
> * **Huly**: **BSN_I-230** (parent `BSN_I-22`)
> * **Overview**: (1–2) Mengisi nama peminat baru saat pengajuan pada akun nasabah yang sama menimpa seluruh nama, nomor WhatsApp, dan alamat pada riwayat Lead lama (#ENT-01m8-4967); (3) Drawer Leads tetap memakai DP contoh Rp85.000.000, serta ubah PIC ke Terasrumah Admin kembali ke User BSN setelah muat ulang; (4–5) Filter Primary Main (2 data) tetap bertuliskan Menampilkan 10 dari 2 total leads dan 4 kolom tabel belum bisa sortir. Harusnya: Data peminat tersimpan per transaksi, Ubah PIC tersimpan permanen, pagination akurat, dan seluruh kolom utama dapat disortir.
> * **Expected**: Biodata peminat terpisah per transaksi, Ubah PIC tersimpan sebagai Terasrumah Admin, pagination tampil 2 dari 2 total leads, dan semua kolom utama bisa sortir
> * **Actual**: Riwayat peminat lama tertimpa pengajuan baru, PIC tetap User BSN setelah muat ulang, pagination tertulis Menampilkan 10 dari 2 total leads, dan 4 kolom belum sortir
> * **Evidence Awal**:
>   * Leads Tertimpa & Drawer (`05`): `evidence_01_leads_overwrite_drawer_redbox.png` (file lokal di folder issue `Internal/Stock Management/Leads Aset Baru/05 - Input Peminat Checkout Menimpa Data Lama dan Ubah PIC Gagal Tersimpan`, siap upload inline Huly)
>   * Pagination & Header Kolom (`05`): `evidence_02_leads_pagination_filter_redbox.png` (file lokal di folder issue `Internal/Stock Management/Leads Aset Baru/05 - Input Peminat Checkout Menimpa Data Lama dan Ubah PIC Gagal Tersimpan`, siap upload inline Huly)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -
<br>

### 🐞 [BUG] | Judul Transaksi Memakai AUTO-QA, Nama Pemohon Beda, dan Checklist Berkas Tanpa Aksi

> * **Menu**: Stock Management → Tiket Aset Baru
> * **Status**: Open
> * **Huly**: **BSN_I-231** (parent `BSN_I-24`)
> * **Overview**: (1) Setelah Lead nasabah (Rama Aditya Pratama) menjadi tiket (#ENT-01m8-4967), judul detail tiket memakai [AUTO-QA] Test Peminatan; (2) Data Pemohon KTP menampilkan Dewi Kartika Sari dari pengajuan lain; (3) Checklist Berkas Awal hanya tampil 0 dari 1 Siap (Pending) tanpa berkas nasabah dan tanpa tombol verifikasi; (4) PIC ASET BSN menampilkan sub-label PIC Tiket "-". Harusnya: Judul dan Data Pemohon sesuai pemohon asli, berkas nasabah lengkap dengan aksi verifikasi, dan PIC Tiket terisi.
> * **Expected**: Judul tiket dan Data Pemohon cocok dengan pemohon asli, berkas nasabah tampil dengan tombol verifikasi, dan PIC Tiket terisi sesuai penanggung jawab
> * **Actual**: Judul tiket tampil [AUTO-QA] Test Peminatan, Data Pemohon tampil Dewi Kartika Sari, Checklist hanya 1 file Pending tanpa tombol aksi, dan PIC Tiket "-"
> * **Evidence Awal**:
>   * Detail Tiket Nama & Checklist (`04`): `evidence_01_tiket_nama_checklist_redbox.png` (file lokal di folder issue `Internal/Stock Management/Tiket Aset Baru/04 - Judul Transaksi Memakai AUTO-QA, Nama Pemohon Beda, dan Checklist Berkas Tanpa Aksi`, siap upload inline Huly)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -
<br>

### 🐞 [BUG] | Perpindahan Card Board Kembali Setelah Reload dan Hitungan Persentase VoA Salah

> * **Menu**: Stock Management → Tiket Aset Baru
> * **Status**: Open
> * **Huly**: **BSN_I-232** (parent `BSN_I-24`)
> * **Overview**: (1) Card Nilai Tiket VoA Desember 2026 (Rp.1.800.000.000 vs November Rp.8.740.000.000) menulis persentase -17,08% (seharusnya -79,41%); (2) Tombol tambah tiket berlabel + Create Leads mengarah ke Buat Tiket Aset Baru (syarat 0/11 berkas vs 0/10 di External); (3) Avatar PIC card Board rusak dan hasil pindah card via geser kembali ke kolom asal setelah dimuat ulang. Harusnya: Persentase VoA akurat, label tombol sesuai, avatar tampil normal, dan drag-and-drop Board tersimpan permanen.
> * **Expected**: Persentase VoA -79,41%, label tombol Create Tiket, avatar PIC tampil normal, dan posisi card Board tersimpan setelah reload
> * **Actual**: Persentase VoA tampil -17,08%, tombol berlabel + Create Leads, avatar broken image, dan posisi card Board kembali ke kolom asal setelah reload
> * **Evidence Awal**:
>   * VoA, Create Leads & Avatar Board (`05`): `evidence_01_tiket_board_voa_create_leads_redbox.png` (file lokal di folder issue `Internal/Stock Management/Tiket Aset Baru/05 - Perpindahan Card Board Kembali Setelah Reload dan Hitungan Persentase VoA Salah`, siap upload inline Huly)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -
<br>

### 🐞 [BUG] | Transaksi Tetap Lolos saat Stok Unit Habis dan Total Terjual Melebihi Kuota

> * **Menu**: Stock Management → Tiket Aset Baru
> * **Status**: Open
> * **Huly**: **BSN_I-233** (parent `BSN_I-24`)
> * **Overview**: (1) Total penjualan unit BSNS-10009 menembus 3 Unit (1 tiket BSN + 2 penjualan manual) dari total rilis 2 Unit, dan pengajuan nasabah pada unit stok 0 (JPMS-10014) tetap lolos hingga Booked (3/2 terjual). (2) Saat sisa stok BSNS-10009 sudah 0 Unit akibat tiket #ENT-01m8-7478 dan Blok M-01, persetujuan pengurangan manual Blok M-02 tetap lolos. (3) Modal Pilih Unit Properti pada Buat Tiket Aset Baru masih menampilkan unit stok 0 (BSNS-10008, BSNS-10007, BSNS-10006, JPMS-10014), dan pengajuan pasca-stok-nol di BSNS-10006 lolos hingga Akad. Harusnya: Sistem memblokir pengajuan tiket baru maupun persetujuan pengurangan manual saat sisa stok unit sudah 0.
> * **Expected**: Pengajuan tiket baru dan persetujuan pengurangan manual diblokir otomatis saat sisa stok unit sudah 0 sehingga total terjual tidak melebihi total rilis
> * **Actual**: Persetujuan Blok M-02 lolos di sisa stok 0 (BSNS-10009 terjual 3 dari 2 rilis), JPMS-10014 stok 0 tembus Booked, dan modal Pilih Unit Properti tetap memuat unit stok 0
> * **Evidence Awal**:
>   * Oversell 3/2 BSNS-10009 (`06`): `evidence_01_bsns10009_oversold_redbox.png` (file lokal di folder issue `Internal/Stock Management/Tiket Aset Baru/06 - Transaksi Tetap Lolos saat Stok Unit Habis dan Total Terjual Melebihi Kuota`, siap upload inline Huly)
>   * Pilih Unit Stok 0 (`06`): `evidence_02_pilih_unit_stok_nol_redbox.png` (file lokal di folder issue `Internal/Stock Management/Tiket Aset Baru/06 - Transaksi Tetap Lolos saat Stok Unit Habis dan Total Terjual Melebihi Kuota`, siap upload inline Huly)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -
<br>

---

## 🐞 Bug Report / Isu Temuan

### 🐞 [BUG] | Gagal Logout Akun dan Muncul Halaman Error

> * **Menu**: Authentication → Logout
> * **Status**: Open
> * **Deskripsi**: Saat user menekan button Keluar pada dropdown profil di pojok kanan atas, proses logout gagal diproses.
> * **Expected**: Sistem berhasil membersihkan session login user dan mengarahkan kembali ke halaman Login.
> * **Actual**: Sistem mengarahkan user ke halaman error dengan pesan "Permintaan Tidak Dapat Diproses" dan user gagal logout.
> * **Evidence Awal**:
>   * Button Keluar: [https://files.catbox.moe/ujkwhl.png](https://files.catbox.moe/ujkwhl.png)
>   * Halaman Error: [https://files.catbox.moe/mbunqm.png](https://files.catbox.moe/mbunqm.png)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -

<br>

### 🐞 [BUG] | Button Masuk dengan Akun Lain Tidak Berfungsi

> * **Menu**: Authentication → Login
> * **Status**: Open
> * **Deskripsi**: Saat user berada di halaman Konfirmasi Identitas dan menekan button Masuk dengan akun lain, tidak ada respons apa pun dari sistem.
> * **Expected**: Sistem mengarahkan user kembali ke form login awal untuk memasukkan email atau akun yang berbeda.
> * **Actual**: Button Masuk dengan akun lain tidak berfungsi saat ditekan dan user tetap tertahan di halaman Konfirmasi Identitas.
> * **Evidence Awal**:
>   * Button Masuk Akun Lain: [https://files.catbox.moe/n4w7iw.png](https://files.catbox.moe/n4w7iw.png)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -

<br>

### 🐞 [BUG] | Gagal Menambah Role Baru Muncul Error 415

> * **Menu**: User Management → Role
> * **Status**: Open
> * **Deskripsi**: Saat user mengisi form modal Tambah Role dan menekan button Tambah, proses simpan gagal diproses oleh sistem.
> * **Expected**: Data role baru berhasil ditambahkan dan langsung terdaftar pada list Daftar Role.
> * **Actual**: Muncul toast error "Gagal menambah role" dengan keterangan "code=415, message=Unsupported Media Type" dan data role baru tidak tersimpan.
> * **Evidence Awal**:
>   * Toast Error Tambah Role: [https://files.catbox.moe/y85oza.png](https://files.catbox.moe/y85oza.png)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -

<br>

### 🐞 [BUG] | Gagal Menghapus Role Muncul Toast Error

> * **Menu**: User Management → Role
> * **Status**: Open
> * **Deskripsi**: Saat user menekan icon hapus pada salah satu data role dan mengonfirmasi dengan button Ya, Hapus, proses penghapusan gagal diproses sistem.
> * **Expected**: Data role berhasil dihapus dan otomatis terhapus dari list Daftar Role.
> * **Actual**: Muncul toast error "Gagal menghapus role" dengan pesan "Oops something went wrong, Contact Developer for the issue" dan data role tetap ada di list.
> * **Evidence Awal**:
>   * Modal Konfirmasi Hapus: [https://files.catbox.moe/a2dlfq.png](https://files.catbox.moe/a2dlfq.png)
>   * Toast Error Hapus: [https://files.catbox.moe/ypdpob.png](https://files.catbox.moe/ypdpob.png)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -

<br>

### 🐞 [BUG] | Gagal Menyimpan Aksi Role Muncul Error 415

> * **Menu**: User Management → Role
> * **Status**: Open
> * **Deskripsi**: Saat user memilih checkbox pada bagian Aksi Umum Role dan menekan button Simpan Aksi, proses penyimpanan gagal diproses sistem.
> * **Expected**: Pengaturan aksi umum role berhasil disimpan dan sistem memunculkan toast konfirmasi sukses.
> * **Actual**: Muncul toast error "Gagal menyimpan aksi role" dengan pesan "code=415, message=Unsupported Media Type" dan data aksi tidak tersimpan.
> * **Evidence Awal**:
>   * Toast Error Simpan Aksi Role: [https://files.catbox.moe/x29f8c.png](https://files.catbox.moe/x29f8c.png)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -

<br>

### 🐞 [BUG] | Gagal Mengubah Role Muncul Error 415

> * **Menu**: User Management → Role
> * **Status**: Open
> * **Deskripsi**: Saat user mengedit data role pada modal Ubah Role dan menekan button Simpan, proses pembaruan data gagal diproses sistem.
> * **Expected**: Perubahan data role berhasil diperbarui dan tersimpan pada list Daftar Role.
> * **Actual**: Muncul toast error "Gagal mengubah role" dengan pesan "code=415, message=Unsupported Media Type" dan data role tidak ter-update.
> * **Evidence Awal**:
>   * Toast Error Ubah Role: [https://files.catbox.moe/c6n1h7.png](https://files.catbox.moe/c6n1h7.png)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -

<br>

### 🐞 [BUG] | Dropdown Kantor pada Form Tambah User Kosong

> * **Menu**: User Management → User
> * **Status**: Done
> * **Deskripsi**: Saat user mengisi form tambah user dan membuka dropdown Kantor, opsi daftar kantor tidak muncul dan hanya menampilkan status "No data".
> * **Expected**: Dropdown Kantor menampilkan seluruh daftar kantor cabang yang aktif dan dapat dipilih oleh user.
> * **Actual**: Dropdown Kantor kosong dan hanya menampilkan "No data", sehingga proses submit data user tidak dapat diselesaikan.
> * **Evidence Awal**:
>   * Dropdown Kantor No Data: [https://files.catbox.moe/u2z6fh.png](https://files.catbox.moe/u2z6fh.png)
> * **Bukti Retest (Done)**:
>   * Dropdown Kantor: [https://files.catbox.moe/s2qycg.png](https://files.catbox.moe/s2qycg.png)
> * **Catatan Retest**:
>   * Dropdown Kantor sudah berhasil menampilkan daftar kantor cabang aktif.

<br>

### 🐞 [BUG] | Button Hapus Tetap Aktif pada Parent Root Kantor

> * **Menu**: Office Management → Office Type
> * **Status**: Open
> * **Deskripsi**: Pada tabel daftar tipe kantor, baris data dengan parent Root (Kantor Pusat) masih memiliki button hapus yang aktif pada kolom Action.
> * **Expected**: Data tipe kantor yang menjadi parent "Root" tidak dapat dihapus (button hapus dinonaktifkan/disabled atau disembunyikan).
> * **Actual**: Button hapus pada baris data parent "Root" tetap tampil aktif dan dapat ditekan oleh user.
> * **Evidence Awal**:
>   * Button Hapus Parent Root: [https://files.catbox.moe/210map.png](https://files.catbox.moe/210map.png)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -

<br>

### 🐞 [BUG] | Button Halaman Utama Gagal Redirect ke Login Internal

> * **Menu**: Authentication → Logout
> * **Status**: Open
> * **Deskripsi**: Saat user berada di halaman auto-logout dan menekan button Halaman Utama, sistem gagal mengarahkan kembali ke form login portal internal.
> * **Expected**: Button Halaman Utama mengarahkan user kembali ke halaman Login Portal Internal BSN.
> * **Actual**: Sistem mengarahkan user ke path URL yang salah dan berujung pada halaman 404 situs publik.
> * **Evidence Awal**:
>   * Button Halaman Utama: [https://files.catbox.moe/p3u8zt.png](https://files.catbox.moe/p3u8zt.png)
>   * Hasil Redirect Error: [https://files.catbox.moe/bgx4u8.png](https://files.catbox.moe/bgx4u8.png)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -

<br>

### 🐞 [BUG] | Dropdown Parent Tipe Kantor Kosong

> * **Menu**: Office Management → Office Type
> * **Status**: Open
> * **Deskripsi**: Saat user mengisi form tambah tipe kantor dan membuka dropdown Parent, daftar pilihan parent tidak muncul dan hanya menampilkan status "No data".
> * **Expected**: Dropdown Parent menampilkan daftar opsi tipe kantor (misal: Root, Kantor Pusat, dll.) yang dapat dipilih sebagai induk hierarki.
> * **Actual**: Dropdown Parent kosong dan hanya menampilkan "No data", sehingga proses penambahan tipe kantor baru terhambat.
> * **Evidence Awal**:
>   * Dropdown Parent No Data: [https://files.catbox.moe/iw6luy.png](https://files.catbox.moe/iw6luy.png)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -

<br>

### 🐞 [BUG] | Filter Pencarian Tipe Kantor Belum Berfungsi

> * **Menu**: Office Management → Office Type
> * **Status**: Open
> * **Deskripsi**: Saat user mengisi parameter pencarian pada bar filter dan menekan button Cari, sistem tidak melakukan penyaringan data pada tabel.
> * **Expected**: Tabel menampilkan daftar tipe kantor yang sesuai dengan kriteria filter yang dimasukkan oleh user.
> * **Actual**: Fitur filter belum berfungsi dan tabel tidak merespons perubahan data pencarian setelah button Cari ditekan.
> * **Evidence Awal**:
>   * Filter Tipe Kantor: [https://files.catbox.moe/cuno1j.png](https://files.catbox.moe/cuno1j.png)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -

<br>

### 🐞 [BUG] | Validasi Konfirmasi Kata Sandi Tidak Hilang meskipun Password Sesuai

> * **Menu**: Authentication → Register Nasabah
> * **Status**: Open
> * **Deskripsi**: Saat user mengisi field Konfirmasi Kata Sandi dengan nilai yang identik dan telah memenuhi seluruh kriteria keamanan, teks peringatan validasi di bawah field tidak hilang.
> * **Expected**: Peringatan validasi otomatis hilang saat input Konfirmasi Kata Sandi sudah cocok dengan Kata Sandi.
> * **Actual**: Pesan "Kata sandi harus terdiri dari huruf besar, huruf kecil, angka, dan karakter khusus." tetap muncul dan tidak berubah meskipun password sudah sesuai.
> * **Evidence Awal**:
>   * Peringatan Validasi Konfirmasi: [https://files.catbox.moe/5dlimo.png](https://files.catbox.moe/5dlimo.png)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -

<br>

### 🐞 [BUG] | Submit Pendaftaran Tidak Menampilkan Notifikasi dan Gagal Redirect ke Login

> * **Menu**: Authentication → Register Nasabah
> * **Status**: Open
> * **Deskripsi**: Saat user menyetujui Syarat & Ketentuan di langkah terakhir dan menekan button Daftar Sekarang, tidak ada notifikasi sukses dan user diarahkan kembali ke halaman pendaftaran.
> * **Expected**: Sistem memunculkan notifikasi/informasi pendaftaran berhasil dan langsung mengarahkan user ke halaman Login.
> * **Actual**: Tidak ada notifikasi sukses yang muncul dan sistem malah me-redirect user kembali ke form pendaftaran awal.
> * **Evidence Awal**:
>   * Button Daftar Sekarang: [https://files.catbox.moe/b00i5x.png](https://files.catbox.moe/b00i5x.png)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -

<br>

### 🐞 [BUG] | Button Masuk dengan Akun Lain Tidak Berfungsi

> * **Menu**: Authentication → Login
> * **Status**: Open
> * **Deskripsi**: Saat user berada di halaman Konfirmasi Identitas dan menekan button Masuk dengan akun lain, tidak ada respons apa pun dari sistem.
> * **Expected**: Sistem mengarahkan user kembali ke halaman/form login awal untuk memasukkan email atau akun lain.
> * **Actual**: Button Masuk dengan akun lain tidak berfungsi saat ditekan dan user tetap tertahan di halaman Konfirmasi Identitas.
> * **Evidence Awal**:
>   * Button Masuk Akun Lain: [https://files.catbox.moe/6nlq0m.png](https://files.catbox.moe/6nlq0m.png)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -

<br>

### 🐞 [BUG] | Klik "Daftar gratis sekarang" Malah Memunculkan Toast Konfirmasi

> * **Menu**: Authentication → Login
> * **Status**: Open
> * **Deskripsi**: Saat user berada di form login dan menekan link button Daftar gratis sekarang, sistem tidak mengarahkan ke form registrasi akun baru.
> * **Expected**: Sistem mengarahkan user ke halaman pendaftaran akun baru (Register).
> * **Actual**: Muncul toast info "Harap konfirmasi tindakan ini dengan memverifikasi bahwa ini benar-benar Kamu" dan user tetap tertahan di halaman login.
> * **Evidence Awal**:
>   * Toast Daftar Gratis Sekarang: [https://files.catbox.moe/av606w.png](https://files.catbox.moe/av606w.png)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -

<br>

### 🐞 [BUG] | Klik Lupa Kata Sandi Malah Diarahkan ke Halaman Sesi

> * **Menu**: Authentication → Login
> * **Status**: Open
> * **Deskripsi**: Saat user berada di form login dan menekan link button Lupa kata sandi?, sistem tidak mengarahkan ke form pemulihan/reset kata sandi akun.
> * **Expected**: Sistem mengarahkan user ke halaman reset kata sandi dengan field input email untuk verifikasi pemulihan akun.
> * **Actual**: Sistem malah mengarahkan user ke halaman sesi auth dengan keterangan "Anda belum masuk ke akun manapun" dan button "Masuk Sekarang".
> * **Evidence Awal**:
>   * Form Login: [https://files.catbox.moe/214j9d.png](https://files.catbox.moe/214j9d.png)
>   * Halaman Sesi: [https://files.catbox.moe/c2vb8i.png](https://files.catbox.moe/c2vb8i.png)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -

<br>

### 🐞 [BUG] | Nama Nasabah pada Header Navbar Belum Muncul

> * **Menu**: Beranda → Header
> * **Status**: Open
> * **Deskripsi**: Saat user nasabah telah berhasil login dan mengakses halaman Beranda, komponen profil akun pada pojok kanan atas header navbar belum memuat identitas nasabah.
> * **Expected**: Header navbar menampilkan inisial avatar serta nama lengkap nasabah yang sedang login.
> * **Actual**: Header navbar belum memuat nama nasabah dan hanya menampilkan karakter strip (-) pada badge lingkaran hijau serta teks label (- v).
> * **Evidence Awal**:
>   * Badge Profil Navbar: [https://files.catbox.moe/8bm9tu.png](https://files.catbox.moe/8bm9tu.png)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -

<br>

### 🐞 [BUG] | Seluruh Tab pada Halaman Profil Nasabah Gagal Memuat Data

> * **Menu**: User Profile → Profile Tabs
> * **Status**: Open
> * **Deskripsi**: Saat user nasabah mengakses halaman profil akun dan berpindah antar tab (Profil, Akun, Daftar Pesanan, Favorit, Notifikasi), seluruh tab gagal memuat konten data.
> * **Expected**: Seluruh tab menu pada halaman profil nasabah dapat diakses dengan lancar dan menampilkan informasi data nasabah dengan normal.
> * **Actual**: Seluruh tab menu gagal memuat data dan menampilkan ilustrasi error "Oops! Terjadi kesalahan saat memuat data".
> * **Evidence Awal**:
>   * Dropdown Navbar Profil: [https://files.catbox.moe/vove9t.png](https://files.catbox.moe/vove9t.png)
>   * Halaman Error Memuat Data: [https://files.catbox.moe/h5am05.png](https://files.catbox.moe/h5am05.png)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -

<br>

### 🐞 [BUG] | Setelah Logout Navbar Profil Tidak Berubah Menjadi Button Masuk

> * **Menu**: Beranda → Header
> * **Status**: Open
> * **Deskripsi**: Saat user nasabah telah melakukan logout dan kembali ke Beranda, komponen header navbar di pojok kanan atas tidak kembali ke status belum login.
> * **Expected**: Header navbar menampilkan button Masuk setelah proses logout selesai.
> * **Actual**: Header navbar tetap menampilkan badge profil ([-] - v) dan tidak berubah menjadi button Masuk.
> * **Evidence Awal**:
>   * Navbar Setelah Logout: [https://files.catbox.moe/09p09q.png](https://files.catbox.moe/09p09q.png)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -

<br>

### 🐞 [BUG] | Validasi Kata Sandi Breached Muncul di Langkah Terakhir dan Melempar User ke Awal

> * **Menu**: Authentication → Register Nasabah
> * **Status**: Catatan / Clarification
> * **Deskripsi**: Saat mendaftar akun nasabah, indikator kata sandi di Langkah 1 valid dan berwarna hijau ("Kuat"). Namun saat menekan button Daftar Sekarang di Langkah 3, sistem menolak pendaftaran dengan pesan pelanggaran data dan melempar user kembali ke Langkah 1.
> * **Expected**: Validasi kata sandi (termasuk deteksi data breach) dievaluasi langsung di Langkah 1 sebelum user melanjutkan ke langkah berikutnya, atau indikator kekuatan kata sandi menampilkan peringatan sejak awal.
> * **Actual**: User berhasil menyelesaikan form hingga Langkah 3, namun gagal submit dengan toast error "Kata sandi ditemukan dalam pelanggaran data dan tidak boleh digunakan lagi" dan otomatis diarahkan kembali ke Langkah 1.
> * **Catatan Tim**: Menunggu klarifikasi tim terkait security policy HaveIBeenPwned (HIBP) / breached password di auth backend dan kesesuaian alur UX di Langkah 1 vs Langkah 3.
> * **Evidence Awal**:
>   * Submit Langkah 3: [https://files.catbox.moe/0eqyh8.png](https://files.catbox.moe/0eqyh8.png)
>   * Error Langkah 1: [https://files.catbox.moe/37o3lw.png](https://files.catbox.moe/37o3lw.png)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -

<br>

### 🐞 [BUG] | Button Daftar dengan Google Stuck Memproses dan Tidak Berfungsi

> * **Menu**: Authentication → Register Nasabah
> * **Status**: Open
> * **Deskripsi**: Saat user berada di halaman pendaftaran akun nasabah langkah 1 dan menekan button Daftar dengan Google, sistem tidak merespons pengalihan ke akun Google.
> * **Expected**: Sistem mengarahkan user ke halaman login/pemilihan akun Google (Google OAuth Sign-In).
> * **Actual**: Button hanya berubah menampilkan status spinner "Memproses" secara terus-menerus (stuck loading) dan tidak terjadi redirect.
> * **Evidence Awal**:
>   * Button Google: [https://files.catbox.moe/96bd6e.png](https://files.catbox.moe/96bd6e.png)
>   * Status Memproses: [https://files.catbox.moe/uzp8ik.png](https://files.catbox.moe/uzp8ik.png)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -

<br>

### 🐞 [BUG] | Tidak Ada Button Navigasi Kembali ke Login pada Halaman Verifikasi OTP

> * **Menu**: Authentication → Login
> * **Status**: Open
> * **Deskripsi**: Saat user berada di halaman verifikasi OTP ("Masukkan Kode Verifikasi"), tidak tersedia button atau navigasi untuk membatalkan proses dan kembali ke form login awal.
> * **Expected**: Halaman verifikasi OTP menyediakan button atau link navigasi Kembali ke Login (atau tombol kembali) agar user dapat mengganti akun jika terjadi salah input email.
> * **Actual**: Halaman hanya menyediakan button Lanjutkan dan Kirim ulang kode tanpa ada opsi navigasi kembali ke login.
> * **Evidence Awal**:
>   * Halaman Verifikasi OTP: [https://files.catbox.moe/ibxwqj.png](https://files.catbox.moe/ibxwqj.png)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -

<br>

### 🐞 [BUG] | Label Banner Login External Masih Tertulis Sistem Portal Internal

> * **Menu**: Authentication → Login
> * **Status**: Catatan / Clarification
> * **Deskripsi**: Saat user mengakses halaman login external (nasabah), teks sub-judul pada banner sebelah kiri masih menampilkan label "Sistem Portal Internal".
> * **Expected**: Banner sebelah kiri menampilkan label yang sesuai dengan portal publik/external nasabah (misalnya "Sistem Portal Nasabah" atau "Portal Lelang BSN").
> * **Actual**: Banner sebelah kiri masih tertulis "Sistem Portal Internal", yang tidak sesuai dengan konteks portal external nasabah.
> * **Catatan Tim**: Menunggu klarifikasi tim apakah teks banner kiri pada portal nasabah/external memang seharusnya 'Sistem Portal Nasabah / External' atau teks 'Sistem Portal Internal' adalah copywriting sementara/salah template.
> * **Evidence Awal**:
>   * Form Login: [https://files.catbox.moe/gmq0kc.png](https://files.catbox.moe/gmq0kc.png)
>   * Konfirmasi Identitas: [https://files.catbox.moe/5hfldp.png](https://files.catbox.moe/5hfldp.png)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -

<br>

### 🐞 [BUG] | Field Email dan Kata Sandi Tidak Memiliki Indikator Bintang Mandatory

> * **Menu**: Authentication → Login
> * **Status**: Open
> * **Deskripsi**: Saat user berada di form login, label pada field Email dan Kata Sandi tidak dilengkapi dengan simbol asterisk/tanda bintang (*) penanda field wajib diisi.
> * **Expected**: Label field menampilkan simbol asterisk merah (Email * & Kata Sandi *) sebagai penanda bahwa kedua field tersebut mandatory/wajib diisi.
> * **Actual**: Label hanya menampilkan teks Email dan Kata Sandi polos tanpa indikator bintang mandatory.
> * **Evidence Awal**:
>   * Form Login: [https://files.catbox.moe/pkauex.png](https://files.catbox.moe/pkauex.png)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -

<br>

### 🐞 [BUG] | Field Kata Sandi Baru dan Konfirmasi Tidak Memiliki Indikator Bintang Mandatory

> * **Menu**: Authentication → Lupa Kata Sandi
> * **Status**: Open
> * **Deskripsi**: Saat user berada di halaman pemulihan akun ("Masukkan Kata Sandi Baru"), label pada field Kata Sandi dan Konfirmasi Kata Sandi tidak dilengkapi simbol asterisk/tanda bintang (*) penanda field wajib diisi.
> * **Expected**: Label field menampilkan simbol asterisk merah (Kata Sandi * & Konfirmasi Kata Sandi *) sebagai penanda bahwa kedua field tersebut mandatory/wajib diisi.
> * **Actual**: Label hanya menampilkan teks Kata Sandi dan Konfirmasi Kata Sandi polos tanpa indikator bintang mandatory.
> * **Evidence Awal**:
>   * Form Reset Password: [https://files.catbox.moe/rwoifa.png](https://files.catbox.moe/rwoifa.png)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -

<br>

### 🐞 [BUG] | Button Masuk Sekarang Terpental ke Halaman Sesi dan Gagal Membuka Login

> * **Menu**: Authentication → Lupa Kata Sandi
> * **Status**: Open
> * **Deskripsi**: Setelah user selesai mereset kata sandi dan diarahkan ke halaman sesi auth, penekanan button Masuk Sekarang mengalami mental (redirect loop) kembali ke /auth sehingga user tidak bisa mengakses form login.
> * **Expected**: Sistem mengarahkan user ke form login dan user dapat memasukkan kata sandi baru untuk masuk ke akun.
> * **Actual**: Saat menekan button Masuk Sekarang, sistem sempat membuka form login namun langsung terpental kembali ke halaman sesi /auth ("Anda belum masuk ke akun manapun").
> * **Evidence Awal**:
>   * Halaman Sesi Auth: [https://files.catbox.moe/acnx02.png](https://files.catbox.moe/acnx02.png)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -

<br>

### 🐞 [BUG] | Identitas Akun User Tidak Muncul pada Halaman Konfirmasi Identitas

> * **Menu**: Authentication → Login
> * **Status**: Open
> * **Deskripsi**: Saat user melanjutkan alur login ke tahap Konfirmasi Identitas, teks penjelas akun tidak menampilkan alamat email atau nama akun user.
> * **Expected**: Halaman Konfirmasi Identitas menampilkan identitas user yang sedang login (misalnya: "Anda masuk sebagai user@email.com").
> * **Actual**: Keterangan "Anda masuk sebagai" kosong tanpa menampilkan email atau data user yang sedang diverifikasi.
> * **Evidence Awal**:
>   * Halaman Konfirmasi Identitas: [https://files.catbox.moe/34yhsf.png](https://files.catbox.moe/34yhsf.png)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -

<br>

### 🐞 [BUG] | Email Reset Password Gagal Terkirim ke Mailpit

> * **Menu**: Authentication → Lupa Kata Sandi
> * **Status**: Open
> * **Deskripsi**: Saat user mengajukan pemulihan kata sandi akun internal dan sistem memunculkan toast bahwa email telah dikirim, pesan berisi tautan pemulihan tidak pernah masuk/diterima di Mailpit.
> * **Expected**: Sistem berhasil mengirimkan email berisi tautan/kode pemulihan kata sandi ke server Mailpit.
> * **Actual**: Toast info menyatakan email telah dikirim, namun inbox Mailpit tidak menerima email pemulihan apa pun.
> * **Evidence Awal**:
>   * Toast Pemulihan Akun: [https://files.catbox.moe/6rd9fo.png](https://files.catbox.moe/6rd9fo.png)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -

<br>

### 🐞 [BUG] | Button Tambah Proyek Aset Belum Berfungsi

> * **Menu**: Developer → List Developer → Detail Developer
> * **Status**: Open
> * **Deskripsi**: Saat user membuka detail salah satu developer dan menekan button + Tambah Proyek / Aset Baru pada section *Daftar Proyek & Portofolio Aset Developer*, form input tidak terbuka dan sistem menampilkan toast bahwa fitur belum tersedia karena masih menunggu kesiapan API.
> * **Expected**: Sistem menampilkan formulir/modal input untuk menambahkan data proyek, klaster, atau unit aset baru developer.
> * **Actual**: Button tidak membuka form input dan memunculkan toast info "Fitur ini belum tersedia, menunggu API".
> * **Evidence Awal**:
>   * Detail Developer: [https://files.catbox.moe/79re76.png](https://files.catbox.moe/79re76.png)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -

<br>

### 🐞 [BUG] | Gagal Menambah FAQ Muncul Error answer dan question cannot be blank

> * **Menu**: Media & Information → FAQ
> * **Status**: Open
> * **Deskripsi**: Saat user mengisi field Pertanyaan dan Jawaban lalu menekan button Submit, sistem gagal menyimpan dan memunculkan pesan validasi bahwa kedua field kosong.
> * **Expected**: FAQ baru berhasil disimpan, muncul notifikasi sukses, dan sistem mengarahkan kembali ke tabel list FAQ.
> * **Actual**: Muncul toast error "answer: cannot be blank; question: cannot be blank." padahal kedua field wajib sudah terisi.
> * **Evidence Awal**:
>   * Form Tambah FAQ: [https://files.catbox.moe/e1tq91.png](https://files.catbox.moe/e1tq91.png)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -

<br>

### 🐞 [BUG] | Gagal Menyimpan Berita Baru Muncul Error Unggah Gambar

> * **Menu**: Media & Information → Article
> * **Status**: Open
> * **Deskripsi**: Saat user melengkapi seluruh data artikel termasuk gambar utama lalu menekan button Simpan Berita, sistem gagal menyimpan artikel dan memunculkan error toast upload gambar.
> * **Expected**: Artikel baru berhasil tersimpan, muncul notifikasi sukses, dan sistem mengarahkan kembali ke halaman daftar artikel.
> * **Actual**: Sistem gagal menyimpan dan menampilkan toast error "Gagal mengunggah gambar" dengan rincian "Network Error" meskipun indikator kelengkapan gambar utama sudah hijau.
> * **Evidence Awal**:
>   * Toast Error Simpan Berita: [https://files.catbox.moe/yxcalm.png](https://files.catbox.moe/yxcalm.png)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -

<br>

### 🐞 [BUG] | Gagal Menyimpan Banner Baru Muncul Error Unggah Gambar

> * **Menu**: Media & Information → Banner Setting
> * **Status**: Open
> * **Deskripsi**: Saat user mengunggah gambar banner dan mengisi judul lalu menekan button Simpan Banner, sistem gagal menyimpan banner dan memunculkan error toast upload gambar.
> * **Expected**: Banner baru berhasil disimpan, muncul notifikasi sukses, dan sistem mengarahkan kembali ke halaman pengaturan banner.
> * **Actual**: Sistem gagal menyimpan dan menampilkan toast error "Gagal mengunggah gambar" dengan rincian "Network Error" meskipun indikator kelengkapan gambar banner sudah hijau.
> * **Evidence Awal**:
>   * Toast Error Simpan Banner: [https://files.catbox.moe/oiy2ia.png](https://files.catbox.moe/oiy2ia.png)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -

<br>

### 🐞 [BUG] | User yang Diblokir Tidak Muncul pada Menu User Block

> * **Menu**: User Management → User Block
> * **Status**: Open
> * **Deskripsi**: Saat user menonaktifkan atau memblokir akun user pada menu User, daftar user tersebut tidak masuk dan tidak ditampilkan pada tabel User Block.
> * **Expected**: User yang berstatus Tidak Aktif atau diblokir otomatis tercatat dan tampil pada daftar tabel di menu User Block.
> * **Actual**: Tabel pada menu User Block tetap kosong dengan keterangan "Belum ada user yang diblokir" meskipun terdapat user berstatus Tidak Aktif pada menu User.
> * **Evidence Awal**:
>   * Status User Tidak Aktif: [https://files.catbox.moe/9pufg4.png](https://files.catbox.moe/9pufg4.png)
>   * Tabel User Block Kosong: [https://files.catbox.moe/nddkir.png](https://files.catbox.moe/nddkir.png)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -

<br>

### 🐞 [BUG] | Gagal Memblokir User tanpa Alasan Muncul Error Oops Something Went Wrong

> * **Menu**: User Management → User Block
> * **Status**: Open
> * **Deskripsi**: Saat user mencoba memblokir akun user dengan mengosongkan field Alasan, proses blokir gagal diproses dan sistem memunculkan toast error server.
> * **Expected**: Sistem menampilkan pesan validasi form yang jelas jika field Alasan bersifat mandatory, atau proses pemblokiran berhasil tersimpan jika field Alasan bersifat opsional.
> * **Actual**: Sistem gagal memproses pemblokiran dan memunculkan toast error "Oops something went wrong, Contact Developer for the issue" saat modal konfirmasi ditekan.
> * **Evidence Awal**:
>   * Toast Error Blokir User: [https://files.catbox.moe/l671x1.png](https://files.catbox.moe/l671x1.png)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -

<br>

### 🐞 [BUG] | Gagal Menambah User dengan Email yang Sudah Terdaftar

> * **Menu**: User Management → User
> * **Status**: Open
> * **Deskripsi**: Saat user menambahkan user baru menggunakan alamat email yang sudah terdaftar di sistem, proses submit gagal dan memunculkan error crash server.
> * **Expected**: Sistem menampilkan pesan validasi atau toast peringatan yang informatif seperti "Email sudah terdaftar" agar user dapat mengganti alamat email.
> * **Actual**: Sistem gagal memvalidasi duplikasi email dan langsung melempar error server "Oops something went wrong, Contact Developer for the issue".
> * **Evidence Awal**:
>   * Toast Error Email Terdaftar: [https://files.catbox.moe/hhkfv0.png](https://files.catbox.moe/hhkfv0.png)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -

<br>

### 🐞 [BUG] | User External yang Terdaftar Tidak Muncul pada Menu User External

> * **Menu**: User Management → User External
> * **Status**: Open
> * **Deskripsi**: Saat user baru berhasil melakukan registrasi melalui portal External, akun tersebut tidak masuk dan tidak ditampilkan pada menu User External portal Internal.
> * **Expected**: User yang telah terdaftar dari portal External otomatis tercatat pada statistik member dan muncul pada tabel List Update User External.
> * **Actual**: Total user pada statistik tetap 0 dan tabel User External kosong dengan keterangan "Belum ada user external" meskipun registrasi user external telah dilakukan.
> * **Evidence Awal**:
>   * Tabel User External Kosong: [https://files.catbox.moe/ofj739.png](https://files.catbox.moe/ofj739.png)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -
<br>

### 🐞 [BUG] | Filter Jenis Properti Belum Berfungsi

> * **Menu**: Aset Baru (External) → Filter Pencarian
> * **Status**: Re-Open
> * **Overview**: Pada panel Filter Pencarian di halaman Aset Baru (External), filter berdasarkan Jenis Properti belum berfungsi untuk menyaring daftar aset, sedangkan filter lainnya sudah berfungsi.
> * **Expected**: Memilih opsi pada filter Jenis Properti dapat menyaring daftar aset sesuai jenis properti yang dipilih
> * **Actual**: Filter Jenis Properti belum berfungsi saat digunakan untuk menyaring daftar aset
> * **Evidence Awal**:
>   * Filter Jenis Properti: [https://files.catbox.moe/gfmuer.png](https://files.catbox.moe/gfmuer.png)
> * **Bukti Retest (Re-Open)**:
>   * Disimpan lokal (`retest_reopen_01_opsi_lain_hilang.jpg`, `retest_reopen_02_opsi_belum_semua.jpg`) & copas langsung di Huly
> * **Catatan Retest**:
>   * Filter sudah menyaring data, namun setelah memilih 1 opsi properti (misal "Apartemen") opsi lainnya hilang. Usulan: tampilkan semua jenis properti dengan 5 teratas terlebih dahulu + tombol "Lihat Semua" / "Lebih Sedikit".
<br>

### 🐞 [BUG] | Informasi Developer, Proyek, Klaster, Tipe, Harga Coret, dan Label Harga pada Card Aset Belum Sesuai

> * **Menu**: Aset Baru (External) → Card Aset
> * **Status**: Re-Open
> * **Overview**: Pada halaman Aset Baru (External), tampilan card aset belum sesuai: nama developer, proyek, klaster, dan tipe unit belum muncul (masih tampil "Developer Rekanan BSN" dan angka seperti "12"); harga coret & badge "Hemat Rp ..." belum tampil; serta label harga masih tertulis "Harga Awal" (seharusnya "Harga Aset").
> * **Expected**: Card aset menampilkan nama developer & proyek, klaster & tipe unit, harga coret beserta badge "Hemat Rp ...", dan label "Harga Aset"
> * **Actual**: Card aset hanya menampilkan "Developer Rekanan BSN" dengan judul angka ("12"), harga coret & keterangan hemat belum tampil, serta label harga masih tertulis "Harga Awal"
> * **Evidence Awal**:
>   * App Card Aset: [https://files.catbox.moe/9keqxm.png](https://files.catbox.moe/9keqxm.png)
>   * Figma Card Aset: [https://files.catbox.moe/ycciri.png](https://files.catbox.moe/ycciri.png)
> * **Bukti Retest (Re-Open)**:
>   * Disimpan lokal (`retest_reopen_01_card_kotak.jpg`, `retest_reopen_02_card_memanjang.jpg`, `retest_reopen_03_card_memanjang_detail_ui.png`) & copas langsung di Huly
> * **Catatan Retest**:
>   * Informasi developer & urutan judul ("Nama Developer • Nama Proyek" dan "Klaster - Tipe") sudah sesuai. Namun pada Card Memanjang (List) masih ada 8 temuan UI: (1) keterangan "Diperbarui: ..." seharusnya tidak ada, (2) "Kamar" seharusnya "K. Tidur", (3) "Toilet" seharusnya "K. Mandi", (4) "Rp300 Juta" kurang spasi, (5) icon Favorit masih bookmark (harusnya love), (6) tombol "Beli Sekarang ->" harusnya "Ajukan Peminatan ->", (7) belum ada tombol "Simulasi", (8) belum ada perhitungan "Angsuran est.".
<br>

### 🐞 [BUG] | Tampilan Header, Spesifikasi, dan Map pada Detail Aset Baru Belum Sesuai

> * **Menu**: Aset Baru (External) → Detail Aset
> * **Status**: Open
> * **Overview**: Pada halaman Detail Aset Baru (External), terdapat ketidaksesuaian dengan desain Figma: Header (judul seharusnya cukup "Klaster - Tipe" tanpa nama proyek, dan baris bawahnya sejajar 1 baris: icon pin + Nama Proyek, Lokasi • Kode Listing), Spesifikasi & Dimensi Fisik Aset (Luas Tanah & Luas Bangunan masih "-"), serta Aksesibilitas & Lokasi Strategis (peta belum tampil dan masih muncul "Koordinat lokasi tidak tersedia").
> * **Expected**: Judul tampil "Klaster - Tipe", baris bawah sejajar 1 baris (icon pin + Nama Proyek, Lokasi • Kode Listing), nilai Luas Tanah & Luas Bangunan tampil sesuai data aset, dan peta lokasi tampil
> * **Actual**: Nama proyek masih ikut di judul, baris lokasi tanpa icon pin/nama proyek dengan Kode Listing turun baris, nilai Luas Tanah & Luas Bangunan masih "-", dan peta belum tampil
> * **Evidence Awal**:
>   * App Header Detail Aset: [https://files.catbox.moe/tii786.png](https://files.catbox.moe/tii786.png)
>   * App Map Tidak Tampil: [https://files.catbox.moe/0k8ekb.png](https://files.catbox.moe/0k8ekb.png)
>   * Figma Header Detail Aset: [https://files.catbox.moe/8kaim1.png](https://files.catbox.moe/8kaim1.png)
>   * Figma Map Detail Aset: [https://files.catbox.moe/pvgl13.png](https://files.catbox.moe/pvgl13.png)
>   * App Luas Tanah & Bangunan Kosong: [https://files.catbox.moe/p2v3h1.png](https://files.catbox.moe/p2v3h1.png)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -
<br>

### 🐞 [BUG] | Gagal Menghitung Simulasi KPR Syariah Muncul Error

> * **Menu**: Simulasi Pembiayaan (External) → Form Simulasi
> * **Status**: Open
> * **Overview**: Saat mencoba menghitung simulasi KPR Syariah, hasil perhitungan tidak muncul dan sistem justru menampilkan toast error.
> * **Expected**: Hasil simulasi angsuran KPR Syariah berhasil dihitung dan ditampilkan
> * **Actual**: Muncul toast error "Terjadi kesalahan saat menghitung KPR Syariah" dan hasil perhitungan tidak tampil
> * **Evidence Awal**:
>   * Toast Error Simulasi KPR: [https://files.catbox.moe/2yqjv2.png](https://files.catbox.moe/2yqjv2.png)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -
<br>

### 🐞 [BUG] | Logo, Segmen, dan Jumlah Aset pada Card Developer Belum Sesuai

> * **Menu**: Daftar Developer (External) → Card Developer
> * **Status**: Re-Open
> * **Overview**: Pada card developer di halaman Daftar Developer, masih ada beberapa tampilan yang belum sesuai: (1) logo developer belum tampil (masih inisial "HPN"), (2) label kategori masih tertulis "Developer" (seharusnya "Subsidi" atau "Non Subsidi"), (3) Jumlah Aset Properti masih tampil 0.
> * **Expected**: Card menampilkan logo developer, label segmen ("Subsidi" / "Non Subsidi"), dan jumlah aset properti sesuai data
> * **Actual**: Logo masih inisial ("HPN"), label masih tertulis "Developer", dan jumlah aset properti masih 0
> * **Evidence Awal**:
>   * Card Daftar Developer: [https://files.catbox.moe/1la023.png](https://files.catbox.moe/1la023.png)
> * **Bukti Retest (Re-Open)**:
>   * Disimpan lokal (`retest_reopen_01_card_developer.png`) & copas langsung di Huly
> * **Catatan Retest**:
>   * Logo belum muncul, segmen baru menampilkan "Non Subsidi" semua (belum sesuai pilihan masing-masing developer: Subsidi / Non Subsidi / keduanya), dan Jumlah Aset Properti masih 0.
<br>

### 🐞 [BUG] | Pilihan Segmen Properti Utama Terintegrasi Belum Bisa Memilih Dua Opsi

> * **Menu**: Developer (Internal) → List Developer
> * **Status**: Open
> * **Overview**: Pada field Segmen Properti Utama Terintegrasi, seharusnya user bisa memilih 2 opsi sekaligus ("Subsidi" dan "Non Subsidi"), tetapi saat ini belum bisa.
> * **Expected**: User bisa memilih 2 opsi sekaligus ("Subsidi" dan "Non Subsidi")
> * **Actual**: Saat ini belum bisa memilih 2 opsi sekaligus (hanya bisa memilih satu opsi)
> * **Evidence Awal**:
>   * Pilihan Segmen Properti: [https://files.catbox.moe/f77cwa.png](https://files.catbox.moe/f77cwa.png)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -
<br>

### 🐞 [BUG] | Data Statistik, Kolom Tabel, dan Filter pada List Developer Belum Sesuai

> * **Menu**: Developer (Internal) → List Developer
> * **Status**: Open
> * **Overview**: Pada halaman List Developer, masih ditemukan beberapa ketidaksesuaian data dan opsi filter: (1) Kartu TOTAL ASET PROYEK masih tampil "0 Aset Proyek", (2) Filter Semua Segmen belum punya opsi "Subsidi & Non Subsidi", (3) Filter Semua Kantor Wilayah hanya menampilkan "KCS Makassar", (4) Kolom Segmen pada tabel masih "Segmen belum diisi", dan (5) Data Unit masih tampil "0 Unit".
> * **Expected**: Total aset proyek, data segmen, dan jumlah unit tampil sesuai data sebenarnya; filter segmen menyediakan opsi "Subsidi & Non Subsidi"; dan filter kantor wilayah menampilkan seluruh kantor terdaftar
> * **Actual**: Total aset proyek tampil 0, data segmen tertulis belum diisi, jumlah unit tampil 0, filter segmen belum ada opsi gabungan, dan filter kantor wilayah hanya menampilkan "KCS Makassar"
> * **Evidence Awal**:
>   * Total Aset Proyek, Segmen, & Unit Kosong: [https://files.catbox.moe/7ui0n0.png](https://files.catbox.moe/7ui0n0.png)
>   * Filter Segmen Kurang Opsi Gabungan: [https://files.catbox.moe/qe3yw1.png](https://files.catbox.moe/qe3yw1.png)
>   * Filter Kantor Hanya Makassar: [https://files.catbox.moe/6rls01.png](https://files.catbox.moe/6rls01.png)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -

### 🐞 [BUG] | Aset yang Belum Publish Tampil di Katalog External

> * **Menu**: Aset Baru (External) → Katalog
> * **Status**: Open
> * **Huly**: HULY-109 (sudah diinput ke Huly, proyek BSN LELANG (EXTERNAL))
> * **Overview**: Katalog Aset Baru di portal External menampilkan 6 aset. Padahal aset yang sudah publish di Internal hanya 4. Dua aset yang belum publish (JKHS-10001 dan JKHS-10004) ikut tampil, detailnya bisa dibuka, dan bisa diajukan peminatan.
> * **Expected**: Katalog External hanya menampilkan 4 aset yang sudah Published di Internal. Aset yang belum publish tidak tampil dan tidak bisa diakses dari External.
> * **Actual**: Katalog External menampilkan 6 aset. JKHS-10001 dan JKHS-10004 yang belum publish ikut tampil, detailnya bisa dibuka, dan peminatan bisa diajukan.
> * **Evidence Awal**:
>   * Katalog 6 Aset: evidence_01_total-6-aset_redbox.png (file lokal di folder issue `External/Aset Baru/Katalog/01`, drag & drop ke Huly)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -
<br>

### 🐞 [BUG] | Form Pengajuan Peminatan Belum Sesuai Desain Figma

> * **Menu**: Aset Baru (External) → Form Pengajuan Peminatan
> * **Status**: Open
> * **Huly**: HULY-110 (sudah diinput ke Huly, proyek BSN LELANG (EXTERNAL))
> * **Overview**: Form pengajuan peminatan aset baru di portal External saat ini tampil dalam satu halaman panjang, semua bagian form ditumpuk di satu halaman. Tampilan ini belum sesuai desain Figma terbaru yang membagi form menjadi beberapa step.
> * **Expected**: Form pengajuan peminatan tampil bertahap sesuai desain Figma: satu step dalam satu halaman, mulai dari Step 1 Data Properti & Akad sampai Step 4 Dokumen Pendukung.
> * **Actual**: Form tampil dalam satu halaman panjang dan belum dibagi per step seperti desain Figma.
> * **Evidence Awal**:
>   * Form Saat Ini: evidence_21_form-saat-ini.png (file lokal di folder issue `External/Aset Baru/Form Pengajuan Peminatan/01`, drag & drop ke Huly)
>   * Desain Figma: evidence_20_figma-form-baru.png (file lokal di folder issue yang sama, drag & drop ke Huly)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -
<br>

### 🐞 [BUG] | Pendaftaran dengan Email Terdaftar Tidak Menampilkan Pesan Error

> * **Menu**: Authentication (External) → Register Nasabah
> * **Huly**: HULY-121 (Parent: HULY-35)
> * **Status**: Open
> * **Overview**: Saat user mendaftar memakai email yang sudah terdaftar, sistem langsung mengosongkan kata sandi dan menghapus centang persetujuan tanpa menampilkan pesan error apa pun. Harusnya: Sistem menampilkan pesan peringatan bahwa email sudah terdaftar.
> * **Expected**: Sistem menampilkan pesan validasi atau notifikasi yang jelas bahwa email sudah terdaftar
> * **Actual**: Field "Kata Sandi" dikosongkan, checkbox "Syarat & Ketentuan" tidak tercentang, dan tidak ada pesan error atau toast apa pun
> * **Evidence Awal**:
>   * Email Terdaftar Tanpa Error: [https://files.catbox.moe/fhplsg.png](https://files.catbox.moe/fhplsg.png)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -

<br>

### 🐞 [BUG] | Halaman Verifikasi OTP Pendaftaran Tidak Menampilkan Tujuan dan Pesan Error Masih Bahasa Inggris

> * **Menu**: Authentication (External) → Register Nasabah
> * **Huly**: HULY-124 (Parent: HULY-35)
> * **Status**: Open
> * **Overview**: Pada halaman verifikasi OTP setelah daftar, tidak ada informasi tujuan pengiriman kode, pesan error kode salah/kosong masih berbahasa Inggris dan mentah, serta tombol kirim ulang kode tidak memberi notifikasi atau timer. Harusnya: Halaman OTP menampilkan tujuan pengiriman kode, pesan error berbahasa Indonesia yang jelas, serta notifikasi dan timer saat kirim ulang kode.
> * **Expected**: Halaman OTP menampilkan tujuan pengiriman kode, pesan error berbahasa Indonesia yang jelas, serta notifikasi dan timer saat klik "Kirim ulang kode"
> * **Actual**: Tujuan pengiriman kode tidak tampil, pesan error masih berbahasa Inggris/mentah ("The code is wrong or has expired." / "Isian code tidak boleh kosong."), dan "Kirim ulang kode" tidak memberikan feedback atau timer
> * **Evidence Awal**:
>   * Halaman OTP Pendaftaran: [https://files.catbox.moe/ftv2qw.png](https://files.catbox.moe/ftv2qw.png)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -

<br>

### 🐞 [BUG] | Link Kebijakan Privasi Mengarah ke Halaman BTN

> * **Menu**: Authentication (External) → Register Nasabah
> * **Huly**: HULY-123 (Parent: HULY-35)
> * **Status**: Open
> * **Overview**: Pada form pendaftaran akun baru, saat user mengklik link Kebijakan Privasi pada checkbox persetujuan, halaman malah diarahkan ke website BTN. Harusnya: Link Kebijakan Privasi mengarah ke halaman Kebijakan Privasi BSN.
> * **Expected**: Link "Kebijakan Privasi" mengarah ke halaman Kebijakan Privasi BSN ("/privacy-kebijakan/")
> * **Actual**: Link "Kebijakan Privasi" mengarah ke website eksternal BTN (https://www.btn.co.id/Privacy-Policy)
> * **Evidence Awal**:
>   * Link Kebijakan Privasi BTN: [https://files.catbox.moe/wdlpgl.png](https://files.catbox.moe/wdlpgl.png)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -
<br>

### 🐞 [BUG] | Issue Form Aset Baru Step 1

> * **Menu**: Aset Saya (Developer) → Pengajuan Aset Baru
> * **Status**: Open
> * **Overview**: Pada Step 1 Informasi Aset di formulir pengajuan aset baru portal Developer, beberapa tampilan dan validasi field belum mengikuti portal Internal: (1) field Kode Aset masih bisa diklik kursor; (2) urutan 3 opsi teratas Tipe Aset masih Apartemen, Gedung Kantor, Gudang; (3) Stok Unit tampil sebelum Tipe Unit; (4) Stok Unit masih bisa diisi selain angka; (5) inputan Luas Bangunan masih muncul; (6) Jenis Kategori diletakkan di bawah Spesifikasi Dimensi, bukan setelah Stok Unit. Harusnya: seluruh tampilan, urutan, dan validasi field pada Step 1 mengikuti portal Internal.
> * **Expected**: Mengikuti portal Internal: Kode Aset berstatus disabled; Tipe Aset diawali Rumah, Ruko, Apartemen; Tipe Unit tampil sebelum Stok Unit; Stok Unit hanya bisa diisi angka; tidak ada input Luas Bangunan; dan Jenis Kategori diletakkan setelah Stok Unit
> * **Actual**: Kode Aset masih bisa diklik kursor; Tipe Aset diawali Apartemen, Gedung Kantor, Gudang; Stok Unit tampil sebelum Tipe Unit dan masih bisa diisi selain angka; input Luas Bangunan masih ada; serta Jenis Kategori berada di bawah Spesifikasi Dimensi
> * **Evidence Awal (Litterbox 72h, karena Catbox utama 0-byte)**:
>   * Kode Aset Bisa Diklik: [https://litter.catbox.moe/1ta8a2.png](https://litter.catbox.moe/1ta8a2.png)
>   * Developer Tipe Aset: [https://litter.catbox.moe/zp6x0g.png](https://litter.catbox.moe/zp6x0g.png)
>   * Internal Tipe Aset: [https://litter.catbox.moe/rg9am0.png](https://litter.catbox.moe/rg9am0.png)
>   * Stok Sebelum Tipe & Non-Angka: [https://litter.catbox.moe/jwrfe5.png](https://litter.catbox.moe/jwrfe5.png)
>   * Internal Tipe Sebelum Stok: [https://litter.catbox.moe/rkou0m.png](https://litter.catbox.moe/rkou0m.png)
>   * Developer Ada Luas Bangunan: [https://litter.catbox.moe/bdiawy.png](https://litter.catbox.moe/bdiawy.png)
>   * Internal Tanpa Luas Bangunan: [https://litter.catbox.moe/kte8td.png](https://litter.catbox.moe/kte8td.png)
>   * Posisi Jenis Kategori: [https://litter.catbox.moe/dke26g.png](https://litter.catbox.moe/dke26g.png)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -
<br>

### 🐞 [BUG] | Tab Step Formulir Pengajuan Aset Dapat Dilompati

> * **Menu**: Aset Saya (Developer) → Pengajuan Aset Baru
> * **Status**: Open
> * **Overview**: Step 2 hingga Step 6 dapat langsung diklik tanpa mengisi Step 1 terlebih dahulu. Harusnya pengisian berjalan berurutan mulai dari Step 1 seperti portal Internal.
> * **Expected**: Mengikuti portal Internal: user wajib mengisi Step 1 terlebih dahulu dan tidak bisa melompat ke Step 2–6 sebelum step sebelumnya terisi
> * **Actual**: Tab Step 2–6 dapat diklik bebas dan langsung berpindah halaman meskipun Step 1 masih kosong
> * **Evidence Awal**:
>   * Developer Lompat ke Step 4: `evidence_01_developer_lompat_ke_step4.png` (file lokal di folder issue `Developer/Aset Saya/Pengajuan Aset Baru/02 - Tab Step Formulir Pengajuan Aset Dapat Dilompati`, drag & drop ke Huly)
>   * Internal Tertahan Step 1: `evidence_02_internal_tertahan_step1.png` (file lokal di folder issue yang sama, drag & drop ke Huly)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -
<br>

### 🐞 [BUG] | Batas Maksimal dan Label Persentase DP Belum Sesuai

> * **Menu**: Stock Management → Aset Baru
> * **Status**: Open
> * **Overview**: Pada Step 2 Informasi Harga Aset, input Persentase DP (%) masih dibatasi maksimal 30% dan berlabel "Min. 0% - 30%". Harusnya input Persentase DP bebas diisi 1–100%, dan kata "Min." diganti menjadi "Rekomendasi" (rekomendasi sampai 30%).
> * **Expected**: Input Persentase DP (%) bebas diisi pada rentang 1–100% dan label "Min." diganti menjadi "Rekomendasi" (rekomendasi sampai 30%, misalnya "Rekomendasi 0% - 30%")
> * **Actual**: Input Persentase DP (%) hanya bisa diisi 1–30% dan label masih bertuliskan "Min. 0% - 30%"
> * **Evidence Awal**:
>   * Persentase DP Dibatasi 30%: `evidence_01_persentase_dp_dibatasi_30.png` (file lokal di folder issue `Internal/Stock Management/Aset Baru/09 - Batas Maksimal dan Label Persentase DP Belum Sesuai`, drag & drop ke Huly)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -
<br>

### 🐞 [BUG] | Issue Form Aset Baru Step 2

> * **Menu**: Aset Saya (Developer) → Pengajuan Aset Baru
> * **Status**: Open
> * **Overview**: Pada Step 2 Informasi Harga Aset di formulir pengajuan aset baru portal Developer, terdapat 3 kendala validasi dan status field: (1) Harga Normal / Coret bisa diisi saat toggle Aktifkan Promo Coret OFF; (2) Persentase DP (%) bisa diisi melebihi 100%; (3) Hasil Kalkulasi Nominal Uang Muka masih bisa diklik kursor. Harusnya harga coret terkunci saat toggle OFF, Persentase DP maksimal 100%, dan hasil kalkulasi berstatus disabled.
> * **Expected**: Harga Normal / Coret terkunci saat toggle Promo Coret OFF dan aktif saat ON; Persentase DP (%) dibatasi maksimal 100%; Hasil Kalkulasi Nominal Uang Muka berstatus disabled (tidak bisa diklik kursor)
> * **Actual**: Harga Normal / Coret tetap bisa diisi saat toggle OFF; Persentase DP (%) menerima angka > 100%; Hasil Kalkulasi Nominal Uang Muka masih bisa diklik kursor
> * **Evidence Awal (Litterbox 72h, karena Catbox utama 0-byte)**:
>   * Harga Coret Toggle OFF: [https://litter.catbox.moe/uetjo4.png](https://litter.catbox.moe/uetjo4.png)
>   * Persentase DP > 100%: [https://litter.catbox.moe/guoq8h.png](https://litter.catbox.moe/guoq8h.png)
>   * Hasil Kalkulasi Bisa Diklik: [https://litter.catbox.moe/xtoa6m.png](https://litter.catbox.moe/xtoa6m.png)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -
<br>

### 🐞 [BUG] | Tombol Tambah Destinasi Strategis Tidak Dapat Digunakan

> * **Menu**: Aset Saya (Developer) → Pengajuan Aset Baru
> * **Status**: Open
> * **Overview**: Pada Step 5 Lokasi & Geospasial, kategori destinasi gagal dimuat dengan pesan "Kategori destinasi belum bisa dimuat dari API." sehingga tombol "+ Tambah Destinasi" nonaktif dan tidak dapat digunakan.
> * **Expected**: Kategori destinasi berhasil dimuat dari API dan tombol "+ Tambah Destinasi" aktif serta dapat digunakan untuk menambah destinasi strategis
> * **Actual**: Muncul pesan "Kategori destinasi belum bisa dimuat dari API." sehingga tombol "+ Tambah Destinasi" nonaktif dan tidak dapat digunakan
> * **Evidence Awal**:
>   * Tambah Destinasi Gagal API: `evidence_01_tambah_destinasi_gagal_api.png` (file lokal di folder issue `Developer/Aset Saya/Pengajuan Aset Baru/04 - Tombol Tambah Destinasi Strategis Tidak Dapat Digunakan`, drag & drop ke Huly)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -
<br>

### 🐞 [BUG] | Issue Form Aset Baru Step 6

> * **Menu**: Aset Saya (Developer) → Pengajuan Aset Baru
> * **Status**: Open
> * **Overview**: Pada Step 6 Fasilitas portal Developer, tampilan dan field belum sesuai portal Internal: (1) field atas masih Luas Tanah & teks Daya Listrik (harusnya Jalan Depan, Arah Mata Angin, dropdown Daya Listrik VA); (2) Fasilitas Unit Properti belum ada (*) & "Pilih semua"; (3) Fasilitas Umum & Kawasan belum ada (*) & "Pilih semua" serta baru 7 dari 15 opsi; (4) masih ada field Kondisi Fisik & Garansi di bawah.
> * **Expected**: Mengikuti portal Internal: menampilkan Jalan Depan, Arah Mata Angin, Daya Listrik (VA) dropdown, Sumber Air Bersih; tanda wajib (*) & toggle "Pilih semua" pada kedua grup fasilitas; 15 opsi lengkap Fasilitas Umum & Kawasan; serta tanpa field Kondisi Fisik dan Garansi
> * **Actual**: Menampilkan Luas Tanah, Daya Listrik input teks, dan Sumber Air Bersih (*); tidak ada tanda (*) & toggle "Pilih semua"; Fasilitas Umum & Kawasan hanya 7 opsi; serta masih ada field Kondisi Fisik (*) dan Garansi
> * **Evidence Awal**:
>   * Developer Step 6 Belum Sesuai: `evidence_01_developer_step6_belum_sesuai.png` (file lokal di folder issue `Developer/Aset Saya/Pengajuan Aset Baru/05 - Issue Form Aset Baru Step 6`, drag & drop ke Huly)
>   * Internal Step 6 Acuan: `evidence_02_internal_step6_acuan.png` (file lokal di folder issue yang sama, drag & drop ke Huly)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -
<br>

### 🐞 [BUG] | Button Daftar Gratis Sekarang Gagal Membuka Halaman Daftar

> * **Menu**: Authentication (External) → Login
> * **Status**: Open
> * **Overview**: Setelah melakukan pendaftaran dengan akun Google, button "Daftar gratis sekarang" pada halaman Login tidak dapat membuka halaman daftar.
> * **Expected**: Mengklik button "Daftar gratis sekarang" langsung mengarahkan user ke halaman Daftar (Register)
> * **Actual**: Button "Daftar gratis sekarang" tidak dapat membuka halaman Daftar setelah melakukan pendaftaran dengan akun Google
> * **Evidence Awal**:
>   * Button Daftar Gratis Tidak Berfungsi: `evidence_01_button_daftar_gratis_tidak_berfungsi.png` (file lokal di folder issue `External/Authentication/Login/08 - Button Daftar Gratis Sekarang Gagal Membuka Halaman Daftar`, drag & drop ke Huly)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -
<br>

### 🐞 [BUG] | Pendaftaran dengan Akun Google Tidak Langsung Mengarahkan ke Beranda

> * **Menu**: Authentication (External) → Register Nasabah
> * **Status**: Open
> * **Overview**: Setelah melakukan pendaftaran dengan akun Google, sistem masih mengarahkan user ke halaman Login dan belum langsung masuk ke halaman Beranda.
> * **Expected**: Setelah pendaftaran dengan akun Google berhasil, user langsung otomatis login dan diarahkan ke halaman Beranda
> * **Actual**: Setelah pendaftaran dengan akun Google selesai, user masih diarahkan ke halaman Login
> * **Evidence Awal**:
>   * Daftar dengan Google: `evidence_01_daftar_dengan_google.png` (file lokal di folder issue `External/Authentication/Register Nasabah/08 - Pendaftaran dengan Akun Google Tidak Langsung Mengarahkan ke Beranda`, drag & drop ke Huly)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -
<br>

### 🐞 [BUG] | Button Lihat File Berkas Tersimpan Tidak Berfungsi

> * **Menu**: User Profile (External) → Profil dan Berkas Tersimpan
> * **Status**: Open
> * **Overview**: Pada halaman Profil & Berkas Tersimpan, button ikon mata untuk melihat berkas yang sudah diunggah (pada Berkas Identitas Digital Terlampir dan Dokumen Pendukung Finansial) nonaktif dan belum bisa membuka file.
> * **Expected**: Button ikon mata aktif dan dapat diklik untuk membuka atau melihat pratinjau file yang telah diunggah
> * **Actual**: Button ikon mata nonaktif dan file berkas yang sudah tersimpan belum bisa dilihat
> * **Evidence Awal**:
>   * Button Lihat File Tidak Berfungsi: `evidence_01_button_lihat_file_tidak_berfungsi.png` (file lokal di folder issue `External/User Profile/Profil dan Berkas Tersimpan/01 - Button Lihat File Berkas Tersimpan Tidak Berfungsi`, drag & drop ke Huly)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -
<br>

### 🐞 [BUG] | Validasi Wajib Site Plan atau Denah Tidak Muncul

> * **Menu**: Aset Saya (Developer) → Pengajuan Aset Baru
> * **Status**: Open
> * **Overview**: Di Step 3 Galeri Foto, user tetap bisa lanjut ke Step 4 meski belum mengunggah Site Plan / Denah. Seharusnya muncul validasi wajib unggah minimal 1 file Denah / Site Plan seperti di portal Internal.
> * **Expected**: Mengikuti portal Internal: muncul validasi wajib mengisi 1 file Site Plan / Denah sebelum dapat melanjutkan ke step berikutnya
> * **Actual**: Tidak ada validasi wajib saat Site Plan / Denah masih kosong dan user tetap bisa melanjutkan ke Step 4
> * **Evidence Awal**:
>   * Developer Tanpa Validasi Site Plan: `evidence_01_developer_tanpa_validasi_site_plan.png` (file lokal di folder issue `Developer/Aset Saya/Pengajuan Aset Baru/06 - Validasi Wajib Site Plan atau Denah Tidak Muncul`, drag & drop ke Huly)
>   * Internal Validasi Wajib Denah: `evidence_02_internal_validasi_wajib_denah.png` (file lokal di folder issue yang sama, drag & drop ke Huly)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -
<br>

### 🐞 [BUG] | Button Tidak pada Konfirmasi Logout Tetap Mengeluarkan Akun

> * **Menu**: Authentication (External) → Logout *(berlaku juga di portal Developer)*
> * **Status**: Open
> * **Overview**: Saat melakukan logout di portal External Nasabah maupun portal Developer, menekan button "Tidak" pada konfirmasi "Apakah Anda Yakin?" tetap mengeluarkan (logout) akun user. Harusnya sesi tetap aktif dan user kembali ke portal.
> * **Expected**: Mengklik button "Tidak" membatalkan proses logout dan mengembalikan user ke halaman portal dalam kondisi tetap login
> * **Actual**: Mengklik button "Tidak" tetap me-logout akun user dari portal
> * **Evidence Awal**:
>   * Konfirmasi Logout Button Tidak: `evidence_01_konfirmasi_logout_button_tidak.png` (file lokal di folder issue `External/Authentication/Logout/01 - Button Tidak pada Konfirmasi Logout Tetap Mengeluarkan Akun`, drag & drop ke Huly)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -
<br>

### 🐞 [BUG] | Tab Step Form Edit Aset Masih Bisa Diklik Langsung

> * **Menu**: Aset Saya (Developer) → Pengajuan Aset Baru
> * **Status**: Open
> * **Overview**: Saat mengedit aset di portal Developer, tab step 1 hingga 6 masih bisa langsung diklik secara bebas. Harusnya tab step tidak bisa diklik langsung dan harus mengikuti alur berurutan seperti pada form tambah aset.
> * **Expected**: Mengikuti perilaku form tambah aset: tab step tidak dapat diklik langsung dan perpindahan antar step berjalan berurutan
> * **Actual**: Pada mode edit aset, seluruh tab step 1–6 masih dapat langsung diklik untuk melompat antar step
> * **Evidence Awal**:
>   * Edit Aset Tab Step Bisa Diklik: `evidence_01_edit_aset_tab_step_bisa_diklik.png` (file lokal di folder issue `Developer/Aset Saya/Pengajuan Aset Baru/07 - Tab Step Form Edit Aset Masih Bisa Diklik Langsung`, drag & drop ke Huly)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -
<br>

### 🐞 [BUG] | Wilayah pada Modal Review Pengajuan Aset Menampilkan Kode Angka

> * **Menu**: Aset Saya (Developer) → Pengajuan Aset Baru
> * **Status**: Open
> * **Huly**: HULY-144 — DIHAPUS dari Huly 2 Des 2026 atas arahan Dani
> * **Overview**: Saat user membuka modal Review Pengajuan Aset pada langkah terakhir form pengajuan aset baru, field Wilayah masih menampilkan kode angka mentah ([https://files.catbox.moe/kz2tmb.png](https://files.catbox.moe/kz2tmb.png)). Harusnya: Field Wilayah menampilkan nama kelurahan, kecamatan, kota, dan provinsi sesuai pilihan user.
> * **Expected**: Field Wilayah menampilkan nama daerah (Kelurahan, Kecamatan, Kota/Kabupaten, Provinsi) yang mudah dibaca
> * **Actual**: Field Wilayah menampilkan kode angka wilayah ("3674070, 3674, 36")
> * **Evidence Awal**:
>   * Modal Review Wilayah: [https://files.catbox.moe/kz2tmb.png](https://files.catbox.moe/kz2tmb.png)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -
<br>

### 🐞 [BUG] | Kolom Harga Awal, Diskon, Kamar, dan Segmen pada Tabel Aset Menampilkan Strip

> * **Menu**: Aset Saya (Developer) → List Aset Saya
> * **Status**: Open
> * **Huly**: HULY-146 (sudah diinput ke Huly — parent HULY-28)
> * **Overview**: Ditemukan 4 ketidaksesuaian tampilan data pada tabel daftar aset saya: (1) Baris Harga awal pada kolom HARGA NETTO BSN masih menampilkan tanda "-" meskipun harga normal/coret sudah diisi saat pengajuan ([https://files.catbox.moe/we7emi.png](https://files.catbox.moe/we7emi.png)); (2) Nilai persentase Diskon pada kolom HARGA NETTO BSN menampilkan tanda "-" meskipun aset memiliki harga normal dan harga netto ([https://files.catbox.moe/we7emi.png](https://files.catbox.moe/we7emi.png)); (3) Kolom SPESIFIKASI & SEGMEN masih menampilkan "KT - · KM -" padahal jumlah kamar tidur dan kamar mandi sudah terisi pada detail aset ([https://files.catbox.moe/we7emi.png](https://files.catbox.moe/we7emi.png)); (4) Badge kategori segmen di kolom SPESIFIKASI & SEGMEN masih menampilkan tanda "-" padahal kategori unit sudah dipilih saat pengajuan ([https://files.catbox.moe/we7emi.png](https://files.catbox.moe/we7emi.png)). Harusnya: Kolom tabel daftar aset menampilkan ringkasan harga awal, persentase diskon, jumlah kamar (KT dan KM), serta badge segmen sesuai data yang tersimpan.
> * **Expected**: Kolom tabel menampilkan Harga awal, persentase Diskon, jumlah KT & KM, serta kategori segmen (Subsidi / Non Subsidi) sesuai data yang tersimpan
> * **Actual**: Tabel menampilkan "Harga awal: - · Diskon: -", "KT - · KM -", dan badge "-" padahal data tersebut tampil lengkap di halaman Detail Aset
> * **Evidence Awal**:
>   * Tabel Aset Saya: [https://files.catbox.moe/we7emi.png](https://files.catbox.moe/we7emi.png)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -
<br>

### 🐞 [BUG] | Form Pengurangan Aktif di Draf, Tab Publish Keliru, dan Leads Kosong

> * **Menu**: Aset Saya (Developer) → List Aset Saya & Dashboard
> * **Status**: Open
> * **Huly**: **HULY-159** (parent `HULY-28`)
> * **Overview**: (1) Tombol Buka Formulir Pengesahan Pengurangan masih aktif pada aset berstatus Draft yang belum diajukan maupun tayang (JPMS-10010). (2) Tab Publish di Aset Saya ikut memuat aset berstatus Disetujui verifikasi, belum tayang (JPMS-10014, JPMS-10013, dan JPMS-10007). (3) Di Dashboard, tombol ringkasan tertulis Lihat 0 Leads padahal tabel di bawahnya menampilkan 3 data leads nasabah. Harusnya: Form pengurangan nonaktif di Draft, tab Publish hanya memuat aset tayang, dan tombol leads sesuai jumlah data leads yang ada.
> * **Expected**: Tombol pengurangan unit nonaktif di status Draft, tab Publish hanya memuat aset tayang, dan tombol leads Dashboard menampilkan angka sesuai jumlah leads (3)
> * **Actual**: Tombol Buka Formulir Pengesahan Pengurangan aktif di Draft (JPMS-10010), tab Publish menampilkan 3 aset belum tayang, dan tombol Dashboard tertulis Lihat 0 Leads
> * **Evidence Awal**:
>   * Form Pengurangan Aktif di Draf (`02`): `evidence_01_draft_pengurangan_aktif_redbox.png` (file lokal di folder issue `Developer/Aset Saya/List Aset Saya/02 - Form Pengurangan Aktif di Draf, Tab Publish Keliru, dan Leads Kosong`, siap upload inline Huly)
>   * Tab Publish Memuat Belum Tayang (`02`): `evidence_02_tab_publish_belum_tayang_redbox.png` (file lokal di folder issue `Developer/Aset Saya/List Aset Saya/02 - Form Pengurangan Aktif di Draf, Tab Publish Keliru, dan Leads Kosong`, siap upload inline Huly)
>   * Dashboard Tombol Lihat 0 Leads (`02`): `evidence_03_dashboard_leads_nol_redbox.png` (file lokal di folder issue `Developer/Aset Saya/List Aset Saya/02 - Form Pengurangan Aktif di Draf, Tab Publish Keliru, dan Leads Kosong`, siap upload inline Huly)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -
<br>

### 🐞 [BUG] | Row Jalan Depan pada Detail Aset Menampilkan Belum Tersedia

> * **Menu**: Aset Saya (Developer) → Detail Aset
> * **Status**: Open
> * **Huly**: HULY-147 (sudah diinput ke Huly — parent HULY-28)
> * **Overview**: Di halaman Detail Aset, lebar jalan depan yang sudah diisi belum tampil: (1) Kolom ROW JALAN DEPAN masih tertulis Belum tersedia, padahal saat pengajuan aset kolom Jalan Depan di Step 6 sudah diisi. Harusnya: Kolom ROW JALAN DEPAN menampilkan ukuran lebar jalan sesuai isian saat pengajuan (misal 6 m).
> * **Expected**: Kolom ROW JALAN DEPAN menampilkan lebar jalan sesuai isian saat pengajuan (misal 6 m)
> * **Actual**: Kolom ROW JALAN DEPAN masih tertulis Belum tersedia
> * **Evidence Awal**:
>   * Detail Row Jalan Depan: `evidence_01_detail_row_jalan_depan.png` (inline Huly)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -

<br>

### 🐞 [BUG] | Tabel Perbandingan Tidak Menampilkan Jumlah Kamar dan Melabeli Unit Subsidi sebagai Non Subsidi

> * **Menu**: Bandingkan (External) → Bandingkan Aset
> * **Status**: Done
> * **Huly**: HULY-149 (sudah diinput ke Huly — parent HULY-11)
> * **Overview**: Ditemukan 2 ketidaksesuaian pada halaman Bandingkan Properti: (1) Baris Kamar Tidur dan Kamar Mandi tampil "-" meski unit memiliki data kamar 3 KT dan 2 KM; (2) Baris Subsidi melabeli unit subsidi BSNS-10002 dan BSNS-10001 sebagai Non Subsidi. Harusnya: Baris Kamar Tidur, Kamar Mandi, dan status Subsidi tampil sesuai data masing-masing unit (3, 2, dan Subsidi).
> * **Expected**: (1) Baris Kamar Tidur tampil 3 dan Kamar Mandi tampil 2; (2) Baris Subsidi berlabel Subsidi
> * **Actual**: (1) Baris Kamar Tidur dan Kamar Mandi tampil "-"; (2) Baris Subsidi menampilkan Non Subsidi untuk kedua unit subsidi tersebut
> * **Evidence Awal**:
>   * Tabel Bandingkan Properti: `evidence_01_bandingkan_redbox.png` (inline Huly)
> * **Bukti Retest (Done)**:
>   * Tabel Bandingkan Properti (3 Des 2026): `screenshot-2026-12-03T06-45-09-408Z-fd686e4b.png` (inline komentar Huly)
> * **Catatan Retest**:
>   * Baris Kamar Tidur (3 KT) dan Kamar Mandi (2 KM) sudah tampil. Status Subsidi untuk `BSNS-10002` sudah tampil `Subsidi`, sedangkan `BSNS-10001` tampil `Non Subsidi` sesuai data unitnya (`subsidi=0`). Status Huly dipindahkan ke Done.
<br>

### 🐞 [BUG] | Unit Stok Nol Tidak Tampilkan Penanda Habis dan Tombol Peminatan Tetap Aktif

> * **Menu**: Aset Baru (External) → Detail Aset
> * **Status**: Dihapus / Batal Input
> * **Huly**: HULY-156 — DIHAPUS dari Huly 4 Des 2026 atas arahan Dani (digabung/disimpan sebagai draf)
> * **Overview**: Unit aset baru yang stoknya sudah habis (`0` unit di Internal) tetap tampil normal di katalog External tanpa penanda stok habis, dan tombol Ajukan Peminatan Unit masih aktif untuk diklik. Harusnya: Unit dengan stok `0` menampilkan keterangan stok habis serta menonaktifkan tombol Ajukan Peminatan Unit (atau tidak ditayangkan di katalog publik).
> * **Expected**: Aset dengan stok `0` menampilkan label stok habis atau tidak tayang, serta tombol Ajukan Peminatan Unit dinonaktifkan
> * **Actual**: Tidak ada penanda stok habis pada `MKSS-10005` dan tombol Ajukan Peminatan Unit tetap aktif
> * **Evidence Awal**:
>   * Unit Stok 0 Peminatan Aktif (`03`): `evidence_01_stok0_mkss10005_redbox.png` (file lokal di folder issue `External/Aset Baru/Detail Aset/03 - Unit Stok Nol Tidak Tampilkan Penanda Habis dan Tombol Peminatan Tetap Aktif`, diupload inline ke Huly)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -
<br>

### 🐞 [BUG] | Stok Unit Detail Aset Tampil Strip dan Ready Stock Muncul saat Stok Nol

> * **Menu**: Aset Baru (External) → Detail Aset
> * **Status**: Hold / Draf
> * **Huly**: Hold — tidak dinaikkan ke Huly 4 Des 2026 atas arahan Dani (simpan sebagai draf, Parent: HULY-8)
> * **Overview**: (1) Kolom STOK UNIT di halaman Detail Aset selalu menampilkan tanda strip (-), padahal unit masih punya stok dan di katalog tampil lencana SISA 1 UNIT (BSNS-10002). (2) Pada unit berstok 0 (MKSS-10005 dan JPMS-10014), lencana READY STOCK masih tampil dengan tombol Ajukan KPR / Form Leads dan Ajukan Pembiayaan aktif, serta kartu katalog tidak menampilkan penanda stok habis. Harusnya: Kolom STOK UNIT menampilkan angka sisa stok sebenarnya, sedangkan unit berstok 0 menampilkan keterangan habis dan menonaktifkan tombol pengajuan.
> * **Expected**: Kolom STOK UNIT menampilkan sisa stok aktual, dan unit berstok 0 menampilkan penanda habis serta menonaktifkan tombol pengajuan
> * **Actual**: Kolom STOK UNIT selalu menampilkan tanda strip (-), unit berstok 0 tetap berlabel READY STOCK tanpa tanda habis, dan tombol Ajukan KPR / Form Leads serta Ajukan Pembiayaan masih aktif
> * **Evidence Awal**:
>   * Stok Unit Detail Strip (`04`): `evidence_01_detail_stok_strip_redbox.png` (file lokal di folder issue `External/Aset Baru/Detail Aset/04 - Stok Unit Detail Aset Tampil Strip dan Ready Stock Muncul saat Stok Nol`, siap upload inline Huly)
>   * Detail Ready Stock di Stok 0 (`04`): `evidence_02_detail_ready_stock_stok_nol_redbox.png` (file lokal di folder issue `External/Aset Baru/Detail Aset/04 - Stok Unit Detail Aset Tampil Strip dan Ready Stock Muncul saat Stok Nol`, siap upload inline Huly)
>   * Card Katalog Stok 0 Tanpa Badge (`04`): `evidence_03_katalog_tanpa_badge_habis_redbox.png` (file lokal di folder issue `External/Aset Baru/Detail Aset/04 - Stok Unit Detail Aset Tampil Strip dan Ready Stock Muncul saat Stok Nol`, siap upload inline Huly)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -
<br>

### 🐞 [BUG] | Kolom Stok Unit Belum Tampil pada Detail Aset

> * **Menu**: Aset Baru (External) → Detail Aset
> * **Status**: Open
> * **Huly**: HULY-166 (sudah diinput ke Huly — parent HULY-8, Assignee: Aulia Ramadhan)
> * **Overview**: Kolom STOK UNIT pada bagian Informasi Spesifikasi Aset Baru hanya menampilkan tanda strip (-), padahal unit tersebut masih memiliki sisa stok (pada card katalog BSNS-10002 tampil lencana SISA 1 UNIT). Harusnya: Kolom STOK UNIT menampilkan angka sisa stok unit yang sebenarnya.
> * **Expected**: Kolom STOK UNIT menampilkan angka sisa stok aktual yang dimiliki unit tersebut
> * **Actual**: Kolom STOK UNIT hanya menampilkan tanda strip (-)
> * **Evidence Awal**:
>   * Kolom Stok Unit Strip (`05`): `evidence_01_detail_stok_strip_redbox.png` (file lokal di folder issue `External/Aset Baru/Detail Aset/05 - Kolom Stok Unit Belum Tampil pada Detail Aset`, diupload inline ke Huly)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -
<br>

### 🐞 [BUG] | Harga Coret Fiktif, Info Developer Kosong, Link Simulasi Salah, dan Data Petugas Statis Masih Tampil

> * **Menu**: Aset Baru (External) → Detail Aset
> * **Status**: Open
> * **Huly**: HULY-150 — DIHAPUS dari Huly 2 Des 2026 atas arahan Dani (simpan sebagai draf)
> * **Overview**: Ditemukan 5 kendala pada halaman detail aset baru: (1) Unit tanpa diskon tetap menampilkan harga coret fiktif 1,25x pada BSNS-10002 ([https://files.catbox.moe/m2igjc.png](https://files.catbox.moe/m2igjc.png)); (2) Kartu INFORMASI DEVELOPER REKANAN dan field ARAH HADAP menampilkan "-" ([https://files.catbox.moe/m2igjc.png](https://files.catbox.moe/m2igjc.png)); (3) Tombol Hitung Simulasi Lengkap pada unit subsidi mengirim parameter subsidi=0 ([https://files.catbox.moe/m2igjc.png](https://files.catbox.moe/m2igjc.png)); (4) Daftar Fasilitas Aset terduplikasi menjadi 2 grup bernomor ([https://files.catbox.moe/m2igjc.png](https://files.catbox.moe/m2igjc.png)); (5) Data petugas pendamping, WhatsApp, tab fasilitas wilayah, dan daftar Aset Serupa masih memakai data statis Faris Ramadhan, S.E. / KCP BSD dan mencampur kota lain ([https://files.catbox.moe/m2igjc.png](https://files.catbox.moe/m2igjc.png)). Harusnya: Harga coret hanya tampil jika ada diskon asli, info developer dan arah hadap tampil lengkap, unit subsidi meneruskan subsidi=1 ke simulasi, fasilitas tidak ganda, serta kontak petugas dan aset serupa sesuai lokasi unit.
> * **Expected**: (1) Tanpa harga coret jika tidak ada diskon; (2) Developer tampil One Prime dan ARAH HADAP terisi; (3) Tombol simulasi mengirim subsidi=1; (4) Fasilitas tidak ganda; (5) Kontak RM, WhatsApp, dan aset serupa sesuai lokasi unit
> * **Actual**: (1) Muncul harga coret 1,25x; (2) Developer dan ARAH HADAP tampil "-"; (3) Tombol simulasi mengirim subsidi=0; (4) Fasilitas terduplikasi 2 grup; (5) Seluruh unit memakai kontak Faris Ramadhan, S.E. / KCP BSD & tab BSD, serta aset serupa Bogor mencampur unit Kota Tangerang
> * **Evidence Awal**:
>   * Detail Aset Baru: [https://files.catbox.moe/m2igjc.png](https://files.catbox.moe/m2igjc.png)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -
<br>

### 🐞 [BUG] | Counter Filter Status Selalu Nol dan Nominal DP Card Salah

> * **Menu**: User Profile (External) → Daftar Peminatan
> * **Status**: Open
> * **Huly**: HULY-151 (sudah diinput ke Huly — parent HULY-41)
> * **Overview**: Ditemukan 2 kendala pada Daftar Peminatan Aset: (1) Angka semua tombol filter status selalu (0) meski sudah ada 5 pengajuan; (2) Card pengajuan #ENT-01m8-6606 menampilkan DP Minimal Rp 6.000.000 (5%), bukan Rp 12.000.000 (10%) sesuai input checkout. Harusnya: Angka filter status dan nominal DP card sesuai dengan data asli pengajuan.
> * **Expected**: (1) Counter filter sesuai jumlah data tiap status; (2) Card menampilkan DP Rp 12.000.000
> * **Actual**: (1) Kelima filter status tetap (0) meski saat diklik muncul 3 card; (2) Card #ENT-01m8-6606 tampil DP Minimal Rp 6.000.000
> * **Evidence Awal**:
>   * List Daftar Peminatan: `evidence_01_daftar_peminatan_list_redbox.png` (inline Huly)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * Retest 3 Des 2026: Masih gagal — kelima filter status tetap (0) kecuali saat status Pesanan Diproses (1), dan DP Minimal card masih 5% (Rp 37,5jt untuk aset Rp 750jt).
<br>

### 🐞 [BUG] | Status Card Nasabah Menggabungkan Empat Tahap dan Samakan Ditolak Jadi Cancel

> * **Menu**: User Profile (External) → Daftar Peminatan
> * **Status**: Open
> * **Huly**: **HULY-162** (parent `HULY-41`, Linked: `HULY-151`)
> * **Overview**: (1) Kelima filter status tetap (0) meski ada 11 data, dan card daftar menyatukan tahap Melengkapi Berkas, Disetujui, serta Akad sebagai Diproses; (2) Transaksi Ditolak (#ENT-01m8-8288) dan Batal (#ENT-01m8-2683) sama-sama tampil sebagai Cancel — Pembatalan Disetujui (Batal) dengan Refund 100% Selesai; (3) Saat transaksi sudah Booked (#ENT-01m8-4967), DOKUMEN RESMI masih tertulis SP3K Belum Diterbitkan dan memakai data KYC contoh; (4) Detail tiket Ditolak (#ENT-01m8-3641) memakai badge Dibatalkan, alasan template KOL > 2, Plafon Diajukan Rp 750.000.000 (bukan 675jt), dan CIF contoh. Harusnya: Tahap, SP3K, plafon, serta alasan penolakan atau pembatalan di nasabah tampil akurat sesuai status Internal.
> * **Expected**: Tahapan card daftar, status Ditolak vs Cancel, dokumen SP3K saat Booked, plafon Rp 675.000.000, dan alasan penolakan sinkron dengan data Internal
> * **Actual**: Empat tahap disatukan jadi Diproses, Ditolak disamakan dengan Cancel + Refund 100%, SP3K Belum Diterbitkan saat Booked, dan detail Ditolak tampilkan alasan template KOL > 2 serta plafon Rp 750.000.000
> * **Evidence Awal**:
>   * List External Filter & Cancel (`02`): `evidence_01_external_list_filter_cancel_redbox.png` (file lokal di folder issue `External/User Profile/Daftar Peminatan/02 - Status Card Nasabah Menggabungkan Empat Tahap dan Samakan Ditolak Jadi Cancel`, siap upload inline Huly)
>   * Detail Booked SP3K Belum Terbit (`02`): `evidence_02_external_booked_sp3k_belum_redbox.png` (file lokal di folder issue `External/User Profile/Daftar Peminatan/02 - Status Card Nasabah Menggabungkan Empat Tahap dan Samakan Ditolak Jadi Cancel`, siap upload inline Huly)
>   * Detail Ditolak Alasan Template (`02`): `evidence_03_external_ditolak_alasan_palsu_redbox.png` (file lokal di folder issue `External/User Profile/Daftar Peminatan/02 - Status Card Nasabah Menggabungkan Empat Tahap dan Samakan Ditolak Jadi Cancel`, siap upload inline Huly)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -
<br>

### 🐞 [BUG] | Pembatalan Otomatis karena Stok Habis Menampilkan Alasan Penolakan Kredit

> * **Menu**: User Profile (External) → Daftar Peminatan
> * **Status**: Open
> * **Huly**: HULY-160 (sudah diinput ke Huly — parent HULY-41, Assignee: Aulia Ramadhan)
> * **Overview**: (1) Transaksi nasabah (#ENT-01m8-0495) yang sudah mencapai tahap Disetujui lalu dibatalkan otomatis karena stok unit habis tampil sebagai Terminal State: Dibatalkan • Tahap 1. (2) Banner utama menampilkan Pengajuan Peminatan Pembiayaan Tidak Disetujui dengan alasan Analisis & Scoring Kelayakan (DSR threshold) dan label Keputusan Final Komite Pembiayaan. (3) Bagian bawah detail ikut menampilkan panel Keterbukaan Syariah: Dasar Keputusan Penolakan. Harusnya: Halaman detail transaksi yang dibatalkan otomatis akibat stok habis menampilkan keterangan bahwa kuota unit sudah habis tanpa narasi penolakan kelayakan kredit.
> * **Expected**: Halaman detail transaksi yang dibatalkan otomatis akibat stok habis menampilkan alasan bahwa unit properti sudah habis terjual tanpa banner penolakan kredit
> * **Actual**: Halaman detail #ENT-01m8-0495 menampilkan Terminal State: Dibatalkan • Tahap 1, banner Tidak Disetujui (DSR threshold), dan panel Keterbukaan Syariah: Dasar Keputusan Penolakan
> * **Evidence Awal**:
>   * Auto-Cancel Alasan Penolakan Kredit (`03`): `evidence_01_autocancel_alasan_kredit_redbox.png` (file lokal di folder issue `External/User Profile/Daftar Peminatan/03 - Pembatalan Otomatis karena Stok Habis Menampilkan Alasan Penolakan Kredit`, siap upload inline Huly)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -
<br>

### 🐞 [BUG] | Akun Developer yang Disetujui Tetap Menampilkan Menu Nasabah di Dropdown Profil

> * **Menu**: User Profile (External) → Pengajuan Developer
> * **Status**: Open
> * **Huly**: **HULY-168** (parent `HULY-27`, Assignee: **Aulia Ramadhan**)
> * **Overview**: Setelah akun nasabah mengajukan pendaftaran sebagai mitra pengembang (**PT. Agung Jaya**, **DEV-REG-2026-000014**) dan statusnya sudah **Disetujui**, menu dropdown profil di pojok kanan atas tetap menampilkan menu nasabah (**Daftar Peminatan**, **Aset Disimpan**, **Profil & Berkas**, **Pengaturan & Keamanan**, **Keluar**) tanpa **Dashboard Developer**. Harusnya: Akun nasabah yang pengajuan developer-nya sudah **Disetujui** hanya menampilkan **Dashboard Developer** dan **Keluar** pada dropdown profil.
> * **Expected**: Dropdown profil hanya menampilkan menu **Dashboard Developer** dan **Keluar** sesuai role developer aktif
> * **Actual**: Status pengajuan sudah **Disetujui**, namun dropdown profil masih menampilkan menu nasabah tanpa **Dashboard Developer**
> * **Evidence Awal**:
>   * Pengajuan Disetujui tapi Dropdown Menu Nasabah: `evidence_01_pengajuan_disetujui_menu_nasabah_redbox.png` (inline Huly)
>   * Referensi Expected Dropdown Dashboard Developer: `evidence_02_expected_menu_dashboard_developer.png` (inline Huly)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -
<br>

### 🐞 [BUG] | Pencarian Tidak Mencocokkan Nama Developer dan Filter Harga Terbalik Direset Tanpa Validasi

> * **Menu**: Aset Baru (External) → Katalog
> * **Status**: Open
> * **Huly**: HULY-152 — DIHAPUS dari Huly 2 Des 2026 atas arahan Dani
> * **Overview**: Ditemukan 2 kendala pada pencarian dan filter katalog Aset Baru: (1) Pencarian menggunakan nama developer resmi (One Prime atau Permata) selalu menghasilkan 0 aset ([https://files.catbox.moe/ghbvgl.png](https://files.catbox.moe/ghbvgl.png)); (2) Saat mengisi harga Minimum lebih besar dari Maksimum, filter langsung terhapus otomatis tanpa pesan validasi ([https://files.catbox.moe/ghbvgl.png](https://files.catbox.moe/ghbvgl.png)). Harusnya: Pencarian keyword dapat menemukan aset berdasarkan nama developer, dan input harga terbalik dicegah dengan pesan peringatan yang jelas.
> * **Expected**: (1) Pencarian "One Prime" menampilkan unit milik developer One Prime; (2) Pengisian Minimum > Maksimum menampilkan pesan validasi rentang harga
> * **Actual**: (1) Pencarian "One Prime" dan "Permata" menghasilkan 0 unit; (2) Pengisian Minimum > Maksimum langsung menghapus parameter filter dan menampilkan ulang seluruh 8 aset tanpa peringatan
> * **Evidence Awal**:
>   * Pencarian Developer Katalog: [https://files.catbox.moe/ghbvgl.png](https://files.catbox.moe/ghbvgl.png)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -
<br>

### 🐞 [BUG] | Data Kamar dan Nama Proyek Belum Tampil

> * **Menu**: Aset Baru (External) → Form Pengajuan Peminatan
> * **Status**: Done
> * **Huly**: HULY-153 (sudah diinput ke Huly — parent HULY-8, linked HULY-110)
> * **Overview**: Ditemukan 2 kendala pada Tahap 1 Form Pengajuan Peminatan: (1) Pada card unit, kolom KAMAR tampil "-" padahal unit memiliki data kamar; (2) Pada blok INFORMASI PENGEMBANG & PROYEK, kolom NAMA PROYEK tampil "-" padahal unit memiliki proyek Vimala Hils. Harusnya: Card unit menampilkan KAMAR 3 KT / 2 KM dan NAMA PROYEK Vimala Hils sesuai data asli unit.
> * **Expected**: (1) Card unit tampil KAMAR 3 KT / 2 KM; (2) Blok info pengembang tampil NAMA PROYEK Vimala Hils
> * **Actual**: (1) Card unit tampil KAMAR "-"; (2) Blok info pengembang tampil NAMA PROYEK "-"
> * **Evidence Awal**:
>   * Form Pengajuan Peminatan: `evidence_01_checkout_form_redbox.png` (inline Huly)
> * **Bukti Retest (Done)**:
>   * Form Pengajuan Peminatan (3 Des 2026): `screenshot-2026-12-03T06-44-52-384Z-cef90f84.png` (inline komentar Huly)
> * **Catatan Retest**:
>   * Kolom Kamar (`3 KT + 2 KM`) dan Nama Proyek (`Vimala Hils`) di Tahap 1 form pengajuan peminatan sudah tampil sesuai data unit `BSNS-10002`. Status Huly dipindahkan ke Done.
<br>

### 🐞 [BUG] | Info Developer, Arah Mata Angin, Destinasi, dan Fasilitas Kamar Belum Tampil

> * **Menu**: Aset Saya (Developer) → Detail Aset
> * **Status**: Open
> * **Huly**: HULY-154 — DIHAPUS dari Huly 2 Des 2026 atas arahan Dani (simpan sebagai draf)
> * **Overview**: Ada 4 info yang belum tampil di halaman Detail Aset: (1) Kolom Kode Developer, Pengembang Mitra, Cabang Pengampu, dan PIC Developer masih tertulis Belum tersedia, padahal data developer sudah ada; (2) Pilihan Arah Mata Angin (Selatan) dari Step 6 tidak muncul di bagian Spesifikasi Unit; (3) Destinasi Strategis yang ditambahkan di Step 5 tidak muncul di bagian Lokasi & Titik Koordinat Presisi; (4) Di bagian Fasilitas Unit & Kawasan Klaster, hanya tampil 6 fasilitas karena Kamar Tidur dan Kamar Mandi hilang (saat pengajuan memilih 8 fasilitas). Harusnya: Info developer, Arah Mata Angin, Destinasi Strategis, dan ke-8 fasilitas tampil lengkap sesuai pengajuan dan akun developer.
> * **Expected**: (1) Kode Developer, Pengembang Mitra, Cabang Pengampu, dan PIC Developer terisi sesuai akun; (2) Arah Mata Angin tampil Selatan; (3) Destinasi Strategis RSUD Tabanan tampil; (4) Ke-8 fasilitas terpilih tampil termasuk Kamar Tidur dan Kamar Mandi.
> * **Actual**: (1) Keempat kolom info developer dan cabang masih tertulis Belum tersedia; (2) Arah Mata Angin tidak tampil; (3) Destinasi Strategis tidak tampil; (4) Hanya 6 fasilitas tampil tanpa Kamar Tidur dan Kamar Mandi.
> * **Evidence Awal**:
>   * Detail Identitas & Spesifikasi Unit: `evidence_01_detail_mitra_spesifikasi_redbox.png` (inline Huly)
>   * Detail Lokasi & Fasilitas Unit: `evidence_02_detail_lokasi_fasilitas_redbox.png` (inline Huly)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -
<br>

### 🐞 [BUG] | Card Unit Fisik Terdaftar Menampilkan Nol

> * **Menu**: Aset Saya (Developer) → Master Hierarki Aset
> * **Status**: Open
> * **Huly**: HULY-155 (sudah diinput ke Huly — parent HULY-28)
> * **Overview**: Di halaman Kelola Master Hierarki Aset, jumlah unit pada ringkasan atas tidak cocok dengan data stok: (1) Card Unit Fisik Terdaftar selalu tampil 0 Unit Fisik (0 Publish, 0 Siap, 0 Draft); (2) Padahal di daftar bawahnya, Total Stok tiap tipe unit sudah terisi (2 Unit, 3 Unit, 22 Unit) dan unit sudah terdaftar di Aset Saya. Harusnya: Card Unit Fisik Terdaftar menampilkan jumlah unit dan rincian statusnya (Publish, Siap, Draft) sesuai data asli.
> * **Expected**: Card Unit Fisik Terdaftar menampilkan jumlah unit fisik terdaftar beserta rincian Publish, Siap, dan Draft sesuai data asli
> * **Actual**: Card Unit Fisik Terdaftar selalu menampilkan 0 Unit Fisik (0 Publish • 0 Siap • 0 Draft) meski unit dan stok sudah tercatat
> * **Evidence Awal**:
>   * Card Unit Fisik Terdaftar: `evidence_01_hierarki_card_unit_nol_redbox.png` (inline Huly)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -
<br>

### 🐞 [BUG] | Dropdown Kantor Cabang Pengampu pada Form Tambah Developer Hanya Menampilkan Menara BTN

> * **Menu**: Developer → List Developer → Create Developer
> * **Status**: Open
> * **Huly**: BSN_I-205 (sudah diinput ke Huly — parent BSN_I-7)
> * **Overview**: Pada form Tambah Developer, pilihan pada dropdown Kantor Cabang BSN Pengampu (Supervisi) hanya menampilkan "Menara BTN" saja, padahal di menu Offices terdapat 35 kantor cabang terdaftar. Harusnya: Dropdown Kantor Cabang BSN Pengampu (Supervisi) menampilkan seluruh kantor cabang BSN yang terdaftar.
> * **Expected**: Dropdown Kantor Cabang BSN Pengampu (Supervisi) menampilkan seluruh daftar kantor cabang terdaftar (35 kantor)
> * **Actual**: Dropdown Kantor Cabang BSN Pengampu (Supervisi) hanya menampilkan satu pilihan, yaitu "Menara BTN"
> * **Evidence Awal**:
>   * Dropdown Kantor Cabang Pengampu: `evidence_01_dropdown_kantor_pengampu_redbox.png` (inline Huly)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -

### 🐞 [BUG] | Card Realisasi Akad Pembiayaan Menampilkan 0 Closing Akad meskipun Plafon Cair Rp 9,0 Miliar

> * **Menu**: Developer → Dashboard Developer
> * **Status**: Open
> * **Huly**: BSN_I-207 (sudah diinput ke Huly — parent BSN_I-52)
> * **Overview**: Card Realisasi Akad Pembiayaan masih menampilkan "0 Closing Akad" karena datanya diambil dari tiket status Akad, padahal Plafon Cair YTD sudah tercatat Rp 9,0 Miliar serta grafik dan tabel sudah mencatat 5 akad dari tiket status Booked. Harusnya: Jumlah Closing Akad pada card Realisasi Akad Pembiayaan mengambil data dari tiket status Booked (5 Closing Akad) agar sesuai dengan Plafon Cair YTD, grafik, dan tabel.
> * **Expected**: Card Realisasi Akad Pembiayaan menghitung jumlah Closing Akad dari tiket status Booked (5 Closing Akad), sesuai dengan Plafon Cair YTD, grafik, dan tabel
> * **Actual**: Card Realisasi Akad Pembiayaan masih menghitung jumlah Closing Akad dari tiket status Akad sehingga tampil 0 Closing Akad, meskipun Plafon Cair YTD tercatat Rp 9,0 Miliar serta grafik dan tabel mencatat 5 akad
> * **Evidence Awal**:
>   * Card Realisasi Akad Pembiayaan: `evidence_01_dashboard_closing_akad_redbox.png` (inline Huly)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -

### 🐞 [BUG] | Filter Segmen Hasilkan Nol Data dan Filter Kantor Wilayah Hanya Menara BTN

> * **Menu**: Developer → List Developer
> * **Status**: Open
> * **Huly**: BSN_I-208 (sudah diinput ke Huly — parent BSN_I-7)
> * **Overview**: (1) Filter Subsidi maupun Non Subsidi selalu menampilkan 0 data karena seluruh baris pada kolom Segmen tertulis "Segmen belum diisi" (termasuk pengajuan yang sudah disetujui), dan opsi gabungan "Subsidi & Non Subsidi" belum tersedia. (2) Pilihan pada filter Semua Kantor Wilayah hanya menampilkan "Menara BTN" saja, padahal data developer di tabel berasal dari beberapa kantor cabang. Harusnya: Filter segmen dapat menyaring developer sesuai segmen yang tersimpan (termasuk opsi "Subsidi & Non Subsidi"), dan filter kantor wilayah menampilkan seluruh kantor terdaftar.
> * **Expected**: Kolom Segmen terisi sesuai data developer sehingga filter Segmen (termasuk opsi "Subsidi & Non Subsidi") menyaring data dengan benar, dan filter Kantor Wilayah menampilkan seluruh kantor terdaftar
> * **Actual**: Seluruh baris tertulis "Segmen belum diisi" sehingga filter Segmen selalu menampilkan 0 data, dan filter Kantor Wilayah hanya menampilkan "Menara BTN"
> * **Evidence Awal**:
>   * Filter Segmen 0 Hasil: `evidence_01_filter_segmen_nol_redbox.png` (inline Huly)
>   * Kolom Segmen Kosong & Filter Kantor Wilayah Hanya Menara BTN: `evidence_02_filter_kantor_wilayah_menara_btn_redbox.png` (inline Huly)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -

### 🐞 [BUG] | Total Pipeline Aktif Tidak Sesuai Jumlah Tiket di Card Tahapan

> * **Menu**: Dashboard → Dashboard Aset Baru
> * **Status**: Done
> * **Huly**: BSN_I-220 (Done 4 Des 2026 — parent BSN_I-27)
> * **Overview**: Angka Total Pipeline Aktif tertulis 7 Tiket • Rp 14,67 M, padahal jika dijumlahkan dari ketiga card tahapan aktif di bawahnya (Melengkapi Berkas 2 tiket, Proses 1 tiket, dan Booked 5 tiket) totalnya adalah 8 Tiket • Rp 14,79 M. Selisih ini muncul karena total aktif ikut dikurangi 1 tiket Cancel (Rp 0,12 M). Harusnya: Total Pipeline Aktif menjumlahkan seluruh tiket di tahapan aktif saja (8 Tiket • Rp 14,79 M) tanpa dikurangi tiket Cancel.
> * **Expected**: Total Pipeline Aktif menampilkan hasil penjumlahan seluruh card tahapan aktif (8 Tiket • Rp 14,79 M) tanpa dikurangi tiket Cancel
> * **Actual**: Total Pipeline Aktif menampilkan 7 Tiket • Rp 14,67 M karena ikut dikurangi 1 tiket Cancel (Rp 0,12 M)
> * **Evidence Awal**:
>   * Total Pipeline Aktif 7 Tiket: `evidence_01_total_pipeline_aktif_redbox.png` (inline Huly)
> * **Bukti Retest (Done)**:
>   * `retest_done_2026-12-04.png` (file lokal di folder issue `01 - Total Pipeline Aktif Tidak Sesuai Jumlah Tiket di Card Tahapan`)
> * **Catatan Retest**:
>   * Retest 4 Des 2026: Done — Total Pipeline Aktif sudah tampil 15 Tiket • Rp 18,79 M sesuai penjumlahan Melengkapi Berkas (2), Proses (1), dan Booked (12).

### 🐞 [BUG] | Kolom Tabel Entitas Developer Ganda dan Tidak Sejajar dengan Total Rekonsiliasi

> * **Menu**: Dashboard → Dashboard Aset Baru
> * **Status**: Done
> * **Huly**: BSN_I-221 (Done 4 Des 2026 — parent BSN_I-27)
> * **Overview**: Pada tabel Ringkasan Performa & Agregasi Entitas Developer, kolom tahapan tiket muncul ganda menjadi 8 kolom sehingga angka tiap developer tidak sejajar dengan baris Total Rekonsiliasi di bagian bawah. Nilai per developer masuk ke 4 kolom kanan (4 kolom kiri tampil 0 Tkt semua), sedangkan Total Rekonsiliasi mengisi 4 kolom kiri dan menampilkan tanda "-" di 4 kolom kanan. Harusnya: Tabel hanya memiliki 1 set kolom tahapan yang rapi sehingga angka per developer sejajar lurus dengan baris Total Rekonsiliasi.
> * **Expected**: Tabel hanya menampilkan 1 set kolom tahapan yang sejajar lurus antara rincian setiap developer dan baris Total Rekonsiliasi
> * **Actual**: Kolom tahapan muncul ganda (8 kolom); angka tiap developer mengisi 4 kolom kanan (4 kolom kiri 0 Tkt), sedangkan Total Rekonsiliasi mengisi 4 kolom kiri dan tampil "-" di 4 kolom kanan
> * **Evidence Awal**:
>   * Tabel Entitas Developer 8 Kolom: `evidence_01_tabel_entitas_developer_redbox.png` (inline Huly)
> * **Bukti Retest (Done)**:
>   * `retest_done_2026-12-04.png` (file lokal di folder issue `02 - Kolom Tabel Entitas Developer Ganda dan Tidak Sejajar dengan Total Rekonsiliasi`)
> * **Catatan Retest**:
>   * Retest 4 Des 2026: Done — Kolom tabel Entitas Developer sudah tampil 1 set rapi dan sejajar dengan baris Total Halaman Ini.

### 🐞 [BUG] | Card Mitra Pengembang PKS Aktif Tidak Sesuai Peringkat Provinsi dan List Developer

> * **Menu**: Dashboard → Dashboard Aset Baru
> * **Status**: Done
> * **Huly**: BSN_I-222 (Done 4 Des 2026 — parent BSN_I-27)
> * **Overview**: Card ringkasan atas menampilkan 4 Mitra Pengembang PKS Aktif, namun angkanya tidak cocok dengan data lain: panel Peringkat Mitra per Provinsi di sebelahnya menulis 5 Developer (3 Jawa Barat + 2 DKI Jakarta), dan di menu List Developer tercatat 23 mitra aktif yang semuanya belum memiliki nomor PKS. Harusnya: Jumlah dan keterangan pada card mitra atas sinkron dengan panel peringkat provinsi maupun data asli di List Developer.
> * **Expected**: Angka dan label pada card mitra atas sesuai dengan data mitra aktif dan PKS terdaftar di List Developer serta sinkron dengan panel peringkat provinsi
> * **Actual**: Card atas menulis 4 Mitra Pengembang PKS Aktif, panel peringkat menulis 5 Developer, sedangkan di List Developer terdapat 23 mitra aktif dengan 0 PKS
> * **Evidence Awal**:
>   * Card Mitra PKS Aktif vs Peringkat Provinsi: `evidence_01_card_mitra_pks_redbox.png` (inline Huly)
> * **Bukti Retest (Done)**:
>   * `retest_done_2026-12-04.png` (file lokal di folder issue `03 - Card Mitra Pengembang PKS Aktif Tidak Sesuai Peringkat Provinsi dan List Developer`)
> * **Catatan Retest**:
>   * Retest 4 Des 2026: Done — Card atas sudah menampilkan 24 Mitra sesuai total mitra aktif di List Developer.

### 🐞 [BUG] | Card Total Plafond Aset Terdaftar Menampilkan Nilai Tiket Bukan Total Nilai Aset

> * **Menu**: Dashboard → Dashboard Aset Baru
> * **Status**: Done
> * **Huly**: BSN_I-223 (Done 4 Des 2026 — parent BSN_I-27)
> * **Overview**: Card kanan atas bertuliskan Rp 14,9 M — Total Plafond Aset Terdaftar, padahal angka Rp 14,9 M adalah total nominal pengajuan dari 9 tiket. Total nilai seluruh 38 aset terdaftar di menu Aset Baru dan bagian Distribusi Tipe Properti Aset adalah Rp 28,4 Miliar. Harusnya: Card Total Plafond Aset Terdaftar menampilkan nilai total aset terdaftar sebenarnya (Rp 28,4 Miliar), atau labelnya disesuaikan jika memang menghitung total nominal tiket.
> * **Expected**: Card Total Plafond Aset Terdaftar menampilkan nilai sesuai total harga aset terdaftar (Rp 28,4 Miliar) atau menggunakan label yang sesuai dengan data nominal tiket
> * **Actual**: Card Total Plafond Aset Terdaftar menampilkan Rp 14,9 M (total pengajuan 9 tiket Rp 14,91 M), berbeda dari total nilai aset terdaftar Rp 28,4 Miliar
> * **Evidence Awal**:
>   * Card Total Plafond Aset Terdaftar Rp 14,9 M: `evidence_01_card_total_plafond_redbox.png` (inline Huly)
> * **Bukti Retest (Done)**:
>   * `retest_done_2026-12-04.png` (file lokal di folder issue `04 - Card Total Plafond Aset Terdaftar Menampilkan Nilai Tiket Bukan Total Nilai Aset`)
> * **Catatan Retest**:
>   * Retest 4 Des 2026: Done — Card Total Plafond Aset Terdaftar sudah menampilkan Rp 31,7 M sesuai total 44 aset terdaftar di Aset Baru dan Distribusi Tipe Properti Aset.

### 🐞 [BUG] | Nilai Akumulasi Grafik Penyebaran Nominal Portofolio Selalu Nol

> * **Menu**: Dashboard → Dashboard Aset Baru
> * **Status**: Done
> * **Huly**: BSN_I-224 (Done 4 Des 2026 — parent BSN_I-27)
> * **Overview**: Pada grafik Penyebaran Nominal Portofolio (Miliar Rupiah), meskipun batang grafik sudah menampilkan nominal (seperti 5,5M, 0,3M, 9M, dan 0,1M), ringkasan Akumulasi s.d. 3 Des 2026 di pojok kanan bawah selalu menampilkan Rp 0,00 Miliar di pilihan MTD (Bulan Ini), Q4 2026, maupun YTD 2026. Harusnya: Ringkasan Akumulasi menampilkan jumlah nominal portofolio sesuai periode grafik yang dipilih, bukan Rp 0,00 Miliar.
> * **Expected**: Nilai Akumulasi di pojok kanan bawah grafik menampilkan total nominal portofolio sesuai periode MTD, Q4 2026, maupun YTD 2026 yang aktif
> * **Actual**: Nilai Akumulasi s.d. 3 Des 2026 selalu menampilkan Rp 0,00 Miliar pada ketiga pilihan periode meskipun batang grafik terisi nominal
> * **Evidence Awal**:
>   * Akumulasi Grafik Portofolio Rp 0,00 Miliar: `evidence_01_akumulasi_portofolio_nol_redbox.png` (inline Huly)
> * **Bukti Retest (Done)**:
>   * `retest_done_2026-12-04.png` (file lokal di folder issue `05 - Nilai Akumulasi Grafik Penyebaran Nominal Portofolio Selalu Nol`)
> * **Catatan Retest**:
>   * Retest 4 Des 2026: Done — Ringkasan Akumulasi Tahun 2026 pada grafik Penyebaran Nominal Portofolio sudah tampil Rp 21,96 Miliar sesuai total batang grafik.

<br>

### 🐞 [BUG] | Form Input Lead Memilih Unit Stok Nol dan Menampilkan Unit Belum Tayang

> * **Menu**: Leads Saya (Developer) → Input Lead Baru
> * **Status**: Open
> * **Huly**: **HULY-164** (parent `HULY-31`)
> * **Overview**: (1) Saat membuka Input Lead Baru di Portal Developer, Unit Terpilih otomatis mengisi JPMS-10014 (Citra Residence - Harmoni - Tipe 40/50) padahal stoknya 0 tersedia dan statusnya Belum Publish. (2) Saat menekan Ubah Unit, modal Pilih & Ganti Aset Unit Properti tetap memuat unit berstatus Review (JPMS-10011, JPMS-10012) dan Draft (JPMS-10010). (3) Keterangan footer menulis Menampilkan 12 dari 12 unit portofolio tersedia sehingga menyamakan unit stok 0, Belum Publish, Review, dan Draft sebagai unit tersedia. Harusnya: Form hanya memilih otomatis dan menampilkan unit Publish yang stoknya lebih dari 0.
> * **Expected**: Hanya unit Publish dengan stok lebih dari 0 yang terpilih otomatis dan muncul pada modal Pilih & Ganti Aset Unit Properti
> * **Actual**: Unit Terpilih otomatis terisi JPMS-10014 (stok 0 dan Belum Publish) dan modal memuat 12 dari 12 unit termasuk status Draft dan Review
> * **Evidence Awal**:
>   * Input Lead Otomatis Unit Stok 0 (`01`): `evidence_01_input_lead_stok_nol_redbox.png` (file lokal di folder issue `Developer/Leads Saya/01 - Form Input Lead Memilih Unit Stok Nol dan Menampilkan Unit Belum Tayang`, siap upload inline Huly)
>   * Modal Ganti Unit Memuat Draft & Review (`01`): `evidence_02_modal_ganti_unit_nonaktif_redbox.png` (file lokal di folder issue `Developer/Leads Saya/01 - Form Input Lead Memilih Unit Stok Nol dan Menampilkan Unit Belum Tayang`, siap upload inline Huly)
> * **Bukti Retest (Done)**:
>   * -
> * **Catatan Retest**:
>   * -
