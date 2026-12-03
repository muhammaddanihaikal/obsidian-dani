# Plan Pengujian End-to-End — Leads Aset Baru, Ticket Aset Baru & Sinkronisasi Status External Nasabah

**Tanggal Rencana:** 3 Desember 2026  
**Environment:** Sandbox (`https://terasrumah-sandbox.zegen.app`)  
**Menu Fokus:**
1. Internal — `Customer Management → Leads Aset Baru` (`/internal/manajemen-peminat/leads/aset-baru`)
2. Internal — `Customer Management → Ticket Aset Baru` (`/internal/manajemen-peminat/tiket/aset-baru`)
3. External Nasabah — `Daftar Peminatan Aset` (`/profiles/daftar-pesanan/`) & `Detail Peminatan` (`/profiles/daftar-pesanan/<id>/`)
4. Dampak Lintas Menu — `Stock Management → Investor` & `Stock Management → Aset Baru` (`BSNS-10004`)

---

## 1. Tujuan Pengujian
1. Menguji seluruh fitur fungsional pada menu **Leads Aset Baru** dan **Ticket Aset Baru** (summary card, tab/view, filter, search, sorting, pagination, detail, Ubah PIC, tindak lanjut, buat tiket, dan aksi transisi).
2. Menguji alur bisnis lengkap **Pengajuan Nasabah → Leads → Ticket → Investor/Selesai** serta jalur negatif (**Batal di Leads** dan **Ditolak di Ticket**).
3. Memverifikasi **sinkronisasi status secara konsisten** di setiap tahapan antara **Internal Leads**, **Internal Ticket**, dan **External Nasabah** (card daftar, filter tab status, dan halaman Detail Peminatan).

---

## 2. Aturan & Data Uji Realistis (Tanpa `[AUTO-QA]`)
- Data existing milik tim/user lain bersifat **READ-ONLY mutlak** (hanya dilihat, dicari, dan difilter).
- Aset uji menggunakan **`BSNS-10004`** (*Griya Nusantara Residence - Cluster Cendana - Tipe 45/90*, milik developer QA `PT Griya Nusantara Jaya`, harga `Rp 750.000.000`, sisa stok awal `9` di Histori Mutasi). `BSNS-10004` dipublikasikan sementara selama proses submit peminatan dari External, lalu dikembalikan ke **Belum Publish** setelah selesai.
- Akun nasabah menggunakan `customer@terasrumah.dev` (**Terasrumah Customer**) dengan **nama pemohon KTP realistis yang berbeda** untuk membedakan skenario uji:
  1. **Rama Aditya Pratama** — Jalur *Happy Path* penuh (`Tindak Lanjut → Processing/Terverifikasi → New → Melengkapi Berkas → Proses → Disetujui → Akad → Booked`), cek hingga `Investor` dan pengurangan `1` stok `BSNS-10004`.
  2. **Dewi Kartika Sari** — Jalur *Batal di Leads* (`Tindak Lanjut → Batal / Tidak Memenuhi`).
  3. **Hendra Kusuma Wijaya** — Jalur *Warm Lead → Ticket → Tolak Pengajuan* (`Tindak Lanjut → Warm Lead → Ticket → Tolak Pengajuan / Ditolak`).
  4. **Bagus Setiawan** *(bila fitur Create Leads di Tiket aktif sampai submit)* — Uji form 4-tahap `Buat Tiket Aset Baru` di menu Ticket Aset Baru lalu uji jalur penolakan/pembatalan tanpa mengurangi stok.

---

## 3. Rencana Blok Pengujian

### Blok A — Fitur UI & Kontrol Menu `Leads Aset Baru`
1. Verifikasi kecocokan angka 4 **Summary Card** dengan jumlah tab status (`Semua`, `Tindak Lanjut`, `Processing`, `Terverifikasi`, `Selesai`, `Batal`).
2. Uji **Search ID Pesanan** (ID valid, kata kunci tidak ada, kosong), filter **Pola Penjualan** (`PRIMARY_DISCOUNT`, `PRIMARY_MAIN`), filter **Tanggal awal / Tanggal akhir**, dan **Reset filter**.
3. Uji **Sorting** pada seluruh kolom tabel (`NO`, `ID PESANAN`, `PEMINAT`, `KODE ASSET`, `WAKTU PEMINATAN`, `STATUS LEAD`).
4. Uji **Pagination** (`1 ↔ 2`), tombol **Segarkan**, tombol **Download Data**, dan checkbox baris / **Select all**.
5. Verifikasi isi **Drawer Detail** (kode tiket, biodata, kalkulasi **Simulasi Syariah**, preview dokumen, dan tombol **Lihat di Tiket Leads**).

### Blok B — Fitur UI & Kontrol Menu `Ticket Aset Baru`
1. Verifikasi kartu **Nilai Tiket VoA** dan ringkasan 8 status **Aktivitas Tiket Berjalan** (`New`, `Melengkapi Berkas`, `Proses`, `Disetujui`, `Akad`, `Booked`, `Ditolak`, `Cancel`).
2. Uji toggle tampilan **Board** ↔ **Tabel** (termasuk kolom `AKSI` lihat detail, menu tiga titik kartu `Lihat Detail` / `Salin ID Transaksi`, dan kontrol urutkan per kolom).
3. Uji panel **Filter** (`Nama Pembeli`, `Unit Bisnis`, `Reset`, `Terapkan`).
4. Uji halaman **Create Leads / Buat Tiket Aset Baru** (`/internal/manajemen-peminat/tiket/aset-baru/buat`).

### Blok C — Pengajuan External Nasabah → Masuk ke `Leads Aset Baru`
1. Publikasikan sementara `BSNS-10004`.
2. Dari External Customer (`customer@terasrumah.dev`), kirim 3 pengajuan peminatan pada `BSNS-10004` atas nama **Rama Aditya Pratama**, **Dewi Kartika Sari**, dan **Hendra Kusuma Wijaya** lengkap dengan berkas PDF/PNG simulasi.
3. Kembalikan `BSNS-10004` ke **Belum Publish** setelah data pengajuan masuk (atau setelah pengujian selesai).
4. Cek kondisi awal ketiganya di **Internal Leads** (`Tindak Lanjut`), **Internal Ticket** (belum ada tiket), dan **External Daftar Peminatan** (`Lead` + tab filter + `Detail Peminatan`).

### Blok D — Tindak Lanjut Leads, Ubah PIC & Jalur Batal
1. Uji **Ubah PIC** pada data uji (**Rama Aditya Pratama**).
2. Eksekusi jalur negatif **Dewi Kartika Sari** (`Batal / Tidak Memenuhi` di form Tindak Lanjut) → cek **Internal Leads** (`Batal`), pastikan tidak membuat tiket di **Ticket Aset Baru**, dan cek status + tab filter di **External Nasabah**.
3. Eksekusi **Hendra Kusuma Wijaya** (`Warm Lead` + checklist + lampiran PDF) → cek apakah tiket langsung terbentuk dan status apa yang muncul di **Leads**, **Ticket**, dan **External Nasabah**.
4. Eksekusi **Rama Aditya Pratama** (`Hot Lead` + checklist + lampiran PDF) → cek status di **Leads**, kemunculan tiket di kolom `New` pada **Ticket Aset Baru**, dan status di **External Nasabah**.

### Blok E — Sinkronisasi Status Tiket Tahap demi Tahap & Jalur Ditolak
1. Pada **Rama Aditya Pratama**, jalankan perpindahan tahap satu per satu dan catat status aktual di **3 layar** (*Internal Ticket* vs *Internal Leads* vs *External List & Detail*) pada **setiap langkah**:
   - Step E1: `New`
   - Step E2: `New → Melengkapi Berkas` *(sekalian cek interaksi Checklist Berkas Awal)*
   - Step E3: `Melengkapi Berkas → Proses`
   - Step E4: `Proses → Disetujui` *(sekalian cek SP3K / banner)*
   - Step E5: `Disetujui → Akad`
   - Step E6: `Akad → Booked` *(sekalian cek masuknya data ke `Stock Management → Investor` dan pengurangan stok `BSNS-10004`)*
2. Pada **Hendra Kusuma Wijaya**, uji tombol **Tolak Pengajuan** dari tahap aktif tiket dengan alasan penolakan realistis → cek kolom `Ditolak` di **Ticket**, perubahan status di **Leads**, serta status & tab `Tidak Berhasil` di **External Nasabah**.
3. Uji juga drag-and-drop kartu di Kanban **Board** (jika memungkinkan pada tiket uji sebelum terminal) serta aksi dari **Menu tiket**.

### Blok F — Kebersihan Data, Bukti Screenshot & Laporan
1. Pastikan `BSNS-10004` kembali **Belum Publish**, seluruh filter direset, dan seluruh tab browser tes ditutup.
2. Ambil screenshot full desktop (`1920x1080`) berpasangan (`*_orig.png` dan `*_redbox.png` dengan bulatan nomor `1, 2, 3...`) untuk setiap temuan bug baru/retest.
3. Susun laporan lengkap di `LAPORAN-TEST-LEADS-TIKET-ASET-BARU-2026-12-03.md`, commit & push Obsidian ke `origin/main`, lalu ajukan draf bug report ke pengguna untuk ACC sebelum masuk ke Huly.
