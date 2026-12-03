# Test Plan — Pengurangan & Sinkronisasi Unit di Portal External

> Disusun: **Kamis, 3 Desember 2026**
> Target: **External Nasabah** (`https://terasrumah-sandbox.zegen.app/aset-baru/`) & **External Developer** (Portal Developer — menu **Aset Saya** & **Dashboard Developer**) vs **Internal Backoffice** (`https://terasrumah-sandbox.zegen.app/internal`)
> Status: **Menunggu ACC untuk Eksekusi**

---

## 1. Tujuan Pengujian
1. Memastikan tampilan sisa stok unit pada **External Nasabah** (termasuk badge **SISA 1 UNIT**, stok menipis, status menunggu approval, hingga stok **0 / Sold Out**) sinkron dengan **Internal**.
2. Membuktikan apakah alur transaksi dari **External Nasabah** (**Ajukan Peminatan Unit → Leads Aset Baru → Ticket Aset Baru → Booked**) otomatis memotong stok unit atau pengurangan unit tetap berjalan manual lewat menu **Pengurangan Unit Terjual**.
3. Mengecek ketersediaan serta alur penuh fitur **Pengurangan Unit** di sisi **External Developer** (**Aset Saya → Detail Aset**), termasuk alur **Ajukan → Approval (Tolak & Setujui) → Sinkronisasi Stok & Histori Mutasi**.

---

## 2. Kondisi Data Uji & Aturan Keamanan (Sandbox)

### A. Data Uji yang Aman Digunakan
- **Aset uji Internal/External (`PT Griya Nusantara Jaya`):**
  - `BSNS-10004` (**Cluster Cendana** — **Tipe 45/90**): status **Terverifikasi · Belum Publish**, stok **11 Unit** (**1 Terjual**, **92% Stok**). Dipakai untuk uji live sinkronisasi stok saat **Publish → Unpublish** dan simulasi pengajuan peminatan nasabah.
- **Aset acuan baca-saja (*Read-Only* mutlak, jangan diubah/dikurangi/dipesan):**
  - `BSNS-10002` (stok **1 Unit**, cek tampilan badge **SISA 1 UNIT**).
  - `MKSS-10005` (stok **0 Unit**, cek ulang kondisi tiket **HULY-156**).
- **Akun Portal:**
  - **Internal Admin:** akun tersimpan di **OpenBot Vault** + kode TOTP.
  - **External Nasabah:** `customer@terasrumah.dev` (OpenBot Vault + OTP **Mailpit API**).
  - **External Developer:** `developer@terasrumah.dev` (OpenBot Vault + OTP **Mailpit API**; pakai hanya aset uji milik developer tersebut atau buat 1 aset uji baru yang bersih).

### B. Batasan Wajib
- Hanya berjalan di **sandbox** (`terasrumah-sandbox.zegen.app`).
- Data existing milik tim bersifat **READ-ONLY mutlak** (dilarang edit, kurangi stok, atau kirim peminatan ke aset existing tim).
- Gunakan nama PT, pembeli, dan nomor **SPR** (Surat Pemesanan Rumah) yang wajar dan realistis (dilarang memakai label `[AUTO-QA]`).
- **Mailpit hands-off:** hanya baca OTP lewat API, dilarang menghapus atau mengubah email.
- Setelah selesai, kembalikan `BSNS-10004` ke **Belum Publish (Unpublish)** dan tutup seluruh tab browser.

---

## 3. Rencana Pengujian (4 Step Test)

### Step 1 — Sinkronisasi Tampilan Stok Internal ↔ External Nasabah (Sisi Katalog)
1. **Cek badge stok menipis (`BSNS-10002` — baca-saja):**
   - Buka **Grid View**, **List View**, dan **Detail Aset** `BSNS-10002` di `/aset-baru/`.
   - Verifikasi apakah badge **SISA 1 UNIT** tampil konsisten dengan stok **1** di Internal.
2. **Cek perilaku stok habis (`MKSS-10005` — baca-saja, terkait `HULY-156`):**
   - Pastikan kondisi terkini apakah label **Stok Habis** masih belum muncul dan tombol **Ajukan Peminatan Unit** masih aktif.
3. **Uji sinkronisasi perubahan stok secara langsung (`BSNS-10004`):**
   - **Publish** sementara `BSNS-10004` (stok awal **11 Unit**) dari Internal ke External.
   - Ajukan pengurangan **-1 Unit** di Internal (`Menunggu Verifikasi`) → muat ulang External, pastikan stok/status unit tidak ikut berkurang sebelum di-approve.
   - Klik **Setujui** di **Approval Pengurangan Unit** Internal (**11 → 10 Unit**, **2 Terjual**) → muat ulang External dan amati apakah perubahan stok langsung terbaca di sisi External Nasabah tanpa perlu **Unpublish → Publish** ulang.

### Step 2 — Dampak Transaksi External Nasabah ke Stok Unit (`Peminatan → Leads → Ticket`)
1. Login sebagai **External Nasabah** (`customer@terasrumah.dev`).
2. Buka detail aset uji `BSNS-10004` (dalam status **Publish** sementara), lalu kirim **1 Pengajuan Peminatan Unit** dengan data wajar (unggah berkas uji dari folder tes).
3. Segera cek stok `BSNS-10004` di **Aset Baru Internal** dan **External**: catat apakah pengajuan peminatan langsung menahan/mengurangi stok atau stok masih tetap **10 Unit**.
4. Login **Internal**:
   - Cek **Daftar Pesanan** di profil nasabah (**HULY-41**) dan menu **Leads Aset Baru**.
   - Proses Lead uji tersebut ke status **`Processing`** hingga membentuk tiket di **Ticket Aset Baru** (dan lanjutkan ke tahap **Booked / Akad** bila alur uji pada tiket mengizinkan tanpa menyentuh data tim).
5. Cek kembali stok `BSNS-10004` di **Aset Baru Internal**, **Histori Mutasi**, dan **External**: buktikan di titik mana stok berkurang otomatis (atau apakah transaksi tiket belum terhubung ke pemotongan stok).
6. Kembalikan `BSNS-10004` ke status **Belum Publish (Unpublish)** bila pengujian Step 1–2 sudah selesai.

### Step 3 — Uji Pengurangan Unit di External Developer (`Aset Saya`)
1. Login ke **External Developer** (`developer@terasrumah.dev`), lalu buka menu **Aset Saya → List Aset Saya** dan **Detail Aset** (pada aset uji milik developer sendiri yang berstatus **Terverifikasi / Published** dan **Draft / Menunggu Verifikasi**).
2. **Audit ketersediaan fitur:**
   - Cek apakah halaman **Detail Aset** (atau menu aksi baris tabel) di **External Developer** memiliki tombol/form **Pengurangan Unit Terjual** seperti di Internal.
3. **Skenario A — Jika fitur Pengurangan Unit tersedia di External Developer:**
   - Ajukan pengurangan **-1 Unit** pada aset uji milik developer sendiri (isi kavling, No. SPR realistis, tanggal, saluran penjualan, unggah PDF bukti).
   - Verifikasi stok di **External Developer** tertahan selama **Menunggu Verifikasi** dan pengajuan muncul di **Internal → Approval Pengurangan Unit** (pastikan PDF bukti bisa dibuka).
   - **Uji Tolak:** Klik **Tolak** di Internal dengan alasan jelas → pastikan stok tidak terpotong dan status penolakan tampil di **External Developer**.
   - **Uji Setujui:** Ajukan ulang **-1 Unit** lalu klik **Setujui** di Internal → verifikasi stok di **List Aset Saya**, **Detail Aset**, **Histori Mutasi**, dan **Dashboard Developer** milik External Developer terpotong akurat.
4. **Skenario B — Jika fitur Pengurangan Unit tidak tersedia di External Developer:**
   - Dokumentasikan daftar tombol/aksi yang tampil di **Detail Aset** dan **List Aset Saya** (screenshot `1920x1080`), bandingkan dengan FSD/harapan bisnis.
   - Uji apakah pengurangan unit yang disetujui lewat **Internal** (pada aset milik akun developer ini) ikut mengurangi angka stok dan menampilkan **Histori Mutasi** di portal **External Developer**.

### Step 4 — Uji Batas (*Edge Case*) & Pengurangan Stok hingga `0` (Sold Out)
*(Menggunakan aset uji baru khusus bertipe/klaster milik QA dengan stok kecil, misal **2 Unit**, agar tidak mengulang puluhan kali pada stok besar)*
1. **Validasi melebihi stok:** Ajukan pengurangan unit lebih besar dari sisa stok (misal input **3 Unit** saat stok tinggal **2 Unit**) → cek apakah form menolak dengan pesan validasi yang jelas.
2. **Penurunan stok menjadi `1`:** Setujui pengurangan **-1 Unit** (**2 → 1 Unit**) lalu cek katalog **External Nasabah** → pastikan badge **SISA 1 UNIT** muncul otomatis.
3. **Penurunan stok hingga `0` (`Sold Out`):** Setujui pengurangan **-1 Unit** terakhir (**1 → 0 Unit**), lalu cek:
   - Di **Internal:** apakah aset otomatis masuk menu **Sold out Aset**, status stok **0%**, dan apakah sakelar **Publish** otomatis mati atau tetap menyala.
   - Di **External Nasabah:** apakah aset otomatis hilang dari katalog `/aset-baru/`, menampilkan penanda **Stok Habis**, atau masih bisa diklik **Ajukan Peminatan Unit** seperti `MKSS-10005` (**HULY-156**).
   - Di **External Developer:** apakah status dan angka stok di **Aset Saya** ikut terbaca **0 Unit / Terjual Habis**.

---

## 4. Output Setelah Eksekusi Disetujui
1. Laporan hasil pengujian `.md` lengkap di `Laporan & Audit Muse/External Aset Baru/` (lalu di-*commit* & *push* ke Obsidian).
2. Bukti screenshot layar penuh `1920x1080` (versi original + versi kotak merah bernomor `1`, `2`, `3`...) untuk setiap temuan atau bukti hasil uji.
3. Draf bug report siap ACC (atau rekomendasi komentar update untuk tiket terkait seperti `HULY-156` dan `HULY-41`) sebelum ada perubahan ke Huly.
