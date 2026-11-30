---
tags:
  - SIT
  - BSN
  - QA
  - TestCase
  - Standard
date: 2026-11-30
project: BSN Lelang & Aset Baru
type: standard
---

# 📋 SIT BSN - Format & Standar Penulisan Test Case (`Script Test BSN .xlsx`)

> Panduan baku pembuatan dan pembaruan Script Test Case SIT untuk project **BSN (Internal, External, & Portal Developer)**.
> File Master Excel: `D:\Project\BSN\Fase 1\SIT\Script Test BSN .xlsx`

---

## 1. Struktur Workbook & Sheet

Workbook `Script Test BSN .xlsx` terdiri dari **3 sheet utama** mengikuti portal aplikasi:
1. **`Script Internal`** — Admin BSN (`Terasrumah Admin`)
2. **`Script External`** — User / Pembeli publik
3. **`Script Portal Developer`** — Mitra Developer

### Kolom Wajib (9 Kolom Berurutan)
| Kolom | Header | Aturan Isi |
| :---: | :--- | :--- |
| **A** | `No` | Nomor urut modul (`1`, `2`, `3`, ...), di-**merge vertikal** per Menu |
| **B** | `Menu` | Nama menu utama, di-**merge vertikal** per Menu |
| **C** | `Sub Menu` | Nama sub-menu (di-**merge vertikal** per Sub Menu; kosong + di-merge jika Menu tidak punya Sub Menu) |
| **D** | `Test Case` | Judul Test Case dengan kata kerja aktif **`Me-`** |
| **E** | `Scenario` | Langkah pengguna yang singkat & mengikuti **2 Rumus Tim** |
| **F** | `Expected Result` | Hasil yang diharapkan (**tepat 1 kalimat**) |
| **G** | `Actual Result` | **Kosongkan** (diisi saat eksekusi SIT) |
| **H** | `Test Status \n( P = Passed, F = Failed )` | **Kosongkan** (diisi saat eksekusi SIT) |
| **I** | `Remark` | **Kosongkan** |

---

## 2. Aturan Judul (`Test Case`)

* Wajib diawali **kata kerja aktif `Me-`**:
  * `Membuka ...`, `Memilih ...`, `Mencari ...`, `Memfilter ...`, `Mereset ...`, `Menambahkan ...`, `Mengubah ...`, `Melihat ...`, `Menghapus ...`, `Menyetujui ...`, `Menolak ...`, `Mengunduh ...`, `Mengunggah ...`, `Mengajukan ...`, `Menyimpan ...`
* **Simple, natural, dan bebas kata mubazir** (hindari pengulangan nama halaman di setiap judul jika kolom `Sub Menu` sudah jelas, dan hindari embel-embel `"pada ..."` jika tanpa keterangan lokasi sudah cukup jelas).
* Contoh bagus:
  * `Membuka halaman List Developer`
  * `Mencari developer dengan keyword sesuai`
  * `Menambahkan data proyek`, `Menambahkan data klaster`, `Menambahkan data tipe unit`
  * `Menambahkan mitra developer baru`
  * `Menyetujui pengajuan mitra developer`

### Urutan TC pada Halaman Utama / Tabel List (`Strict Top-to-Bottom UI Order`)
Susun Test Case berurutan persis mengikuti letak komponen di UI dari atas ke bawah:
1. **Buka halaman** (`Klik menu ...`).
2. **Tombol header** bila ada (misal `Unduh Laporan Leads`).
3. **Summary Cards dibuat 1 TC per card** (tidak digabung menjadi satu):
   * `Test Case`: `Menampilkan data card <Nama Card>`
   * `Scenario`: `Cek card <Nama Card>`
4. **Kontrol Daftar (Tab Status, Search, Filter, Reset)** sesuai urutan visual dari atas ke bawah:
   * Contoh `Aset Saya`: Search → Filter → Reset → Tab Status (karena tab berada di bawah filter) → Filter pada klaster.
   * Contoh `Leads Saya`: Tab Status → Search → Filter (karena tab berada di atas search).
   * **Dropdown Urutan/Sortir digabung ke TC Filter** (`Pilih proyek - Pilih urutan`), tidak dibuat TC *"Mengurutkan..."* terpisah.
5. **Aksi per Baris Tabel** (misal `Lihat Detail`).
6. **Pagination** di paling bawah daftar (`Melakukan pagination data <objek>` | `Klik pagination`).

---

## 3. Aturan Penulisan `Scenario` (Pola Asli Tim BSN)

Penulisan `Scenario` mengikuti **2 rumus** berdasarkan jenis aksinya:

### A. Aksi Langsung → **1 Baris Horizontal dengan ` - `**
Berlaku untuk: *Buka halaman, Klik tab, Search, Filter, Reset Filter, Download, Detail, Edit/Approve singkat*.

* **Buka halaman (TC #1)**: `Klik menu <Menu> - Klik sub menu <Sub Menu>` *(TC #2 ke bawah jangan mengulang langkah navigasi ini)*.
* **Tab status**: `Klik tab status selain Semua` *(atau sebut nama tabnya, misal `Klik tab Menunggu Approval, Disetujui, atau Ditolak`)*.
* **Search valid**: `Input <objek pencarian>` *(+ `- Klik button Cari` / `- Klik button Terapkan` jika ada tombolnya)*.
* **Search tidak valid**: `Input kata kunci tidak ada pada list` *(+ `- Klik button Cari` jika ada)*.
* **Filter sesuai**: `Pilih <filter 1> - Pilih <filter 2>` *(+ tombol terapkan/cari jika ada)*.
* **Filter tidak sesuai**: `Pilih filter yang tidak sesuai` *(+ tombol terapkan/cari jika ada)*.
* **Reset filter**: `Klik button Reset` / `Klik button Atur Ulang`.
* **Detail / Download / Approve Tabel**: `Klik button Detail`, `Klik button Unduh Laporan`, `Klik button Setujui - Klik button Setujui pada pop up`.

### B. Form Panjang / Multi-Step → **Poin Vertikal `- ...` (2–4 Kata per Baris)**
Berlaku untuk: *Wizard Step 1–6, Create Developer, Tindak Lanjut Leads, Pengurangan Stok, Ubah Profil/Sandi*.

* Tetap jabarkan ke bawah per poin `- ...`, namun **tiap baris cukup 2–5 kata sehari-hari** (tanpa label UI panjang/kaku, tanpa `/`, tanpa `(opsional)`, dan tanpa menumpuk banyak field dalam 1 kalimat).
* **Pelengkap Wajib untuk Form Wizard Multi-Step** (`Input Aset Baru`, `Input Leads`, `Peminatan External`):
  * **Modal Ubah Unit pada Step 1** *(jika tersedia tombol `Ubah Unit`)*: `Mengubah unit properti pada Step 1`.
  * **Simpan sebagai Draft** *(jika memang ada tombolnya seperti `Input Aset Baru` & `Input Leads` — jangan dihapus)*: `Menyimpan pengajuan ... sebagai Draft`.
  * **Navigasi Mundur**: `Kembali ke step sebelumnya saat ...` dengan `Scenario`: `Klik button Sebelumnya`.

```text
- Klik button + Input Aset Baru
- Pilih developer
- Pilih tipe aset
- Pilih proyek
- Pilih klaster
- Input stok unit
- Klik button Selanjutnya
```

---

## 4. Aturan `Expected Result`

* Wajib **tepat 1 kalimat** per Test Case.
* Awali dengan **`Berhasil ...`** untuk skenario sukses, atau **`Menampilkan ...`** untuk kondisi kosong (*empty state*) pada Search & Filter.
* Ringkas tanpa mendaftar puluhan detail kecil di UI.
* Contoh:
  * `Berhasil menampilkan halaman Daftar Mitra Developer Terdaftar beserta summary card dan tabel data`
  * `Menampilkan tabel kosong dengan keterangan data tidak ditemukan`
  * `Berhasil menyetujui pengajuan developer dan mengubah status menjadi Disetujui`

---

## 5. Cakupan & Batasan Test Case (Scope Rules)

1. **Zero Negative Case (Kecuali Search & Filter)**:
   * Jangan membuat negative case untuk validasi field wajib/kosong, format file, ukuran file, atau karakter password — kecuali diminta khusus.
   * Negative case hanya dibuat untuk **Search** (`keyword tidak valid` / `tidak ada pada list`) dan **Filter** (`kombinasi filter tidak sesuai`).
2. **Aturan Pagination & Interaksi Mikro**:
   * **Halaman Tabel Utama Portal Developer**: Sertakan **1 TC Pagination ringkas** di baris paling akhir halaman (`Test Case`: `Melakukan pagination data <objek>`, `Scenario`: `Klik pagination`, `Expected Result`: `Berhasil menampilkan daftar <objek> sesuai halaman yang dipilih`).
   * **Jangan Buat TC untuk**:
     * Interaksi mikro tidak krusial (misal copy-to-clipboard CIF, clear search kecil, tooltip, atau search sekunder di dalam tab detail).
     * Mengklik tab default saat halaman pertama dibuka (`Cukup 1 TC` pindah ke tab selain default).
3. **Jika Fitur Belum Ada / Masih Kosong di UI**:
   * Jika komponen/tombol (misal filter tertentu, download, atau dokumen) belum tersedia di UI/desain aktif, jangan dibuatkan TC yang rawan tidak bisa dites saat SIT.

---

## 6. Aturan Keamanan Data & Kolaborasi Tim

1. **Jangan Sentuh Pekerjaan Tim**:
   * Saat menambah atau merapikan script milik sendiri, **dilarang mengubah isi baris milik tim**.
   * Saat menggabungkan sheet/menu baru dari file teman (misal `Script Test BSN 1.xlsx` → `Media & Informasi`), salin **100% utuh apa adanya (as-is)** tanpa mengedit typo atau format tulisannya.
2. **Workflow Perubahan Excel yang Aman**:
   * Selalu buat **backup `.xlsx`** sebelum melakukan edit.
   * Gunakan **Excel COM automation** (`Insert(-4121)`, `Merge()`, `WrapText = True`, `AutoFit()`) agar *merged cells*, border, dan styling sheet tidak rusak:
     * **Penting**: Selalu jalankan `UnMerge()` pada target range **sebelum** `ClearContents()`, dan hindari `PasteSpecial(-4122)` *(Paste Formats)* dari sel yang ter-merge karena ikut membawa range merge asal.
   * Setelah selesai, selalu jalankan **verifikasi XML diff** terhadap file backup untuk memastikan **0 perubahan tidak disengaja** pada baris tim maupun sheet lain.

---

## 7. Peta Sinkronisasi Workbook Master (Update `2026-11-30`)

* **[`Script Test BSN .xlsx`](file:///D:/Project/BSN/Fase%201/SIT/Script%20Test%20BSN%20.xlsx)** adalah **file master paling lengkap** untuk SIT dan distribusi tim:
  1. **`Script Internal`**: Pekerjaan sendiri (`Aset Baru`, `Developer`, `Media & Informasi` `FAQ`/`Article`) **+** seluruh modul terbaru tim dari `Script Test BSN 1.xlsx` (`Login` OTP, `Banner Setting`, `User Management` `Internal/External/Blockir/Role`, dan `Office Management` `Office Type/Office Data/KPKNL`).
  2. **`Script External`**: Seluruh modul tim **+** pembaruan `5 | Aset Baru` (`Wizard Step 1–5 + Modal Ubah Unit`).
  3. **`Script Portal Developer`**: Seluruh modul hasil penyempurnaan terbaru (`Dashboard`, `Aset Saya` + `Kelola Master Hierarki Aset`, `Leads Saya` + `Input Leads`, `Informasi Akun`, `Keamanan`).
* **Catatan Figma MCP Starter Rate Limit**: Bila kuota tool `get_design_context`/`get_screenshot` terkena limit, cek folder screenshot lokal (`D:\Project\BSN\Fase 1\SIT\screenshot\`) karena aset layar Portal Developer sudah tersimpan di sana.
