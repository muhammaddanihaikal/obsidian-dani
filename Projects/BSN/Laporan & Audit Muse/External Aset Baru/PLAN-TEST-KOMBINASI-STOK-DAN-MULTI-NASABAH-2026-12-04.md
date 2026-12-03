# Draft Plan Uji — Kombinasi Per-Unit Pengadaan, Multi-Nasabah & Pengurangan Stok

> **Tanggal Rencana:** 4 Desember 2026  
> **Status:** `[SELESAI DIEKSEKUSI — 4 DES 2026]` (Lihat hasil lengkap: [[LAPORAN-TEST-KOMBINASI-STOK-DAN-MULTI-NASABAH-2026-12-04]])  
> **Target:** Internal (`Aset Baru`, `Approval Pengurangan Unit`, `Leads Aset Baru`, `Ticket Aset Baru`) ↔ External Nasabah (`Katalog`, `Detail Aset`, `Peminatan`) ↔ Portal Developer (`Aset Saya`)

---

## 1. Tujuan & Masalah yang Belum Teruji
Pengujian sebelumnya baru mencakup **1 transaksi per waktu** (atau 1 akun nasabah mengajukan berulang ke aset yang sama). Skenario kombinasi berikut **belum diuji**:
1. **Multi-nasabah berbeda akun** berebut unit pada stok terbatas (`1` unit terakhir dan `2` unit).
2. **Stok `0` unit** diuji lintas titik masuk (*External detail*, *Leads*, *Create Tiket Internal*, dan *Dashboard*).
3. **Tabrakan transaksi nasabah aktif vs pengurangan unit manual** (penjualan offline Developer/Internal) saat tiket sedang berjalan.
4. **Pengajuan pengurangan unit paralel / melebihi sisa kuota** (ganda *Menunggu Verifikasi*) sebelum disetujui.
5. **Pelepasan kuota** jika transaksi pertama di-**Batal** atau **Tolak Pengajuan**.

---

## 2. Akun & Data Uji Terisolasi (Aman untuk Sandbox)
- **Nasabah A (`customer@terasrumah.dev`)** + **Nasabah B & C (daftar baru via registrasi email non-Google di `/register` + baca OTP lewat Mailpit API, nama & data realistis tanpa `[AUTO-QA]`)**.
- **Developer QA:** `PT Griya Nusantara Jaya` / `developer@terasrumah.dev` (tidak menyentuh aset tim lain yang bersifat *Read-Only*).
- **Aset uji terpisah:** Membuat atau memakai unit khusus QA bertipe klaster sendiri dengan stok terukur:
  - **Unit Uji Stok `0`** (misal memakai `JPMS-10014` yang saat ini sudah `0 Stok` atau kloning uji khusus).
  - **Unit Uji Stok `1`** (khusus uji rebutan 1 unit terakhir antar 2 nasabah).
  - **Unit Uji Stok `2`** (khusus uji batas pengajuan ganda & tabrakan dengan pengurangan manual).

---

## 3. Matriks Skenario Pengujian Kombinasi

### Blok 1 — Pengadaan saat Unit Stok `0` (Multi Pintu)
1. **External Nasabah (Unit Stok `0`):** Uji submit penuh form peminatan hingga klik tombol kirim terakhir pada unit stok `0` → cek respons API & apakah masih tembus ke **Leads Aset Baru** *(sebelumnya baru dicek tombol aktif di halaman detail)*.
2. **Internal `Buat Tiket Aset Baru` (`/tiket/aset-baru/buat`):** Cek dropdown **Pilih Unit Properti** apakah unit stok `0` muncul & bisa dipilih untuk dibuatkan tiket manual.
3. **Pengurangan Manual Stok `0`:** Pastikan Developer & Internal tidak bisa mengajukan pengurangan saat stok `0`.

### Blok 2 — Balapan Multi-Nasabah pada Sisa Unit Terbatas (`1` Unit & `2` Unit)
1. **Sisa `1` Unit — Nasabah A Submit Duluan (`Lead`):**
   - Nasabah A (`customer@terasrumah.dev`) submit peminatan pada unit stok `1`.
   - Segera cek dengan **Nasabah B** (akun baru non-Google): apakah **Nasabah B** masih bisa mengajukan ke unit yang sama saat A baru berstatus **Lead**?
2. **Nasabah A Naik ke `Tiket New → Proses → Disetujui → Akad`:**
   - Di setiap tahap aktif milik A, coba submit ulang / lanjutkan dengan **Nasabah B**: catat titik mana sistem mulai mengunci unit.
3. **Nasabah A Tembus `Booked` (Stok Jadi `0`):**
   - Pastikan stok berkurang jadi `0`, lalu cek apakah pengajuan **Nasabah B** (bila sebelumnya sudah punya Lead/Tiket aktif di unit yang sama) otomatis terblokir / *auto-cancel* saat diproses, atau justru lolos memotong stok menjadi **minus (`-1`)**.
4. **Sisa `2` Unit — Pengajuan 3 Akun (`A`, `B`, `C`):**
   - A & B diproses hingga `Booked` (`2 → 1 → 0`), lalu verifikasi nasib **Nasabah C** dan cek tabel `Investor` serta `Stock Management`.

### Blok 3 — Tabrakan Pengurangan Manual (Offline) vs Tiket Nasabah Aktif
1. Unit stok `1`: **Nasabah A** sudah sampai tahap **Tiket Proses / Disetujui**.
2. Bersamaan, lewat **Internal / Portal Developer**, ajukan pengurangan manual **-1 Unit** (simulasi terjual offline) dan klik **Setujui** hingga stok unit `0`.
3. Lanjutkan Tiket **Nasabah A** menuju **Akad → Booked**: uji apakah sistem menolak/memberi peringatan stok habis, atau tetap meloloskan `Booked` hingga stok jebol/negatif.

### Blok 4 — Pelepasan Kuota saat Batal / Ditolak & Pengurangan Ganda Pending
1. **Batal / Tolak Mengembalikan Kuota:** Pada unit stok `1`, **Nasabah A** dibatalkan (`Batal Peminatan`) atau ditolak (`Tolak Pengajuan`), lalu cek apakah **Nasabah B** bisa kembali mengajukan dan berhasil **Booked**.
2. **Double Pending Pengurangan Manual (`Stok 2`):** Developer mengajukan `-2 Unit` (**Menunggu Verifikasi**), lalu sebelum disetujui coba ajukan `-1 Unit` lagi (total pending `3 > 2`) → cek validasi modal & apa yang terjadi jika Internal menyetujui keduanya.

---

## 4. Poin Klarifikasi Aturan Bisnis (Didiskusikan Sebelum ACC)
Karena detail penguncian stok antar-nasabah **belum tertulis di FSD maupun Catatan Workshop**, perlu disepakati dulu patokan hasilnya sebelum tes:
1. **Titik Kunci Kuota (*Stock Lock*):** Apakah unit terakhir (`stok 1`) seharusnya langsung dikunci sejak **Nasabah A** masuk **Lead**, sejak jadi **Tiket New / Booking Fee**, atau semua boleh daftar antre lalu siapa cepat **Booked** dia yang dapat?
2. **Nasib Antrean Lain setelah Terjual:** Jika beberapa nasabah boleh mendaftar di unit stok `1`, saat satu orang **Booked** (`stok = 0`), apakah tiket/lead nasabah lain seharusnya otomatis **Dibatalkan/Ditutup sistem** atau tetap ditangani manual?

---

## 5. Kebersihan Data Setelah Tes Selesai
- Semua unit uji kembali ke **Belum Publish**.
- Catatan akun & transaksi uji didokumentasikan lengkap di laporan akhir, dan semua tab browser ditutup.
